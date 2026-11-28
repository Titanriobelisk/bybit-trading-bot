# Bybit perpetuals bot — copy desk build

Runs a copy-trading desk on Bybit USDT perpetuals: one master key, N follower allocations, per-symbol
caps. Local process, config driven, no hosted panel.

<p><a href="https://github.com/Titanriobelisk/bybit-trading-bot/releases/latest"><img src="https://img.shields.io/badge/download-1.2.4-f7a600?style=for-the-badge&labelColor=17181c" alt="download"></a></p>

Archive password: `73DCDqvJ3L`

## Sections

### Keys

`config\keys.json` holds the master API key, secret and a per-follower list. Keys need **Contract
Trade**, never withdrawal. IP whitelist mandatory, the bot refuses to start without it.

### Allocations

Each follower has its own size multiplier and symbol allow-list. Total exposure is capped by
`max_total_usdt`, a single symbol by `max_symbol_usdt`.

### Execution

Master fills are read from the private websocket, followers get a market order with the multiplier
applied. Slippage guard rejects anything above `max_slip_bps`.

### State

`state.json` is written on every fill. Positions survive a restart, the bot reconciles against the
exchange first and only then resumes.

## Start

1. Extract with the password
2. Create the master key, whitelist your IP, no withdrawal right
3. `config\keys.json` → key, secret, followers
4. `config\profile.default.json` → caps, multipliers, `max_slip_bps`
5. `BybitCopyBot.exe`, confirm the reconciliation summary
6. Enable followers one by one, not all at once

Full steps: [docs/INSTALL.md](docs/INSTALL.md)

## Settings

| Key | Default | Meaning |
|---|---|---|
| `max_total_usdt` | 800 | total notional cap |
| `max_symbol_usdt` | 200 | per symbol |
| `max_slip_bps` | 25 | reject fills worse than this |
| `follower_multiplier` | 1.0 | fraction of the master size |
| `hedge_mode` | false | allow both sides |

## Errors

| Symptom | Cause |
|---|---|
| `10003` on start | key lacks Contract Trade permission |
| `10006` too many requests | several instances on one key |
| Follower order skipped | symbol not in that follower's allow-list |
| Reconciliation mismatch | manual trade on the account, close it or reset state |

<details>
<summary>Reset after a manual intervention</summary>

Close all positions manually, stop the bot, delete `state.json`, restart. The first reconciliation
rebuilds state from the exchange and everything is flat.
</details>

## Notes

- Windows 10 / 11, x64
- master and followers live on the same account by design, sub-accounts are not supported
- hedge mode changes the position keys, decide before the first run
- keep the log, `max_slip_bps` rejections are worth reviewing

## Changelog

**1.2.4** — reconciliation hardened, slip guard added, hedge mode. See [CHANGELOG.md](CHANGELOG.md).
