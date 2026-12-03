# Arquitetura do ecossistema YBY

```text
                    ┌──────────── YBY (produto / ADRs) ────────────┐
                    │  visão · requisitos · roadmap · privacidade  │
                    └───────────────┬───────────────┬──────────────┘
                                    │               │
              ┌─────────────────────▼───┐     ┌─────▼──────────────────┐
              │ yby-core                │     │ yby-seed               │
              │ Compose canônico        │     │ CLI · vault · skills   │
              │ Ollama · WebUI · Mem0   │◄───►│ safety · budget        │
              │ Open Notebook · n8n     │     │                        │
              │ orquestrador / ports    │     └───────────┬────────────┘
              └───────────┬─────────────┘                 │
                          │ BLE / eventos                 │
                          ▼                               │
              ┌───────────────────────┐                   │
              │ yby-watch (firmware)  │◄── smartphone ────┘
              │ HUD · sensores · HITL │    (gateway áudio)
              │ cliente fino          │
              └───────────────────────┘
```

## Memória tripartite

Ver [ADR 0004](adr/0004-memoria-tripartite.md).

## Modo privado

Sem web search / Vane / browser agent / telemetria egress. Detalhe: Core ADR 0005 + YBY [privacidade](privacidade.md).

## Compose

Só yby-core é canônico ([ADR 0003](adr/0003-docker-compose-canonico.md)).

## Detalhes por camada

- Event-driven / routing / voice: `docs/architecture/`
- Core OS: yby-core `docs/yby-os-architecture-v0.2.md`
- SEED: yby-seed `docs/ARCHITECTURE.md`
