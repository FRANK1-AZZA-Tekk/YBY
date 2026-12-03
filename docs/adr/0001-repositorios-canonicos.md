# ADR 0001 — Repositórios canônicos do ecossistema YBY

**Escopo:** produto/fronteira (YBY)

- Status: Aceito
- Data: 2026-12-02

## Contexto

O ecossistema YBY espalhou-se por vários repositórios (YBY, yby-core, yby-seed, stubs e legados FRANK/YBY-brasil). Sem fronteiras explícitas, documentação e Compose duplicam-se e a fonte de verdade fica ambígua.

## Decisão

Os repositórios **canônicos** são exatamente quatro:

| Repo | Papel |
|---|---|
| **YBY** | Produto, visão, roadmap, requisitos e ADRs de produto |
| **yby-core** | Orquestrador (FastAPI/LangGraph) + **Docker Compose canônico** |
| **yby-seed** | CLI, safety, vault, skills e runtime local-first |
| **yby-watch** | Firmware / hardware do wearable (cliente fino) |

Qualquer outro repositório do org é **legado, ops pessoal, skills auxiliares ou referência histórica** — não canônico de produto.

## Alternativas

1. Monorepo único — rejeitado (proibido nesta consolidação; aumenta blast radius).
2. Manter YBY-brasil / FRANK_* como canônicos — rejeitado (stubs/legado).
3. Fazer yby-seed o hub de produto — rejeitado (SEED é runtime/CLI; produto fica em YBY).

## Consequências

- Issues e PRs de produto devem apontar para YBY; de stack Docker/orquestração para yby-core; de CLI/safety para yby-seed; de firmware para yby-watch.
- Legados recebem `ARCHIVE.md` e deixam de receber features.

## Fronteiras

- Não mover firmware para Core/SEED.
- Não mover Core/SEED para o repo YBY.
- Não fundir repositórios.

## Critérios de aceite

- [x] Quatro canônicos nomeados e papéis claros.
- [x] Legados listados como não canônicos em `docs/repositorios.md`.
- [ ] PRs de arquivo abertos/preparados nos legados.

## Riscos

- Confusão temporária enquanto PRs antigos ainda apontam só para yby-seed.
- `codexskills` permanece ativo e **não** é arquivado.

## Referências

- [docs/repositorios.md](../repositorios.md)
- yby-core [ADR 0008](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/cursor/adr-0008-nod-privacidade-8e81/docs/adr/0008-nod-privacidade-e-limites-do-yby.md) (PR #4)
