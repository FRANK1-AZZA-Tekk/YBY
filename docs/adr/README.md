# ADRs de produto — YBY

Decisões de **produto/fronteira** do ecossistema. ADRs de **stack** (Compose, Mem0, n8n, harness, orquestração) vivem em [yby-core/docs/adr](https://github.com/FRANK1-AZZA-Tekk/yby-core/tree/main/docs/adr).

**Escopo desta árvore:** produto/fronteira (YBY).

## Índice cruzado

| Árvore | Repositório | Escopo |
|---|---|---|
| Produto / fronteira | **YBY/docs/adr/** (este) | Visão, produto, limites, decisões de negócio |
| Stack / infraestrutura | [yby-core/docs/adr/](https://github.com/FRANK1-AZZA-Tekk/yby-core/tree/main/docs/adr) | Compose, Mem0, n8n, Jev, harness, orquestração |

### Regras

- Números iguais **não** são o mesmo documento — cite sempre o repositório.
- ADRs de produto ficam aqui; ADRs de stack ficam no yby-core.
- Não mover ADRs entre árvores; não renumerar ADRs existentes.
- Cada ADR declara `**Escopo:**` no cabeçalho.

## Índice (produto)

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

## Colisões de numeração (produto ≠ stack)

| Nº | Produto (YBY) | Stack (yby-core) |
|---|---|---|
| 0001 | [Repositórios canônicos](0001-repositorios-canonicos.md) | [Mem0 ≠ RAG](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0001-mem0-nao-e-rag.md) |
| 0002 | [Fontes de verdade](0002-fontes-de-verdade.md) | [Open Notebook KB](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0002-open-notebook-kb.md) |
| 0003 | [Compose canônico (produto)](0003-docker-compose-canonico.md) | [n8n como mãos](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0003-n8n-como-maos.md) |
| 0004 | [Memória tripartite](0004-memoria-tripartite.md) | [Vane + SearXNG](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0004-vane-searxng.md) |
| 0005 | [Fronteira Core × SEED](0005-fronteira-core-seed.md) | [Modo privado total](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0005-modo-privado-total.md) |
| 0006 | [yby-watch canônico](0006-yby-watch-canonico.md) | [Wearable cliente fino](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0006-wearable-cliente-fino.md) |
| 0008 | [Telemetria default off](0008-telemetria-default-off.md) | [Nod / privacidade / limites](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0008-nod-privacidade-e-limites-do-yby.md) |
| 0009 | [Browser agent fora do privado](0009-browser-agent-fora-privado.md) | [Jev opcional](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0009-jev-camada-opcional-decisoes.md) |

### Temas sobrepostos (não ambíguos de árvore — só correlacionar)

| Tema | Produto | Stack |
|---|---|---|
| Nod | [0007](0007-nod-referencia.md) | [0008](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0008-nod-privacidade-e-limites-do-yby.md) |
| Memória | [0004](0004-memoria-tripartite.md) | [0001](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0001-mem0-nao-e-rag.md) / [0002](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0002-open-notebook-kb.md) |
| Privacidade / browser / telemetria | [0008](0008-telemetria-default-off.md), [0009](0009-browser-agent-fora-privado.md) | [0005](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/0005-modo-privado-total.md) |
| Compose *onde* vive | [0003](0003-docker-compose-canonico.md) | implementação no repo Core (sem ADR “Compose file” dedicado; ver `docs/compose-canonico.md`) |

Índice stack completo: [yby-core/docs/adr/README.md](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/adr/README.md).

Data de consolidação: 2026-12-02. Índice cruzado: 2026-12-03.
