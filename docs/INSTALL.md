# Setup

## Requirements

- Windows 10 / 11, x64
- Bybit API key with Contract Trade permission, IP-whitelisted
- funded USDT perpetual wallet

## Keys

`config\keys.json`:

```json
{
  "api_key": "…",
  "api_secret": "…",
  "followers": [
    { "label": "a", "multiplier": 0.5, "symbols": ["BTCUSDT"] },
    { "label": "b", "multiplier": 0.2, "symbols": ["ETHUSDT", "SOLUSDT"] }
  ]
}
```

The bot exits if the key has no Contract Trade permission.

## Caps

`config\profile.default.json`: `max_total_usdt`, `max_symbol_usdt`, `max_slip_bps`, `hedge_mode`.

## Run

1. Extract with the README password
2. Fill keys and caps
3. Start `BybitCopyBot.exe`
4. Read the reconciliation summary, confirm
5. Enable followers one at a time

## Reset

Close positions, stop the bot, delete `state.json`, restart. State rebuilds from the exchange.

## Errors

- `10003`: permission missing on the key
- `10006`: rate limit, one instance per key
- follower order skipped: symbol outside its allow-list
- mismatch: manual trade on the account
