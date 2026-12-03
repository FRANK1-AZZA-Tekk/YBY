# Visão — YBY

## Em uma frase

YBY é um exocórtex **local-first**: o PC é o cérebro; o telefone é gateway; o relógio é nó corporal fino; a nuvem é opcional e nunca default para dados sensíveis.

## Princípios

- **Function over Form**
- Offline-first com fallback progressivo
- Privacidade por níveis (P0–P3)
- Provedores substituíveis (voz, LLM, busca)
- HITL determinístico para ações HIGH/CRITICAL
- Telemetria default off
- Browser/computer-use fora do modo privado

## Papéis dos nós

| Nó | Função |
|---|---|
| PC / mini-PC (yby-core) | Inferência local, memória, KB, automações |
| CLI (yby-seed) | Agente, vault, skills, safety |
| Smartphone | Áudio, roteamento, bridge BLE |
| YBY Watch | Status, háptico, confirmação, sensores — **sem LLM** |

## Origem histórica

Conceitos vieram de experimentos FRANK / YBY-brasil / EVI starter. Fontes históricas e o que foi migrado: [repositorios.md](repositorios.md).

## Fora de visão (agora)

- Autonomia irrestrita sem HITL
- Treinar modelo próprio como dependência do MVP
- Integrar Nod como runtime (apenas referência — [ADR 0007](adr/0007-nod-referencia.md))
