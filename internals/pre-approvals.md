# Pre-Approvals state machine

> Cómo distinguimos "token sin pool aún" de "token ya lanzado", y por qué importa.

## El bug que esto resuelve

En la primera versión del feed Pre-Approvals, el filtro era "token con <7 días desde su deploy". El problema: muchos tokens deployados hace 2 días **ya tienen pool y trading activo**. Las alertas salían con 15 approvers para tokens que ya estaban a x50 → alerta inútil.

Solución: state machine en la tabla `deployments`.

## El modelo

Cada deployment tiene `state ∈ { 'PRE_LAUNCH', 'LAUNCHED' }`:

```
                ┌─────────────┐
   deploy ─────▶│ PRE_LAUNCH  │
                └─────────────┘
                       │
                       │  primer Mint event (LP real)
                       ▼
                ┌─────────────┐
                │  LAUNCHED   │
                └─────────────┘
```

Solo se cuenta para Pre-Approvals si está en `PRE_LAUNCH`.

## Cómo se detecta la transición

**NO basta con `PairCreated`/`PoolCreated`** porque alguien puede crear el pool y dejarlo vacío. La gente puede aprobar tokens cuyo pool está creado pero sin liquidez, y para nosotros eso sigue siendo "pre-launch".

**Detectamos `Mint` events** (V2 + V3):
- V2 Mint topic: `0x4c209b5fc8ad50758f13e2e1088ba56a560dff690a1c6fef26394f4c03821c4f`
- V3 Mint topic: `0x7a53080ba414158be7ec69b987b5fb7d07dee101fe85488f0853ae16239d0bde`
- V4 Initialize: marca directamente (V4 inicializa con liquidez)

Cuando llega un Mint, resolvemos el pool→token (cache, fallback `eth_call token0()/token1()`) y si alguno de los tokens del pool está en `deployments` con `state='PRE_LAUNCH'` → UPDATE a `LAUNCHED` + emit Launched alert.

## Backfill histórico

Cuando se introdujo este feature, había 1167 deployments existentes todos como `PRE_LAUNCH` por defecto. Corrimos un script (`scripts/backfillDeploymentStates.ts`) que:

1. Por cada deployment PRE_LAUNCH, buscó `PairCreated/PoolCreated/Initialize` events con token=ese desde el block del deploy hasta latest
2. Si encontraba, marcó LAUNCHED con el pool más temprano
3. Si no, lo dejó PRE_LAUNCH

Resultado: 19 LAUNCHED, 1148 PRE_LAUNCH. De ahora en adelante, los nuevos deploys nacen PRE_LAUNCH y transicionan automáticamente al primer Mint.

## Re-emit al transicionar

Cuando un token PRE_LAUNCH → LAUNCHED, si tenía al menos 1 approver acumulado, se dispara la alerta "🚀 LAUNCHED" en el mismo canal. Es el "cierre del ciclo" — quien estaba siguiendo el token sabe que ya abrió LP.

## Multiwallets % mejorado

La métrica `Multiwallets %` de la alerta Pre-Approval combina:
- `active_freshies` (wallets fondeadas <7d, con funder conocido)
- `fresh_events` histórico (wallets fondeadas hace tiempo)

Excluimos CEX (Binance/Coinbase/MEXC/HTX/OKX/etc.) del cálculo porque "10 wallets que vinieron de Binance" no es un cluster — es comportamiento normal de retail. Solo agrupamos wallets que comparten un funder **no-CEX**.

---

Siguiente: [/check command](../commands/check.md)
