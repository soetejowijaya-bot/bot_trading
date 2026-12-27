"""Bitunix Futures: partial TP 50% di 2.1R + trailing SL. Entry & SL awal dibuat MANUAL."""
import hashlib, json, logging, math, os, time, uuid
from decimal import Decimal, ROUND_DOWN, ROUND_HALF_UP
import requests

API_KEY = os.getenv("BITUNIX_API_KEY", "")
SECRET = os.getenv("BITUNIX_SECRET_KEY", "")

DRY_RUN = True            # True = hanya mencatat, TIDAK mengirim order
SYMBOLS = []              # kosong = semua posisi; contoh ["BTCUSDT"]
TP_R, TP_PORSI = 2.1, Decimal("0.5")
BE_R = 0.15
TRIGGER = "LAST_PRICE"    # atau "MARK_PRICE"
INTERVAL = 2              # detik
STATE_FILE = "state.json"
BASE = "https://fapi.bitunix.com"

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(message)s",
                    handlers=[logging.StreamHandler(), logging.FileHandler("bot.log")])
log = logging.info

def sha(s):
    return hashlib.sha256(s.encode()).hexdigest()

def api(method, path, params=None, body=None):
    params = params or {}
    data = json.dumps(body, separators=(",", ":")) if body else ""
    nonce, ts = uuid.uuid4().hex, str(int(time.time() * 1000))
    query = "".join(f"{k}{params[k]}" for k in sorted(params))
    sign = sha(sha(nonce + ts + API_KEY + query + data) + SECRET)
    headers = {"api-key": API_KEY, "sign": sign, "nonce": nonce,
               "timestamp": ts, "Content-Type": "application/json"}
    r = requests.request(method, BASE + path, params=params, data=data or None,
                         headers=headers, timeout=10).json()
    if r.get("code") != 0:
        raise RuntimeError(f"{path}: {r.get('code')} {r.get('msg')}")
    return r.get("data")

def send(path, body):
    log(f"{'[DRY] ' if DRY_RUN else ''}{path} {body}")
    if not DRY_RUN:
        return api("POST", path, body=body)

def rows(data):
    if isinstance(data, dict):
        return data.get("orderList") or []
    return data or []

def save(state):
    with open(STATE_FILE + ".tmp", "w") as f:
        json.dump(state, f, indent=2)
    os.replace(STATE_FILE + ".tmp", STATE_FILE)

def fmt(value, digits, mode=ROUND_HALF_UP):
    return format(Decimal(str(value)).quantize(Decimal(1).scaleb(-digits), rounding=mode), "f")

def pair_info(symbol):
    return api("GET", "/api/v1/futures/market/trading_pairs", {"symbols": symbol})[0]

def market_price(symbol):
    t = api("GET", "/api/v1/futures/market/tickers", {"symbols": symbol})[0]
    return float(t["markPrice" if TRIGGER == "MARK_PRICE" else "lastPrice"])

def tpsl_orders(p):
    return rows(api("GET", "/api/v1/futures/tpsl/get_pending_orders",
                    {"symbol": p["symbol"], "positionId": p["positionId"]}))

def close_body(p, qty):
    long = p["side"] in ("LONG", "BUY")
    hedge = p["positionMode"] == "HEDGE"
    # Hedge: side = arah posisi. One-way: side = kebalikan + reduceOnly.
    side = "BUY" if long == hedge else "SELL"
    return {"symbol": p["symbol"], "side": side, "qty": qty, "tradeSide": "CLOSE",
            "positionId": p["positionId"], "reduceOnly": not hedge}

def place_tp(p, s, info):
    qty = fmt(Decimal(p["qty"]) * TP_PORSI, info["basePrecision"], ROUND_DOWN)
    if Decimal(qty) < Decimal(str(info["minTradeVolume"])):
        log(f"{p['symbol']}: qty 50% di bawah minimum, TP partial dilewati")
    else:
        cid = f"tp-{p['positionId']}-{s['versi']}"
        pending = rows(api("GET", "/api/v1/futures/trade/get_pending_orders",
                           {"symbol": p["symbol"]}))
        if not any(o.get("clientId") == cid for o in pending):
            price = s["entry"] + s["arah"] * TP_R * s["r"]
            send("/api/v1/futures/trade/place_order",
                 {**close_body(p, qty), "orderType": "LIMIT", "effect": "GTC",
                  "price": fmt(price, info["quotePrecision"]), "clientId": cid})
    s["tp_dipasang"] = True

def set_sl(p, sl_text):
    body = {"symbol": p["symbol"], "positionId": p["positionId"],
            "slPrice": sl_text, "slStopType": TRIGGER}
    # Pertahankan TP posisi (bukan TP partial) yang mungkin Anda pasang manual
    full = [o for o in tpsl_orders(p) if not o.get("tpQty") and not o.get("slQty")]
    if full and full[0].get("tpPrice"):
        body["tpPrice"] = full[0]["tpPrice"]
        body["tpStopType"] = full[0].get("tpStopType") or TRIGGER
    action = "modify_order" if full else "place_order"
    send(f"/api/v1/futures/tpsl/position/{action}", body)

