# /check `<contrato>`

> Consulta on-demand el estado actual de cualquier token en el canal Pre-Approvals.

## Uso

En el canal de **Pre-Approvals**, escribe cualquiera de estos:

- `/check 0xbdd330d2e415f8ffd62eb59afbe8d7bf1a4e1bdf`
- `0xbdd330d2e415f8ffd62eb59afbe8d7bf1a4e1bdf` (solo la dirección también vale)

El bot responde como reply al mismo mensaje, en segundos.

## Qué te devuelve

### Caso 1: token conocido en PRE_LAUNCH

```
Nietzschean Brown Bear ($BEAR)
0xbdd330d2e415f8ffd62eb59afbe8d7bf1a4e1bdf

Estado: ⏳ PRE_LAUNCH (sin pool)
Approvers: 15
```

→ El token aún no tiene LP. Hay 15 wallets aprobadas esperando.

### Caso 2: token conocido en LAUNCHED

```
Nietzschean Brown Bear ($BEAR)
0xbdd330d2e415f8ffd62eb59afbe8d7bf1a4e1bdf

Estado: 🚀 LAUNCHED
Lanzado hace: 23m
Pool: 0xabcd1234… (uniswap_v2)
Approvers: 17
```

→ Ya abrió LP hace 23 minutos. 17 approvers acumulados al momento del launch.

### Caso 3: token desconocido

```
Token desconocido
0x1234...

No tenemos este token en deployments (deploy fuera de cobertura o pre-tracking).
Approvers registrados: 0
```

→ No vemos ese contrato en nuestra DB. Puede ser:
- Token muy antiguo (pre-cobertura)
- Deploy en una cadena distinta
- Dirección inválida

## Para qué sirve

- **Verificación antes de comprar:** ves un token en otro Telegram y quieres saber si nuestro bot lo tracked → /check
- **Confirmar approvers actuales:** la alerta llegó hace 20 min con escalón 10. ¿Ya hay 20? → /check
- **Saber si lanzó:** seguías un PRE_LAUNCH, no recibiste alert de LAUNCHED, dudas → /check te dice el estado real ahora

## Limitaciones

- Solo funciona en el canal Pre-Approvals (no en DM ni otros canales)
- Solo Ethereum mainnet (no BSC ni otras)
- El número de approvers refleja solo los detectados via routers conocidos (BananaGun, Maestro, Bloom, Based, Permit2, Uniswap, 1inch, etc.). Approvals a routers exóticos no se cuentan.

---

Siguiente: [Botones inline](inline-buttons.md)
