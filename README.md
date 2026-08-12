# PFT Stream — PFT Microservice

> Streaming ao vivo (RTMP + HLS).

## Visão geral

Ingestão RTMP (**Node-Media-Server**), empacotamento **HLS** via ffmpeg com segmentos no **MinIO**, e ciclo de vida da live (validação de StreamKey, status, eventos). Dono da `StreamKey`.

## Arquitetura

Hexagonal (Ports & Adapters). Ver [`PFTDocs/architecture/stack.md`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/stack.md).

```
src/
  domain/           # entidades, value objects, enums (puro)
  application/      # casos de uso + ports
  infrastructure/   # adapters: http, ws, persistence, broker, mail, storage
  main.ts           # composition root
test/
  unit/ integration/ e2e/
```

## Stack

- Node.js + NestJS + TypeScript
- Ingestão: Node-Media-Server (RTMP) + ffmpeg (HLS)
- Banco: **PostgreSQL** (metadados de streams); **MinIO** (segmentos HLS)
- Broker: RabbitMQ
- Testes: Jest (unit, integration, e2e)

## Requisitos

- Node 20+
- Docker (para testes de integração)

## Rodando local

```bash
npm install
npm run start:dev
```

## Testes

```bash
npm run test          # unitários
npm run test:integration
npm run test:e2e
```

## CI/CD

- CI: lint + testes + cobertura ≥ 80% + build de imagem → GHCR
- CD: deploy automático no tag `v*` (docker compose no VPS)

## Documentação

- Diagramas C4/UML: [`stream.puml`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/c4/level-3/stream.puml), [`stream-domain.puml`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/uml/class/stream-domain.puml), [`stream-ingest-hls.puml`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/uml/sequence/stream-ingest-hls.puml)
- Diagramas UML svg: [`PFT_L3_Stream`](https://github.com/TiagoRCunha/PFTDocs/blob/main/architecture/c4/level-3/PFT_L3_Stream.svg)
- Contexto para agentes de IA (ADRs aplicáveis, ports/adapters): veja o `AGENTS.md` na raiz deste repositório.
