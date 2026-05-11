# Flujo general por bloque

Cada vez que llega un bloque nuevo de Ethereum (~12s), el sistema ejecuta esta secuencia:

```
┌──────────────────────────────────────────────────────────────┐
│ 1. BlockPoller detecta nuevo block_number (HTTP poll 2.5s)   │
└──────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────┐
│ 2. eth_getBlockByNumber (con todas las txs)                  │
└──────────────────────────────────────────────────────────────┘
                              ↓
┌──────────────────────────────────────────────────────────────┐
│ 3. eth_getLogs UNIFICADO (1 sola call por bloque):           │
│    - Swap V2 / Swap V3                                       │
│    - PairCreated / PoolCreated / Initialize (V4)             │
│    - Mint V2 / Mint V3                                       │
│    - Approval (ERC-20)                                       │
│    Luego separa logs por topic[0]                            │
└──────────────────────────────────────────────────────────────┘
                              ↓
        ┌─────────────────────┼─────────────────────┐
        ↓                     ↓                     ↓
┌──────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ A) Detector  │    │ B) Detector     │    │ C) Detector     │
│ Freshie      │    │ Deploys ERC-20  │    │ Launch (Mint)   │
│ (txs value>0)│    │ (tx.to == null) │    │ (PairCreated +  │
│              │    │                 │    │  Mint events)   │
└──────────────┘    └─────────────────┘    └─────────────────┘
        ↓                     ↓                     ↓
┌──────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ classifyFunder│    │ uniqueContract  │    │ emitLaunched    │
│ Watcher.scan  │    │ Alert           │    │ Alert (re-emit) │
│ Swaps         │    └─────────────────┘    └─────────────────┘
└──────────────┘                                    
        ↓                                            
┌──────────────┐    ┌─────────────────┐
│ tokenEmitter │    │ D) Detector     │
│ (Big/Low MC) │    │ Pre-Approval    │
└──────────────┘    │ (Approval logs) │
                    └─────────────────┘
                              ↓
                    ┌─────────────────┐
                    │ preApproval     │
                    │ Emitter (5/10/  │
                    │ 15/20/+10)      │
                    └─────────────────┘
                              ↓
              setLastBlockProcessed(block, hash)
```

## Detalle por paso

### 1. BlockPoller
- Pregunta `eth_blockNumber` a Ankr cada 2.5s.
- Cuando ve un número mayor que el último, emite todos los bloques desde `last+1` hasta ese número como "newHeads".

### 2. eth_getBlockByNumber
- Descarga el bloque con todas las txs serializadas.
- De aquí salen: candidatos a freshie (value>0), deploys (to=null), mapping txHash→tx.to (para resolver router).

### 3. eth_getLogs unificado
- En una sola call pedimos todos los topics que nos interesan.
- Optimización clave: pasar de 3 calls a 1 ahorra ~66% del consumo de RPC.

### 4. Detectores en serie
- **Freshie** persiste eventos + clasifica funders + registra para watcher
- **Watcher scanSwaps** revisa si freshies activas compraron en este bloque → dispara token alerts
- **deployDetector** detecta ERC-20 nuevos → unique contracts alert + insert en `deployments`
- **launchDetector** procesa Mints → marca PRE_LAUNCH → LAUNCHED + emite Launched alert
- **preApprovalDetector** procesa Approvals → cuenta approvers + escalones

### 5. Persiste estado
- `setLastBlockProcessed` guarda el último block + hash en `ingest_state` para recovery tras restart.

## Background workers (no por bloque)

| Worker | Frecuencia | Función |
|---|---|---|
| **AthTracker** | Cada 5 min | Actualiza ATH MC de cada token + marca rugs (⬛) |
| **ArkhamHarvester** | Cada 10 min | Resuelve funders desconocidos vía Arkham API |
| **FreshieWatcher prune** | Cada 10 min | Elimina freshies expiradas (>7d) |
| **BotListener** | Continuo | Polling de Telegram para callbacks + /check |

---

Siguiente: [Detección de freshies](freshies.md)
