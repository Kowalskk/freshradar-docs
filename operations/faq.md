# FAQ

## ¿Cuántas alertas recibiré al día?

Depende del feed:

| Feed | Volumen típico |
|---|---|
| Big Freshies | 30–80 / día |
| Low MC Freshies | 150–400 / día |
| Unique Contracts | 50–200 / día |
| Pre-Approvals | 5–30 / día (alta señal, baja frecuencia) |
| Launched | 1–10 / día |

## ¿Cuánto retraso hay entre la tx y la alerta?

- **Detección del bloque:** 1–3s (polling HTTP)
- **Procesado del bloque:** 2–15s (depende de complejidad y rate limits)
- **Envío Telegram:** <1s

Total: **alerta ~3–18s después de que la tx se incluya en un bloque.**

## ¿Por qué a veces un token aparece en Big Freshies pero NO en Low MC Freshies (o viceversa)?

Filtros distintos:

- Big Freshies: ETH ≥ 0.5 AND MC ≤ 500M
- Low MC Freshies: ETH ≥ 0.02 AND MC ≤ 500k

Token con MC 800k y compra 0.6 ETH → entra solo a Big Freshies.
Token con MC 400k y compra 0.05 ETH → entra solo a Low MC Freshies.
Token con MC 400k y compra 0.6 ETH → entra a **ambos**.

## ¿Por qué Multiwallets % es 0 a veces?

Significa que **ningún approver comparte funder no-CEX con otro approver**. Si 15 wallets vienen todas de Binance distintas o de diferentes fuentes, no hay cluster detectable. CEX está excluido del cálculo para no falsear (todos los retail vienen de CEX).

## ¿Por qué algunos approvers salen como `?` en edad o funder?

Porque la wallet **no es freshie reciente** ni la vimos en `fresh_events` históricos. Conocer la edad de una wallet random requiere consultar su historial completo on-chain (caro). Lo dejamos en `?` para no gastar RPC en data marginal.

## ¿Por qué dormants siempre marca ⏳ 0?

Bug conocido. La feature de detección de dormants usa `alchemy_getAssetTransfers`, método propietario de Alchemy. Ahora corremos en Ankr → método no soportado. Fix pendiente (fallback a Etherscan API o quitar feature).

## ¿Puedo usar /check en privado con el bot?

No. Solo funciona en el canal de Pre-Approvals. Si necesitas verificar un token, mándalo ahí.

## ¿El bot soporta BSC?

Parcialmente. La arquitectura es chain-agnóstica, pero algunas integraciones (router lists, funder lists, alerts) están centradas en Ethereum. BSC tiene su propio feed Big/Low MC Freshies pero menos pulido.

## ¿Cómo se decide el counter `[N]` de la alerta?

Por feed y por token. La primera alerta de un token en `big_freshies` es `[1]`. La segunda `[2]`, etc. Los counters son independientes entre feeds (Big Freshies y Low MC Freshies cuentan por separado).

## ¿Qué pasa si Telegram falla / si el bot se reinicia?

- Si Telegram da 429/timeout → la alerta se loguea como `send failed` pero el resto del sistema sigue
- Si el bot se reinicia → recupera el último bloque procesado de `ingest_state` y arranca desde ahí (sin perder bloques)
- Watcher activos de freshies se recuperan de `active_freshies`

## ¿Los referrals me cobran algo?

No. Los botones de Bloom/Sigma/Maestro/Based llevan el referral del operador del bot. Tú no pagas extra — es el bot trader quien comparte su comisión con el referrer.

---

Volver al [índice](../README.md).
