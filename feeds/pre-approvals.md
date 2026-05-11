# Pre-Approvals

> **El feed más valioso del bot.** Detecta wallets aprobando un token **antes** de que abra liquidez = snipers preparándose.

## Filosofía

Antes de comprar un token con un bot (BananaGun, Maestro, Sigma…), tienes que **aprobar** ese token al router del bot. Si 10 wallets distintas aprueban el mismo token que **aún no tiene pool** = están preparadas para snipear el mismo lanzamiento.

Eso es información premium. Significa que:
1. **Alguien sabe cuándo va a abrir LP** (insider, dev, comunidad cerrada)
2. **Hay un grupo coordinado** (típicamente un Discord/TG privado)

Detectar esto antes del launch = poder posicionarse antes que el público.

## Cómo funciona

1. Por cada bloque, escaneamos `Approval` events ERC-20
2. Filtramos: solo si el `spender` es un **router de sniper-bot conocido** (BananaGun, Maestro, Bloom, Based, Permit2/Sigma, Uniswap, 1inch…)
3. El token aprobado tiene que estar en `deployments` con `state='PRE_LAUNCH'` (sin pool aún)
4. Contamos approvers únicos por token
5. Cuando se cruza un **escalón** (5, 10, 15, 20, +10) → dispara alerta

## Cómo se ve

```
🟢 BEAR Nietzschean Brown Bear (escalón 15)
0xbdd330d2e415f8ffd62eb59afbe8d7bf1a4e1bdf

Deployer: 0xf06d…35ca
Funding: 0.150Ξ 6h

Taxes: 0% | 0%

Approvers: 15 (escalón 15)
Total balance: 25.943Ξ
Multiwallets: 33%
Fresh wallets: 13%

🟢 0x21b8…93ac 0.210Ξ ? Ⓜ️
🔴 0xc81f…25f4 0.384Ξ 14h MEXC · Hot Wallet Ⓜ️
🟢 0x759d…2284 1.283Ξ ? 🍌
...

🟢 wallet con historial · 🔴 freshie (<7d, fondeada de CEX/bridge)
🍌 BananaGun · Ⓜ️ Maestro · 🌸 Bloom · 🔵 Based · 〽️ Permit2 · 🦄 Uniswap
```

### Línea por línea

**Líneas 1–2:** token name + ticker (link Etherscan) + CA.

**Líneas 3–4:** deployer + funding (mismo formato que Unique Contracts).

**Línea Taxes / Max T/W** (si el contrato expone los getters).

**Bloque de estadísticas:**

- `Approvers: N (escalón X)` = total y nivel actual. Los escalones son 5, 10, 15, 20, después +10 (30, 40…)
- `Total balance: XΞ` = suma del ETH de todas las wallets approvers. Cuanto más alto, más pólvora hay esperando
- `Multiwallets: N%` = % de approvers que **comparten funder NO-CEX** con otra approver. Alto = cluster coordinado. Excluye CEX porque "10 wallets de Binance" es lo normal
- `Fresh wallets: N%` = % de approvers que son freshies (<7d desde fondeo)

**Lista de approvers** (hasta 30 primeros):

`<emoji> <wallet> <balance> <edad-wallet> <funder> <emoji-router>`

- 🟢 = wallet con historial (no freshie)
- 🔴 = freshie (sospechosa de coordinación)
- Balance, edad y funder solo aparecen si los conocemos (si dice `?` es que la wallet no es freshie y no tenemos su edad histórica)
- Emoji router = qué bot usaron para aprobar (🍌 BananaGun, Ⓜ️ Maestro, etc.)

**Footer explicativo** = leyenda de emojis para que cualquiera lo entienda.

## Escalones

| Escalón | Significado |
|---|---|
| **5** | Primera señal — alguien sabe algo |
| **10** | Confirmación — comunidad real esperando |
| **15** | Coordinación grande |
| **20** | Lanzamiento "blue chip" o pump muy esperado |
| **30, 40, +10** | Ya es chollo público |

Cada escalón se emite **una sola vez por token** (dedupe). No te llegará spam.

## Cuándo prestar atención

✅ **MUY interesante:**
- Escalón 5 + Multiwallets > 30% → cluster claro, 5 wallets coordinadas
- Total balance alto (>10 ETH) en escalón 5–10 → snipers con pólvora
- Mezcla de routers (Banana + Maestro + Bloom) → no es un solo group, hay varias comunidades atentas
- Fresh wallets % bajo (10–20%) → wallets con historial = más legítimo

❌ **Sospechoso:**
- Fresh wallets % muy alto (>70%) → puede ser el propio dev creando wallets para falsear hype
- Multiwallets 0% y todos vienen del mismo CEX → no es cluster, es retail normal
- Total balance muy bajo (<1 ETH total entre 10 wallets) → wallets vacías de relleno

## El ciclo completo

```
Deploy ERC-20 → state='PRE_LAUNCH' (Unique Contracts alert)
              ↓
Approvers acumulan → escalón 5 → Pre-Approval alert
                  → escalón 10 → Pre-Approval alert
                  → escalón 15 → Pre-Approval alert
              ↓
Alguien abre LP → state='LAUNCHED' (Launched alert)
              ↓
Si las freshies compran → entran al feed Big/Low MC Freshies
```

---

Siguiente: [Launched](launched.md)
