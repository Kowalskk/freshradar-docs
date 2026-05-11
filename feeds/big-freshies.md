# Big Freshies

> Freshies que entran con **cantidades grandes** (≥0.5 ETH) a tokens de cualquier MC hasta 500M.

## Filosofía

Cuando una wallet recién fondeada decide gastar **medio ETH o más** en su primera compra, hay 2 posibilidades:

1. **Smart money en wallet nueva** — alguien con experiencia abrió una wallet limpia para una jugada específica
2. **Insider** — alguien que sabe algo que el mercado aún no sabe

El feed Big Freshies está sesgado a ambos casos. Suele preceder pumps de tokens medianos.

## Umbrales actuales

| Parámetro | Valor |
|---|---|
| Compra mínima | 0.5 ETH |
| MC máximo del token | 500M USD |
| Edad máx. del fondeo de la wallet | 7 días |
| Pool soportado | Uniswap V2, V3 (V4 marcado con 4️⃣) |

## Cómo se ve una alerta

```
[12] 🍌 PEPE Pepe 1.2Ξ 🏦 Binance · 14 🐳 3h
👶🏻 18 buys · 🔶 2 partial · ♦️ 1 full · ⏳ 0 dormants
MC: 850k | CA: 2h
0x6982508145454ce325ddbe47a25d4ec3d2311933
DexScreener · Telegram · X
```

### Línea por línea

**Línea 1 — `[12] 🍌 PEPE Pepe 1.2Ξ 🏦 Binance · 14 🐳 3h`**

- `[12]` = **counter**: 12ª alerta de este token en este feed. Cuanto más alto, más interés acumulado
- `🍌` = el router usado por la freshie. Aquí BananaGun. Otros: Ⓜ️ Maestro, 🌸 Bloom, 🔵 Based, 〽️ Permit2/Sigma, 🦄 Uniswap
- `PEPE Pepe` = ticker + nombre (link a Etherscan)
- `1.2Ξ` = ETH gastado en esta compra
- `🏦 Binance · 14` = la freshie fue fondeada desde Binance Hot Wallet 14
- `🐳` = la compra excede 1 ETH (🐬 sería ≥0.5 ETH)
- `3h` = hace 3 horas que la wallet fue fondeada (= edad de la freshie)

**Línea 2 — Counters BBB**

- `👶🏻 18` = 18 freshies han comprado este token (acumulado)
- `🔶 2` = 2 ventas parciales de freshies
- `♦️ 1` = 1 venta total
- `⏳ 0` = compras de wallets dormants (que llevaban mucho tiempo sin actividad)

Estos counters son el **histórico** del token, no solo de esta alerta.

**Línea 3 — `MC: 850k | CA: 2h`**

- MC = Market Cap (FDV si no hay MC en Gecko)
- CA = Coin Age (edad del primer pool del token)

**Línea 4 — Address completa**, clickable.

**Línea 5 — Socials.** DexScreener siempre va primero (es el fallback si no hay Telegram/X/Web).

## Cuándo prestar atención

✅ **Buenas señales:**
- Counter `[1]` o `[2]` y `👶🏻` alto rápido → muchas freshies entrando temprano
- ⭐️ (first mention) + 🐳 + funder no-CEX → smart money fresco
- MC < 1M + CA muy joven (< 1h) → token nuevo con tracción inmediata

❌ **Malas señales:**
- `♦️ + 🔶` ya superan al `👶🏻` → freshies saliendo
- Edad de freshie muy alta (varios días) → no es realmente "fresh"
- MC > 100M y aún sale alerta → ya es público

## Botones inline disponibles

Cada alerta lleva 2 filas de botones:

**Fila info (callbacks):**
- `👶🏻 N` → ver lista freshies que compraron
- `🔶 N` → ver partial sells
- `♦️ N` → ver full sells
- `⏳ N` → ver dormants

**Fila trading (URLs):**
- 🌸 Bloom · 〽️ Sigma · Ⓜ️ Maestro · 🔵 Based — abre el bot con el contrato precargado

---

Siguiente: [Low MC Freshies](low-mc-freshies.md)
