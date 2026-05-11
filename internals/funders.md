# Clasificación de funders

> Por cada freshie detectada, miramos quién la fondeó y le ponemos una etiqueta. Sin etiqueta, la alerta vale la mitad.

## Tipos de funder

| Tipo | Emoji | Significado |
|---|---|---|
| `CEX` | 🏦 | Centralized Exchange (Binance, Coinbase, MEXC, OKX, HTX, Kraken, KuCoin, Bitget, Bybit, Crypto·com…) |
| `BRIDGE` | 🌉 | Cross-chain bridge (Across, Stargate, Wormhole, Synapse, LayerZero…) |
| `MIXER` | 🌀 | Tornado Cash, Railgun, etc. |
| `WHALE` | 🐳 | EOA anónima con > $200k en portfolio (ETH + USDC + USDT) |
| `EOA_ANON` | 👤 | EOA sin etiqueta, balance bajo |
| `UNKNOWN_CONTRACT` | ❓ | Contrato no clasificado (probable router o multisig) |
| `GAMBLING` | 🎰 | Stake.com, BC.game, Rollbit… |
| `DEX_AGG` | 🪄 | 1inch, CoW, Odos… (rebote post-swap) |
| `FUND` / `CUSTODIAN` | 💼 / 🏛️ | Funds y custodian services |
| `MARKET_MAKER` | 📊 | Wintermute, GSR, Amber… |
| `KOL` | 👑 | Wallets de Key Opinion Leaders conocidos |
| `MEV` | 🤖 | Bots MEV |

## Cómo se clasifica

Orden de resolución (cuando llega un funder address):

1. **Lista local** (`data/funders/*.json`): listado curado de CEX, bridges, mixers, swap services. Lookup en memoria O(1).
2. **Arkham Intelligence API** (si hay key): resuelve labels que no tenemos. Cacheado en `learned_labels`. Trial: 10k lookups/mes, 20 req/s.
3. **WHALE auto-detection**: si no está en listas ni Arkham, miramos su portfolio. Si `ETH + USDC + USDT ≥ $200k` → WHALE.
4. **EOA_ANON**: el resto de EOAs.
5. **UNKNOWN_CONTRACT**: el resto de contratos.

## Cache

- Por funder, cacheamos clasificación 1h (`funderClassCache`).
- Por funder, cacheamos `isContract` 24h (`funderContractCache`).
- Esto reduce drásticamente las llamadas a Arkham y a `eth_getCode`.

## Auto-discoverer de CEX no listados

Si un funder queda como WHALE pero su **nonce > 100k** (ha enviado >100k txs), probablemente es un servicio activo no listado (CEX hot wallet nueva, market maker…). Lo logueamos como warning para añadir manualmente a la lista.

## Lección sobre Arkham API

`/counterparties/entity/{id}` devuelve **counterparties** (con quién interactúa esa entidad), NO sus propias direcciones. No hay manera de obtener "todas las hot wallets de Binance" vía API. Las listas de CEX se mantienen manualmente con `data/funders/cex.ethereum.json` + auto-discovery.

---

Siguiente: [Bytecode checksum](checksum.md)
