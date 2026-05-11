# FreshWalletRadar

> Inteligencia on-chain en tiempo real para Ethereum.
> Detecta wallets recién creadas (freshies), contratos nuevos, snipers preparándose, y avisa por Telegram antes de que el resto del mercado se entere.

Esta guía está pensada para que cualquier persona — sin conocimiento técnico previo — entienda qué hace cada alerta, cómo leerla, y cuándo merece la pena actuar.

---

## ¿Para quién es esto?

- **Traders on-chain** que quieren ver señales antes que aparezcan en Telegram público.
- **Snipers** que quieren detectar tokens en estado "pre-launch" mientras se llenan de approvers.
- **Researchers** que quieren ver patrones de wallets conectadas (clusters, multiwallets).

No necesitas saber programar ni leer Solidity. Solo necesitas leer las alertas correctamente.

---

## Resumen rápido en 30 segundos

El bot vigila **cada bloque de Ethereum** (uno cada ~12 segundos). En cada bloque busca 4 cosas:

| Señal | Qué significa | A qué canal va |
|---|---|---|
| 🐳 **Freshie comprando** | Wallet recién fondeada (CEX, bridge…) acaba de comprar un token | Big Freshies / Low MC Freshies |
| 🏭 **Contrato nuevo** | Alguien acaba de deployar un ERC-20 sospechoso/único | Unique Contracts |
| ✍️ **Pre-Approval** | Múltiples wallets aprueban un token que aún no tiene liquidez (snipers preparados) | Pre-Approvals |
| 🚀 **Launch detectado** | Un token PRE_LAUNCH abre su pool con liquidez real | Pre-Approvals |

Si una alerta cumple varias señales a la vez, multiplica su valor.

---

## Índice

1. [Cómo leer una alerta](getting-started.md)
2. **Feeds:**
   - [Big Freshies](feeds/big-freshies.md)
   - [Low MC Freshies](feeds/low-mc-freshies.md)
   - [Unique Contracts](feeds/unique-contracts.md)
   - [Pre-Approvals](feeds/pre-approvals.md)
   - [Launched (cierre Pre-Approval)](feeds/launched.md)
3. **Cómo funciona por dentro:**
   - [Flujo general por bloque](internals/flow.md)
   - [Detección de freshies](internals/freshies.md)
   - [Clasificación de funders (CEX/Whale/Bridge)](internals/funders.md)
   - [Bytecode checksum y Unique Contracts](internals/checksum.md)
   - [Pre-Approvals + state machine](internals/pre-approvals.md)
4. **Comandos:**
   - [/check `<contrato>`](commands/check.md)
   - [Botones inline (👶🏻 🔶 ♦️ ⏳)](commands/inline-buttons.md)
5. **Operación:**
   - [Glosario de emojis](operations/emojis.md)
   - [FAQ](operations/faq.md)
