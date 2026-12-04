# Repositórios do ecossistema YBY

## Canônicos

| Repo | URL | SoT |
|---|---|---|
| YBY | https://github.com/FRANK1-AZZA-Tekk/YBY | Produto |
| yby-core | https://github.com/FRANK1-AZZA-Tekk/yby-core | Compose + orquestrador |
| yby-seed | https://github.com/FRANK1-AZZA-Tekk/yby-seed | CLI / safety / vault |
| yby-watch | https://github.com/FRANK1-AZZA-Tekk/yby-watch | Firmware |

## Relacionados / legado (não canônicos)

| Repo | Destino |
|---|---|
| YBY-brasil | Stub superseded (`ARCHIVE.md`) — não canônico; não usar para features |
| YBY-YOU-BY-YOURSELF | Stub superseded (`ARCHIVE.md`) — não canônico; não usar para features |
| FRANK_ZERO | Arquivar (stub) |
| FRANK_ZER0 | Arquivar após extração de lições hardware |
| empathic-voice-interface-starter | Arquivar (referência EVI) |
| yby-seed-local | Ops/benchmarks pessoais; Compose **deprecated** → yby-core |
| codexskills | Espelho fora do produto — arquivar ou private read-only; auditar skills antes de uso |

## Migração documental (Phase 2)

| Origem | O que migrar | Destino | Não migrar |
|---|---|---|---|
| YBY (já local) | Specs ZERO, architecture/* | permanece / indexado | — |
| FRANK_ZER0 | Blueprint conceitos, lições ESP32/energia | YBY visão + yby-watch docs | Compose, Wi-Fi passwords, dead Arduino como firmware oficial |
| FRANK_ZERO / YBY-brasil / YBY-YOU-BY-YOURSELF | Nada além de ponte histórica | ARCHIVE.md | código (stubs) |
| empathic-voice-interface-starter | Padrões de UI voz (descrição) | docs/architecture/realtime-voice.md (já existe) | app Next.js inteiro |
| yby-core | Contratos wearable (link) | yby-watch docs | app Core |
| yby-watch PR #1 | hardware-map / energy | estrutura docs em main | merge automático sem review |

## Backup Phase 0

Espelhos locais: `/opt/cursor/artifacts/yby-ecosystem-mirrors/` (`*.bundle`, `*.bare.tar`, `hashes-full.sha256`).
Relatório: `/opt/cursor/artifacts/yby-ecosystem-inventory-backup.md`.

## ADRs

- Produto: [docs/adr/](adr/README.md)
- Stack: yby-core `docs/adr/`
