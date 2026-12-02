# Roadmap de produto — YBY

Roadmap **de produto**. Roadmaps técnicos detalhados: [yby-core/docs/roadmap.md](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/roadmap.md), [yby-seed/docs/ROADMAP.md](https://github.com/FRANK1-AZZA-Tekk/yby-seed/blob/main/docs/ROADMAP.md), yby-watch PR/docs.

## Agora (consolidação)

1. SoT clara: YBY / Core / SEED / Watch ([ADR 0001](adr/0001-repositorios-canonicos.md), [ADR 0002](adr/0002-fontes-de-verdade.md)).
2. Compose canônico só no Core ([ADR 0003](adr/0003-docker-compose-canonico.md)).
3. yby-watch estruturado; firmware via PR #1.
4. Legados com `ARCHIVE.md` (sem apagar histórico).

## Próximo

1. Fechar contratos HITL + CalendarPort no Core (ver ADR 0008 do Core).
2. Memória tripartite estável (Mem0 / Open Notebook / vault) — [ADR 0004](adr/0004-memoria-tripartite.md).
3. Watch Core v0.1 em bancada (BLE + energia + HUD).
4. Voz substituível sem quebrar modo privado.

## Depois

1. Perfil isolado opt-in para pesquisa/browser (nunca no privado) — [ADR 0009](adr/0009-browser-agent-fora-privado.md).
2. VPN / acesso remoto seguro (Fase 7 do Core).
3. Avaliar aprendizados do Nod sem integrá-lo — [ADR 0007](adr/0007-nod-referencia.md).

## Não fazer

- Monorepo forçado; apagar legados; mover firmware para Core/SEED; telemetria default-on.
