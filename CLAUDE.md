# CLAUDE.md

OpenCustody: self-custodial multi-chain desktop wallet (BTC, LTC, EVM, SOL, TRX, TON, XMR) from one
BIP-39 phrase. Python backend + pywebview HTML/JS frontend. Alpha, unaudited — treat every change
touching keys, signing, or networking as security-critical.

## Dev setup (Linux / WSL)

```bash
python3.13 -m venv .venv          # CI covers 3.11–3.13; don't use 3.14 yet
.venv/bin/pip install -e ".[dev,linux]"       # `linux` = pinned Qt GUI backend for pywebview
```

Run: `.venv/bin/opencustody` (or `.venv/bin/python -m opencustody`).
Set `OPENCUSTODY_HOME=/some/dir` to use a throwaway data dir instead of your real vault.

## Checks (same as CI)

```bash
OPENCUSTODY_HOME=$(mktemp -d) .venv/bin/pytest -q
.venv/bin/bandit -r src -c pyproject.toml
.venv/bin/pip-audit --ignore-vuln PYSEC-2026-1325
```

UI-only work: serve `src/opencustody/web/` statically and open `index.html?mock` (`&unlocked` to skip
the lock screen); `dev-mock.js` fakes the Python bridge.

## Layout

- `keys.py` — mnemonic + per-chain derivation paths (must stay compatible with the wallets in README)
- `vault.py` — encrypted vault (AES-256-GCM, scrypt KDF)
- `chains/` — one module per network family; `base.py` defines the interface
- `webapi.py` — JS↔Python bridge exposed to the web view; `gui.py` — window/entry point
- `net.py`, `socks.py` — all HTTP goes through here (Tor/SOCKS5, fail-closed)
- `web/` — frontend under a strict CSP; no external scripts

## Rules

- Dependencies are **exact-pinned** and upgraded deliberately; don't bump casually.
- No hand-rolled crypto; use the existing libraries.
- Remote network calls must go through `net.py` (or `socks.opener` when `net.proxy()` is set, as
  `chains/monero.py` does) so Tor routing stays fail-closed. Only localhost may bypass it.
- Never change derivation paths — it would change users' addresses.
