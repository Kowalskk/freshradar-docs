# Detección de freshies

## Qué es una "freshie"

Una wallet **recién creada** que **acaba de recibir su primer fondeo**. Es la unidad de información más valiosa porque alguien decidió crear una wallet limpia con un propósito concreto.

## Las 4 condiciones

Una transacción genera un fresh-event si y solo si las 4 son ciertas:

| # | Condición | Cómo se verifica |
|---|---|---|
| 1 | `tx.value > 0` | Lectura directa del bloque |
| 2 | `tx.to` es **EOA** (no contrato) | `eth_getCode == "0x"` o `0xef0100…` (EIP-7702 delegated) |
| 3 | `tx.to` tiene **nonce 0** | `eth_getTransactionCount(addr, latest)` = 0 |
| 4 | `tx.to` tenía **balance 0 antes** del bloque | `eth_getBalance(addr, blockNumber-1)` = 0 |

Los 4 checks corren en paralelo (`Promise.all`). Si alguno falla → no es freshie.

## Optimizaciones

- **Filtro dust previo:** si `value < minFundingWei` (configurable, default 0.02 ETH), saltamos los 3 RPC calls. Ahorra ~95% de consumo.
- **Cache de contratos:** las direcciones que dieron `code != "0x"` se cachean 1h. Así no preguntamos por la misma wallet de contrato repetidamente.
- **Concurrencia 10:** los candidatos del bloque se evalúan en paralelo limitado a 10 (`pMap`).

## Sub-categoría: Big Freshie

Si una freshie recibe `value ≥ bigFreshieMinWei` (default 1 ETH) → se marca `isBigFreshie=true`. Eso sesga el feed Big Freshies más tarde.

## Persistencia

Cada freshie detectada va a 2 tablas:

- `fresh_events`: log inmutable, histórico permanente
- `active_freshies`: solo las freshies "vivas" (<7d desde fondeo). Se purga automáticamente cada 10 min

## EIP-7702 (delegated EOAs)

EIP-7702 permite que una EOA tenga código asociado (delegated). El bytecode empieza con `0xef0100…`. Para nosotros **eso sigue siendo una EOA** económicamente, así que la consideramos válida como freshie.

Configurable vía `EIP7702_AWARE=true|false` en `.env`.

## Por qué importa

Una wallet fresh es información pre-pública. Cualquier comportamiento que veas en una freshie aún no está en Etherscan-trending ni en Dune. Si vemos:

- Freshie fondeada de Binance → spending instant en token X → high signal
- Freshie en Bridge → token X → MUY high signal (capital de otra chain entrando)
- Freshie de Mixer → token X → CUIDADO, alta probabilidad de scam/insider

---

Siguiente: [Clasificación de funders](funders.md)
