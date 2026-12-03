# ADR 0006 — yby-watch canônico do firmware

**Escopo:** produto/fronteira (YBY)

- Status: Aceito
- Data: 2026-12-02

## Contexto

Sketches Arduino/ESPHome existem em FRANK_ZER0; specs de wearable em yby-core; implementação ESP-IDF avançada em PR de yby-watch. Precisamos de um único canônico.

## Decisão

**yby-watch** é o repositório canônico de firmware, pinout, energia, BLE no relógio e testes HIL.

- yby-core mantém **contrato** e requisitos de integração (`docs/yby-watch-core-v0.1.md`, ADR 0006 do Core).
- YBY mantém visão de produto do wearable.
- FRANK_ZER0 sketches são **históricos**; extrair lições (pinout/energia/BLE), não promover como firmware oficial.
- Cliente fino: **sem LLM, sem browser agent, sem ASR/TTS no relógio**.

## Alternativas

1. Firmware dentro do Core — rejeitado.
2. Manter FRANK_ZER0 como SoT — rejeitado.

## Consequências

- Novas features de relógio abrem PR em yby-watch.
- Migração documental pode espelhar specs do Core em `yby-watch/docs/` com link de origem.

## Fronteiras

- Telemetria no watch é local/opt-in e alinhada a telemetria default-off no ecossistema.
- Não commitar Wi-Fi passwords ou `.env` de sketches legados.

## Critérios de aceite

- [x] ADR + estrutura docs em yby-watch.
- [ ] Firmware ESP-IDF de produção aterrissa via PR dedicado (já existe PR #1).

## Riscos

- `main` de yby-watch ainda quase vazio enquanto PR #1 não mergeia.

## Referências

- yby-core ADR 0006; `docs/yby-watch-core-v0.1.md`
- yby-watch PR #1 (`cursor/yby-watch-core-v01-7a34`)
