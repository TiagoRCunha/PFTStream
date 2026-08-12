# AGENTS.md — PFT Stream

> Contexto para agentes de IA trabalhando neste repositório.

## Bounded context

Streaming ao vivo: ingestão **RTMP** (Node-Media-Server), empacotamento **HLS** (ffmpeg → MinIO) e ciclo de vida da live. **Dono da `StreamKey`** (geração/regeneração e validação local no ingest). Não faz transcodificação VOD (isso é o PFTTranscode).

## Stack e estrutura

Node.js + NestJS + TypeScript, arquitetura hexagonal (Ports & Adapters). Container mais pesado (Node-Media-Server + ffmpeg).

```
src/
  domain/           # entidades, value objects, enums, eventos (puro)
  application/      # casos de uso + ports
  infrastructure/   # adapters: http, ws, persistence, broker, mail, storage
  main.ts           # composition root
test/
  unit/ integration/ e2e/
```

Convenções completas em [`PFTDocs/architecture/stack.md`](../PFTDocs/architecture/stack.md).

## Decisões que afetam este serviço (ADRs)

- ADR 0001: Registrar decisões de arquitetura (obrigatório seguir o formato).
- ADR 0004: RTMP para ingestão (OBS) + entrega HLS (segmentos no MinIO servidos pelo Nginx).
- ADR 0005: RabbitMQ transporta **somente** eventos/commands assíncronos — eventos de live (status/transições).
- ADR 0011: **a ingestão RTMP vive no PFTStream** (Node-Media-Server, adaptador `RtmpAdapter`); o ffmpeg gera HLS; o **Nginx é apenas edge/ingress** (TLS, `/api`, `/ws`, cache/entrega de HLS com MinIO como origem). O ciclo de vida da live (validação de key, status, eventos) fica no domínio deste serviço.
- ADR 0013: **a `StreamKey` pertence ao PFTStream** e é validada **localmente** contra o PostgreSQL no momento do ingest — sem round-trip HTTP para o PFTIdentity. Endpoints de gerar/regenerar key exigem JWT validado no Gateway.

## Contratos usados (@pft/contracts)

- Versão exata no `package.json` (`"@pft/contracts": "x.y.z"` — nunca `latest`).
- DTOs/eventos que este serviço **publica**: `LiveStatusChanged` (eventos de live), `StreamKeyGenerated`.
- DTOs/eventos que este serviço **consome**: — (não consome eventos de outros serviços de negócio).

## Ports & adapters

| Port | Adapter | Infra |
|---|---|---|
| `StreamRepositoryPort` | `StreamRepository` | PostgreSQL/TypeORM |
| `RtmpIngestPort` | `RtmpAdapter` | Node-Media-Server (RTMP :1935) |
| `HlsPackagerPort` | `FfmpegHlsAdapter` | ffmpeg |
| `HlsStoragePort` | `MinioHlsStorage` | MinIO |
| `StreamEventsPort` | `RabbitStreamEvents` | RabbitMQ |

## Comandos

```bash
npm run lint
npm run test            # unitários (ports mockados)
npm run test:integration
npm run test:e2e
```

- Cobertura mínima obrigatória: **80%** (gate no CI).
- TDD: Red (teste do use case) → Green (application) → Refactor (Clean Code/SOLID).
- Consumidores idempotentes (toleram entregas duplicadas do broker).

## Referências

- Diagramas C4/UML deste serviço em `PFTDocs/architecture/` (ver índice em `PFTDocs/context/README.md`).
- Regras de release: `PFTDocs/templates/service/blueprint.md`.
