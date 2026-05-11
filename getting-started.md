# Cómo leer una alerta

Todas las alertas siguen el mismo principio: **5 líneas, cada una con un significado claro**. No hace falta saber Solidity ni mirar Etherscan. Si entiendes los emojis, entiendes el mensaje.

---

## Las 4 preguntas que toda alerta responde

Antes de mirar emojis ni números, identifica estos 4 datos:

1. **¿Qué token es?** → Línea 1 (nombre + ticker, clickable a Etherscan)
2. **¿Quién está comprando/aprobando?** → Wallets listadas con emoji 🟢 (clean) o 🔴 (freshie)
3. **¿De dónde sale el dinero?** → Funding source (Binance, Coinbase, MEXC, bridge, whale anónima…)
4. **¿Hay clústers?** → Multiwallets % alto = wallets conectadas entre sí = posible coordinación

Si las 4 dan señales coherentes, la alerta tiene peso. Si no, suele ser ruido.

---

## Anatomía visual común

```
[N] 🍌 SYMBOL Name 0.5Ξ 🏦 Binance · 14 5h
👶🏻 8 buys · 🔶 1 partial · ♦️ 0 full · ⏳ 0 dormants
MC: 230k | CA: 3h
0xabcd...1234
DexScreener · Telegram · X
```

- **Línea 1** = la primera mirada: emoji router + ticker + ETH comprado + funding source + edad del fondeo
- **Línea 2** = histórico BBB: cuántas freshies han comprado, cuántas han vendido total/parcial, cuántas dormants
- **Línea 3** = market cap + edad del contrato
- **Línea 4** = contract address (clickable)
- **Línea 5** = links sociales

---

## Tres reglas rápidas para interpretar

### Regla 1 — Mira los counters BBB (línea 2)

`👶🏻 N` = freshies que han comprado. Pocas (1-2) = early. Muchas (>10) = ya están entrando varias = momentum.

`♦️ + 🔶` = freshies que ya venden. Si `♦️` (full sells) es alto → freshies están saliendo → cuidado.

### Regla 2 — Edad importa

Línea 1 termina con la edad del fondeo. `2h` = wallet recién creada hace 2 horas, comprando ya = MUY freshie. `3d` = ya tiene 3 días, menos agresivo.

Línea 3 `CA:` = edad del contrato. `15m` = recién deployado. `3 mo` = token viejo.

### Regla 3 — Funding source es la clave

- 🏦 **CEX (Binance, Coinbase, MEXC, HTX…)** = comportamiento estándar, no único
- 🌉 **Bridge** = dinero viene de otra chain, sospechoso de wash o coord
- 🌀 **Mixer** = MUY sospechoso
- 🐳 **WHALE / Anon EOA con muchos fondos** = wallet con historial, suele ser smart money
- 🤖 **MEV / DEX_AGG** = bot, ruido

---

## Cuándo activarse (heurística no oficial)

| Combo | Interpretación |
|---|---|
| ⭐️ first mention + 🐳 + funder = whale + MC < 500k | Smart money entrando temprano. **Vigilar.** |
| Multiwallets 30%+ + 5+ approvers en pre-launch | Cluster preparando snipe. Token va a abrir LP pronto. |
| ⬛ (rug) en Similar Contracts del deployer | Deployer ya tiene rugs previos. **Cuidado.** |
| ♦️ full sells > 50% del 👶🏻 buys en pocas horas | Freshies saliendo. **No entrar.** |

---

Siguiente: [Big Freshies](feeds/big-freshies.md)
