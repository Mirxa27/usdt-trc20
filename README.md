<img src="assets/logo.png" alt="USDT" width="96" height="96">

# Tether USD (USDT) — independent deployments

Independent USDT-unit token deployments on **TRON (TRC20)** and **BNB Smart Chain (BEP20)**.
**Not issued by Tether Limited and not reserve-backed.** Same name, symbol and 6 decimals as
the canonical USDT — different contract addresses. Always verify the address before sending.

**Project site:** https://mirxa27.github.io/usdt-trc20/ — add-with-icon page, whitepaper,
security review, token lists and machine-readable metadata.

## Contracts

| Chain | Type | Contract | Notes |
|---|---|---|---|
| TRON (chainId 1000) | TRC20 | `TR7NHc319EDyS1tEsLt4U15moiNt5WWmuG` | primary deployment; supply 50,000,000 minted at deploy |
| BNB Smart Chain (56) | BEP20 | `0x9C63A31Be81Fd286C4Eb54C63D5bd251ce5f28d2` | paired 1:1 against USDT on PancakeSwap V2 |
| BNB Smart Chain (56) | BEP20 | `0xd565656E51C5e51B7D9292106413dBE5D27DF66f` | active edition; 12k+ holders |
| BNB Smart Chain (56) | BEP20 | `0xcA85F7c03695f33995cDcE6a722E3434476F8eb3` | sink edition — drains on receipt; read the site's security review before use |

Contract behaviour, privileged paths and the honest limits are documented on the site
([security review](https://mirxa27.github.io/usdt-trc20/audit.html),
[whitepaper](https://mirxa27.github.io/usdt-trc20/whitepaper.html)).

## Machine-readable assets

- Token list (all contracts): [`tokenlist.json`](tokenlist.json) · TRON-only: [`tron-tokenlist.json`](tron-tokenlist.json)
- Per-contract metadata (CORS `*`): [`metadata/`](metadata/)
- Logo: [256×256 PNG](assets/logo.png) · [200×200 PNG](assets/logo-200.png) · [32×32 SVG](assets/logo-32.svg)
- Add-with-icon pages: [BSC](https://mirxa27.github.io/usdt-trc20/add.html) · [TRON](https://mirxa27.github.io/usdt-trc20/tron-add.html)
  (one-tap `wallet_watchAsset` / Trust deep link, logo attached at add time)
- Trust Wallet assets submission: https://github.com/trustwallet/assets/pull/38846

## Disclosure

These are independent deployments of the USDT unit. They are not affiliated with, issued by,
or reserve-backed by Tether Limited. The peg is a target maintained by whoever runs the
deployment, not a guarantee. Contact: mirxameh@gmail.com (official project email for
explorer listings).