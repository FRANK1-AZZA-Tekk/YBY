# YBY

**YBY** (You By Yourself) é o repositório **canônico de produto**: visão, requisitos, roadmap e ADRs de ecossistema.

Princípio: **Function over Form**. Local-first. Privacidade por padrão.

## Governança

- [Governança do ecossistema](docs/governance.md)
- [Contratos de integração](docs/integration-contracts.md)

## Ecossistema YBY

SEED executa local; Core orquestra stack/HITL; Watch é cliente fino;
YBY documenta o produto; o resto é arquivo.

| Tipo | Fonte canônica |
|---|---|
| Visão / roadmap macro | YBY |
| ADRs de fronteira (produto) | YBY/docs/adr/ |
| ADRs de stack / Compose / Mem0 | yby-core/docs/adr/ |
| Runtime / skills / voz / safety | yby-seed |
| Orquestração / HITL / integração | yby-core |
| Firmware | yby-watch |
| Benchmarks | yby-seed-local |
| Histórico | docs/historical/ do dono |
| Decisões runtime D1–D15 | yby-seed/DECISIONS.md |

## Repositórios canônicos

| Repo | Papel |
|---|---|
| **YBY** (este) | Produto / visão / requisitos / ADRs de produto |
| [yby-core](https://github.com/FRANK1-AZZA-Tekk/yby-core) | Orquestrador + **Docker Compose canônico** |
| [yby-seed](https://github.com/FRANK1-AZZA-Tekk/yby-seed) | CLI, safety, vault, voz local, skills |
| [yby-watch](https://github.com/FRANK1-AZZA-Tekk/yby-watch) | Firmware do wearable (cliente fino) |
| [yby-seed-local](https://github.com/FRANK1-AZZA-Tekk/yby-seed-local) | Benchmarks / evidência (Compose local deprecated) |


> O `docker-compose.yml` neste repositório **não é canônico**. Use o Compose em **yby-core**.
> Código em `src/yby_zero/` e `backend/` é **experimental/legado** — novas features de runtime vão para **yby-seed** / **yby-core** ([ADR 0005](docs/adr/0005-fronteira-core-seed.md)).
> Stubs (`YBY-brasil`, `YBY-YOU-BY-YOURSELF`, `FRANK_*`) → manter como arquivo histórico; não usar para features. Hub Watch = **yby-seed** ([WATCH_CONTRACTS](https://github.com/FRANK1-AZZA-Tekk/yby-seed/blob/main/docs/WATCH_CONTRACTS.md)).

## Próximas iniciativas

- [Migrar código legado do YBY para branch legacy/yby-zero](https://github.com/FRANK1-AZZA-Tekk/YBY/issues)
- [Consolidar Docker Compose canônico no yby-core](https://github.com/FRANK1-AZZA-Tekk/YBY/issues)
- [Implementar onboarding YBY com 40 perguntas](https://github.com/FRANK1-AZZA-Tekk/YBY/issues)

## Documentação

- [Visão](docs/visao.md)
- [Roadmap](docs/roadmap.md)
- [Requisitos](docs/requisitos.md)
- [Arquitetura do ecossistema](docs/arquitetura-ecossistema.md)
- [Privacidade](docs/privacidade.md)
- [Segurança](docs/seguranca.md)
- [Repositórios](docs/repositorios.md)
- [ADRs de produto](docs/adr/README.md)
- Specs históricas: [YBY ZERO v0.1](docs/YBY_ZERO_SPEC_v0.1.md), [Dossiê mestre](docs/YBY_DOSSIE_MESTRE_2026-10.md)

## Pilares

1. Eventos versionados.
2. Roteamento por privacidade, latência, custo e capacidade.
3. Voz com providers substituíveis.
4. Privacidade P0–P3.
5. Observabilidade local por interação.
6. Degradação segura e fallback progressivo.
7. Telemetria **default off**; browser agent **fora** do modo privado.
8. Wearable = cliente fino (sem LLM no relógio).

## Desenvolvimento (legado de código neste repo)

Há código experimental/legado de UI/backend neste repositório. Novas features de runtime devem ir para **yby-core** / **yby-seed** conforme [ADR 0005](docs/adr/0005-fronteira-core-seed.md).

```bash
python -m venv .venv
source .venv/bin/activate
make install
make test
```

Nenhuma chave de API deve ser commitada. Use `.env` local a partir de `.env.example`.

## Inventário / backup

Relatório Phase 0 (espelhos + hashes): ver artefato da consolidação e resumo em [docs/repositorios.md](docs/repositorios.md).
