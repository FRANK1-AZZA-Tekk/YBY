# ADRs de produto — YBY

Decisões de produto/ecossistema. ADRs de stack Docker/orquestração vivem em **yby-core** (`docs/adr/`).

| ADR | Título | Status |
|---|---|---|
| [0001](0001-repositorios-canonicos.md) | Repositórios canônicos | Aceito |
| [0002](0002-fontes-de-verdade.md) | Fontes de verdade | Aceito |
| [0003](0003-docker-compose-canonico.md) | Docker Compose canônico no yby-core | Aceito |
| [0004](0004-memoria-tripartite.md) | Memória tripartite | Aceito |
| [0005](0005-fronteira-core-seed.md) | Fronteira Core × SEED | Aceito |
| [0006](0006-yby-watch-canonico.md) | yby-watch canônico do firmware | Aceito |
| [0007](0007-nod-referencia.md) | Nod como referência | Aceito |
| [0008](0008-telemetria-default-off.md) | Telemetria default off | Aceito |
| [0009](0009-browser-agent-fora-privado.md) | Browser agent fora do modo privado | Aceito |

Data de consolidação: 2026-12-02.

## Numeração vs yby-core

Os ADRs neste repositório são de **produto/fronteira**. Os ADRs em [yby-core/docs/adr](https://github.com/FRANK1-AZZA-Tekk/yby-core/tree/main/docs/adr) são de **stack** (Mem0, Compose, modo privado, harness). Números iguais **não** significam o mesmo ADR — cite sempre o repositório.
