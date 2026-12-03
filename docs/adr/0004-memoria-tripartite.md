# ADR 0004 — Memória tripartite: Mem0, Open Notebook, Obsidian/vault

**Escopo:** produto/fronteira (YBY)

- Status: Aceito
- Data: 2026-12-02

## Contexto

Memória pessoal, base de conhecimento e vault humano foram tratados como um único “RAG”. Isso gera expectativas erradas e riscos de privacidade.

## Decisão

Três camadas distintas:

| Camada | Sistema | Função |
|---|---|---|
| Memória pessoal / preferências | **Mem0** (no yby-core) | Fatos sobre o usuário; **não** é RAG de documentos |
| Base de conhecimento / notebooks | **Open Notebook** (+ SurrealDB) | Docs, notas estruturadas, RAG de KB |
| Vault humano / long-term | **Obsidian / vault** (fluxo yby-seed) | Notas do usuário, governança humana, export |

Integrações entre camadas são explícitas e opt-in; modo privado não envia vault para nuvem.

## Alternativas

1. Um único store vetorial — rejeitado (mistura identidade e documentos).
2. Só Obsidian — rejeitado (falta API de memória de agente).

## Consequências

- Alinha com yby-core ADR 0001 (Mem0 ≠ RAG) e ADR 0002 (Open Notebook = KB).
- SEED continua responsável por políticas de vault/skills.

## Fronteiras

- Firmware (yby-watch) **não** armazena memória de longo prazo além de fila offline curta.
- Browser agent **não** indexa páginas no vault privado por padrão.

## Critérios de aceite

- [x] Distinção documentada em YBY.
- [x] Referência aos ADRs do Core.

## Riscos

- Drift se PRs do SEED de Obsidian alterarem sem atualizar este ADR.

## Referências

- yby-core ADR 0001, 0002
- yby-seed `docs/MEMORY.md`, PRs Obsidian-vault
