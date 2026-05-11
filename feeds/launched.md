# Launched (cierre Pre-Approval)

> Resumen final: un token que estaba PRE_LAUNCH **acaba de abrir LP** con liquidez real.

## Filosofía

Esta alerta es el "cierre del ciclo" Pre-Approval. Te dice:

> "El token que llevabas siguiendo con N approvers acaba de lanzarse. Si quieres entrar, es AHORA."

Solo se emite si el token había acumulado al menos 1 approver previo. Tokens sin approvers no generan alerta (sería ruido masivo).

## Cómo se ve

```
🚀 LAUNCHED · Nietzschean Brown Bear ($BEAR)
0xbdd330d2e415f8ffd62eb59afbe8d7bf1a4e1bdf

Pool: 0xabcd1234… (Uni V2)
Approvers acumulados: 17
Tx: 0xdef456…
```

### Cómo se detecta

El detector **NO** marca LAUNCHED cuando ve `PairCreated` (eso sería un pool vacío sin LP). Espera al primer `Mint` event = primer aporte real de liquidez:

- V2: topic `Mint(sender, amount0, amount1)`
- V3: topic `Mint(sender, owner, tickLower, tickUpper, amount, amount0, amount1)`
- V4: `Initialize` (V4 inicializa con liquidez)

Esto evita falsos positivos.

## Cuándo prestar atención

✅ **Casos de oro:**
- Token llegó a escalón 15+ en Pre-Approvals → cluster grande esperando
- Multiwallets > 30% en el último escalón → coordinación
- Total balance approvers > 20 ETH → snipers con pólvora

⚠️ **Cuidado:**
- Si pasaron muchas horas desde el último escalón → el hype puede haber muerto
- Si Approvers acumulados = 1 → no es señal, fue puro azar

## Acción típica

Cuando llega esta alerta, tienes ~1–2 bloques para entrar antes que la mayoría de snipers. Botones de trading rápidos (Bloom/Sigma/Maestro/Based) están disponibles en alertas previas del mismo token vía Pre-Approval.

---

Volver al [índice](../README.md) o ver [/check command](../commands/check.md).
