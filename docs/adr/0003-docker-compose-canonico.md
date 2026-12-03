# ADR 0003 — Docker Compose canônico no yby-core

**Escopo:** produto/fronteira (YBY)

- Status: Aceito
- Data: 2026-12-02

## Contexto

Existem `docker-compose.yml` em YBY, FRANK_ZER0 e `open-webui/docker-compose.yml` em yby-seed-local. Duplicatas divergem portas, segredos e serviços.

## Decisão

O **único Compose canônico** do ecossistema YBY é:

`https://github.com/FRANK1-AZZA-Tekk/yby-core` → `docker-compose.yml` (+ scripts `scripts/start.sh`, perfil `--private`).

Regras:

1. Outros repos **não** publicam Compose “oficial”.
2. Compose em legados / seed-local = **histórico ou ops pessoal** — apontar para yby-core.
3. YBY pode manter Compose legado apenas marcado como **não canônico** até remoção futura.
4. Não alterar portas/serviços neste ADR; mudanças de stack seguem ADRs do Core.

## Alternativas

1. Compose canônico no YBY — rejeitado (produto ≠ runtime).
2. Compose no SEED — rejeitado (SEED é CLI; Core orquestra stack).

## Consequências

- Onboarding: clonar yby-core e `./scripts/install.sh`.
- Benchmarks em yby-seed-local continuam válidos sem substituir o Core.

## Fronteiras

- Não copiar Compose de YBY ou yby-seed-local para o Core.
- Não expor portas fora de `127.0.0.1` sem ADR de segurança.

## Critérios de aceite

- [x] ADR + docs YBY/Core apontam Compose canônico.
- [ ] Compose em yby-seed-local marcado deprecated.
- [ ] README YBY deixa claro que o Compose local não é SoT.

## Riscos

- Usuários com stacks antigas (FRANK_ZER0) podem quebrar se seguirem README legado.

## Referências

- yby-core `docker-compose.yml`, `docs/instalacao.md`
- [ADR 0001](0001-repositorios-canonicos.md)
