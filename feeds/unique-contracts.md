# Unique Contracts

> Detecta **deploys ERC-20 nuevos** con bytecode único (no copy-paste de farm masivo).

## Filosofía

La mayoría de tokens nuevos en Ethereum son spam: el mismo template clonado 50 veces al día por el mismo deployer. Pero de vez en cuando alguien deploya algo **realmente nuevo** (bytecode no visto antes o visto ≤3 veces) — eso es lo que este feed captura.

## Cómo decide qué es "único"

1. Cuando aparece un nuevo contrato ERC-20, se calcula su **bytecode checksum** (hash del código sin metadata CBOR)
2. Se busca en la DB cuántos contratos previos tienen el mismo checksum
3. **Si ≤3 → alerta** (es bytecode único o casi único)
4. Si >3 → silencio (es un farm)

Adicionalmente, si el **deployer ya tiene ≥3 deploys sin tracción** (ATH MC < 1000 USD tras 24h) → silencio (spammer).

## Cómo se ve

```
TURBO ($TURBO)
0xa35923162c49cf95e6bf26623385eb431ad920d3

Taxes: 0% | 0%

Deployer: 0xa1b2…3c4d
Funding: 0.080Ξ 12h

Similar contracts (2):
↪️1️⃣ PEPE2 12k$
↪️1️⃣ DOGE3 4.5k$ ⬛
```

### Línea por línea

**Línea 1 — Token name + ticker**, link a Etherscan.

**Línea 2 — Contract address completa.**

**Línea 3 — Taxes** (buy% | sell%). Si el contrato expone getters de tax. `0% | 0%` es habitual en honeypots y en tokens limpios.

**Línea 4 — Deployer**: las primeras y últimas 4 chars de la wallet que deployó. Clickable.

**Línea 5 — Funding del deployer**: cuánto ETH le mandaron y hace cuánto. Si dice `0.080Ξ 12h`, significa que hace 12h alguien fondeó al deployer con 0.08 ETH. Suele ser una freshie.

**Sección Similar Contracts**:
- `↪️1️⃣` = otro token deployado por el **mismo deployer**
- `↪️2️⃣` = otro token deployado por un deployer **conectado al mismo funder**
- `⬛` = ese token previo terminó como rug

## Cuándo prestar atención

✅ **Señales buenas:**
- Sin similar contracts O todos son ATH > 100k → deployer limpio
- Taxes 0/0 + funding reciente (<24h) + deployer fondeado por whale → posible lanzamiento serio
- ⬛ ausente → no es serial-rugger

❌ **Señales malas:**
- 3+ similar contracts con ATH muy bajo → spammer (aunque haya pasado el filtro)
- Mayoría de similar contracts con ⬛ → serial rugger
- Funder del deployer es un mixer → MUY sospechoso

## Relación con Pre-Approvals

Cada deploy detectado aquí entra a la tabla `deployments` con `state='PRE_LAUNCH'`. Si **5+ wallets le ponen approval antes de que abra LP**, salta una alerta Pre-Approval. Cuando finalmente abre LP, salta una alerta `🚀 LAUNCHED`. Ese flujo se explica en [Pre-Approvals](pre-approvals.md).

---

Siguiente: [Pre-Approvals](pre-approvals.md)
