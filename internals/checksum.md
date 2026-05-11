# Bytecode checksum (Unique Contracts)

> Cómo decidimos si un contrato ERC-20 es "único" o un clon más de un farm.

## El problema

Hay deployers que sueltan **decenas de tokens al día** copiando el mismo template. Si alertásemos cada deploy, sería ruido infinito. Pero entre todo ese spam, de vez en cuando alguien deploya algo nuevo. Queremos quedarnos solo con eso.

## La solución: checksum del bytecode

1. Cuando vemos un deploy ERC-20, descargamos el `runtime bytecode` con `eth_getCode(addr, blockNumber)`
2. **Quitamos el CBOR metadata** (los últimos bytes que Solidity añade con info del compiler — cambian aunque el código sea idéntico)
3. Hacemos `keccak256(bytecode_sin_metadata)` → checksum único de la lógica
4. Guardamos el checksum en `deployments.bytecode_checksum`

## El filtro

Por cada deploy nuevo:

```sql
SELECT COUNT(*) FROM deployments
WHERE bytecode_checksum = $checksum
  AND contract_addr != $self
```

- **≤3** → alerta Unique Contracts (es bytecode poco visto)
- **>3** → silencio (es un farm masivo del mismo template)

El umbral "3" viene literal de la doc BBB.

## Filtros adicionales

### Spammer detection
Si el **deployer** tiene `≥3 deploys previos` y **ninguno** logró ATH MC > $1000 tras 24h → silencio. Aunque el bytecode sea nuevo, ese deployer es spammer.

### Similar contracts en alerta
Si alertamos, en la alerta mostramos:

- `↪️1️⃣` = tokens previos del **mismo deployer** (con ATH MC y emoji ⬛ si rug)
- `↪️2️⃣` = tokens deployados por wallets **fondeadas por el mismo funder** que este deployer (clusters de deployers)

Eso te dice si el deployer es novato (clean), serial winner, o serial rugger.

## CBOR metadata stripping

El final del bytecode de Solidity tiene una sección CBOR (~50 bytes) con `ipfs hash`, `compiler version`, `experimental flags`. Esa sección cambia entre compilaciones aunque el código sea idéntico. Si no la quitamos, dos contratos exactamente iguales darían checksums diferentes.

Detectamos la sección leyendo los últimos 2 bytes como big-endian uint16 (longitud) y truncando.

---

Siguiente: [Pre-Approvals state machine](pre-approvals.md)
