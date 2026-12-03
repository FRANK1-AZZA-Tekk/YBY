# ADR 0007 — Nod como referência, não dependência

**Escopo:** produto/fronteira (YBY)

- Status: Aceito
- Data: 2026-12-02

## Contexto

O Nod (n8n Labs) é um agente pessoal open source com vault, browser, HITL e recibos — útil como referência, incompatível com o modo privado YBY se integrado agora.

## Decisão

Alinhar integralmente ao **yby-core ADR 0008**:

1. Nod **não** é dependência do YBY.
2. Nod **não** entra no Docker Compose canônico.
3. Usar Nod só como referência de trust boundaries, vault fora do modelo, recibos e HITL.
4. Browser/computer-use fora do modo privado (ver ADR 0009).
5. Telemetria YBY default off (ver ADR 0008).

Qualquer proposta de integração exige ADR novo + perfil opt-in isolado.

## Alternativas

1. Integrar Nod no Compose — rejeitado (privacidade, telemetria default-on, hardware/modelo).
2. Ignorar Nod — rejeitado (perde aprendizados de produto).

## Consequências

- Documentação de produto cita Nod com links oficiais, sem submodule/vendoring.

## Fronteiras

- n8n continua como “mãos” (workflows) no Core — distinto do Nod.

## Critérios de aceite

- [x] ADR YBY alinhado ao Core ADR 0008 sem contradição.
- [x] Privacidade/segurança YBY mencionam a decisão.

## Riscos

- Evolução rápida do Nod pode invalidar premissas — revisar anualmente ou sob incidente.

## Referências

- yby-core [ADR 0008](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/cursor/adr-0008-nod-privacidade-8e81/docs/adr/0008-nod-privacidade-e-limites-do-yby.md) (PR #4)
- https://nod.n8n.io/docs/trust/privacy/