def lock_level(peak):
    """R yang dikunci. None = SL belum digeser."""
    if peak < TP_R:
        return None
    n = math.floor(peak + 1e-9)
    return n - 2 if n >= 3 else BE_R

def handle(p, state):
    pid, symbol = p["positionId"], p["symbol"]
    s = state.get(pid)
    entry, qty = float(p["avgOpenPrice"]), float(p["qty"])
    arah = 1 if p["side"] in ("LONG", "BUY") else -1

    # Posisi baru: R dihitung SEKALI dari SL awal Anda
    if s is None:
        sls = [float(o["slPrice"]) for o in tpsl_orders(p) if o.get("slPrice")]
        sls = [x for x in sls if (entry - x) * arah > 0]
        if not sls:
            log(f"{symbol}: belum ada SL awal di sisi rugi, menunggu")
            return
        sl = max(sls) if arah == 1 else min(sls)
        s = state[pid] = {"symbol": symbol, "arah": arah, "entry": entry, "sl_awal": sl,
                          "r": abs(entry - sl), "qty": qty, "peak": 0.0, "lock": None,
                          "tp_dipasang": False, "versi": 1}
        log(f"{symbol}: entry={entry} SL={sl} 1R={s['r']}")

    # Entry bertambah (mis. limit terisi bertahap) sebelum TP tercapai
    if qty > s["qty"] * 1.000001 and s["peak"] < TP_R:
        cancel_tp(pid, s)
        s.update(entry=entry, qty=qty, r=abs(entry - s["sl_awal"]),
                 tp_dipasang=False, versi=s["versi"] + 1)

    info = pair_info(symbol)
    if not s["tp_dipasang"]:
        place_tp(p, s, info)
        save(state)

    price = market_price(symbol)
    s["peak"] = max(s["peak"], (price - s["entry"]) * arah / s["r"])
    lock = lock_level(s["peak"])
    if lock is None or (s["lock"] is not None and lock <= s["lock"]):
        return  # tidak pernah mundur

    sl_text = fmt(s["entry"] + arah * lock * s["r"], info["quotePrecision"])
    current = [float(o["slPrice"]) for o in tpsl_orders(p) if o.get("slPrice")]
    if any((x - float(sl_text)) * arah >= 0 for x in current):
        log(f"{symbol}: SL sekarang sudah sama/lebih baik, tidak diubah")
    elif (price - float(sl_text)) * arah <= 0:
        log(f"{symbol}: harga sudah lewat level SL baru, tutup MARKET")
        send("/api/v1/futures/trade/place_order",
             {**close_body(p, p["qty"]), "orderType": "MARKET"})
    else:
        set_sl(p, sl_text)
        log(f"{symbol}: peak {s['peak']:.2f}R -> SL dikunci {lock}R ({sl_text})")
    s["lock"] = lock

def cancel_tp(pid, s):
    cid = f"tp-{pid}-{s['versi']}"
    pending = rows(api("GET", "/api/v1/futures/trade/get_pending_orders",
                       {"symbol": s["symbol"]}))
    if any(o.get("clientId") == cid for o in pending):
        send("/api/v1/futures/trade/cancel_orders",
             {"symbol": s["symbol"], "orderList": [{"clientId": cid}]})

def main():
    if not API_KEY or not SECRET:
        raise SystemExit("Set BITUNIX_API_KEY dan BITUNIX_SECRET_KEY dulu")
    # Simulasi memakai file state terpisah agar tidak terbawa ke mode live
    global STATE_FILE
    if DRY_RUN:
        STATE_FILE = "state_dry.json"
    state = {}
    if os.path.exists(STATE_FILE):
        with open(STATE_FILE) as f:
            state = json.load(f)
    log(f"Bot jalan. DRY_RUN={DRY_RUN}")
    while True:
        try:
            positions = api("GET", "/api/v1/futures/position/get_pending_positions") or []
            for p in positions:
                if SYMBOLS and p["symbol"] not in SYMBOLS:
                    continue
                try:
                    handle(p, state)
                except Exception as e:
                    log(f"ERROR {p['symbol']}: {e}")
            open_ids = {p["positionId"] for p in positions}
            for pid in [i for i in state if i not in open_ids]:
                cancel_tp(pid, state[pid])
                log(f"{state.pop(pid)['symbol']}: posisi tertutup")
            save(state)
        except Exception as e:
            log(f"ERROR: {e}")
        time.sleep(INTERVAL)

if __name__ == "__main__":
    main()
