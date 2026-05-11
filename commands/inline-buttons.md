# Botones inline

Cada alerta de Big Freshies / Low MC Freshies trae dos filas de botones bajo el mensaje.

## Fila 1 — Info (callbacks)

| Botón | Acción al pulsar |
|---|---|
| `👶🏻 N` | Lista de freshies que han comprado este token |
| `🔶 N` | Freshies con ventas parciales |
| `♦️ N` | Freshies con ventas totales (full sells) |
| `⏳ N` | Compras hechas por wallets dormants |

Estos botones no salen del chat — son callbacks que muestran info enriquecida sobre el mismo token.

## Fila 2 — Trading (URLs)

Solo en Ethereum:

| Botón | Abre |
|---|---|
| 🌸 **Bloom** | Bloom EVM bot con el contrato precargado |
| 〽️ **Sigma** | Sigma buy bot con el contrato |
| Ⓜ️ **Maestro** | Maestro con el contrato |
| 🔵 **Based** | Based ETH bot con el contrato |

Cada bot lleva el referral hardcodeado en el código. Si el usuario hace su primera compra desde ese link → referral aplica.

## Tip operativo

La fila de trading **no aparece en alertas de Pre-Approvals** (porque no tendría sentido — el token aún no tiene LP donde comprar). Para esas, el flujo natural es:

1. Esperas a la alerta de **🚀 LAUNCHED**
2. Buscas la alerta más reciente de **Big/Low MC Freshies** del mismo token (suele aparecer en segundos)
3. Usas los botones de esa alerta para comprar

---

Volver a [/check command](check.md) o ir al [Glosario de emojis](../operations/emojis.md).
