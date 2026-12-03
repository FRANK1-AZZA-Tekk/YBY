# ADR 0008 — Telemetria default off

**Escopo:** produto/fronteira (YBY)

- Status: Aceito
- Data: 2026-12-02

## Contexto

Produtos de agente (ex.: Nod) ligam usage telemetry por padrão. O YBY é local-first e privado.

## Decisão

1. **Telemetria YBY = desligada por padrão** em todos os canônicos.
2. Qualquer envio de métricas/uso exige **opt-in explícito** do usuário.
3. Logs locais estruturados (sem egress) são permitidos e preferidos.
4. No yby-watch, telemetria de firmware é local (serial/NVS/BLE autenticado), sem cloud.
5. Alinha ao yby-core ADR 0008.

## Alternativas

1. Telemetria default on anônima — rejeitado.
2. Proibir qualquer métrica — rejeitado (prejudica debug local).

## Consequências

- Features novas não podem “phone home” sem flag e docs.
- CI/analytics de terceiros só com consentimento e fora do modo privado.

## Fronteiras

- Healthchecks localhost ≠ telemetria.
- Crash reports só opt-in.

## Critérios de aceite

- [x] Política documentada em YBY `docs/privacidade.md` e `docs/seguranca.md`.
- [x] Referência cruzada ao Core ADR 0008.

## Riscos

- Dependências upstream com telemetria embutida — mitigar via Compose/env e docs.

## Referências

- yby-core ADR 0005, ADR 0008
- [ADR 0007](0007-nod-referencia.md)
