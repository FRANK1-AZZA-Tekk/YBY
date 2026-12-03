# ADR 0002 — Fontes de verdade produto / Core / SEED / Watch

**Escopo:** produto/fronteira (YBY)

- Status: Aceito
- Data: 2026-12-02

## Contexto

Especificações de wearable, privacidade e arquitetura existem em YBY, yby-core e ramos de yby-watch. Sem SoT (source of truth) por domínio, agentes e humanos editam o arquivo errado.

## Decisão

| Domínio | Fonte de verdade | Replica / contrato |
|---|---|---|
| Visão, requisitos, roadmap de produto | **YBY** (`docs/`) | Core/SEED/Watch apenas linkam |
| Compose, serviços Docker, orquestrador | **yby-core** | Outros repos **não** mantêm Compose canônico |
| CLI, vault, safety, skills, budget | **yby-seed** | Core consome contratos; não reimplementa vault |
| Firmware, pinout, energia, BLE no relógio | **yby-watch** | yby-core mantém só contrato de integração |
| ADRs de stack local (Mem0, n8n, privado) | **yby-core/docs/adr** | YBY ADRs de produto alinham e referenciam |

Conflito: prevalece a SoT do domínio; abrir issue no repo canônico correspondente.

## Alternativas

1. Duplicar specs em todos os repos — rejeitado (drift).
2. Só yby-seed como SoT — rejeitado (mistura produto e runtime).

## Consequências

- Migração documental extrai valor dos legados para a SoT e marca originais como históricos.
- Mudanças de porta/serviço só em yby-core.

## Fronteiras

- yby-core pode ter briefs de produto **operacionais** (`docs/yby-*-v0.1.md`) como contrato de implementação; visão de longo prazo vive em YBY.

## Critérios de aceite

- [x] Tabela SoT publicada.
- [x] Docs de produto em YBY apontam para Core/SEED/Watch corretos.

## Riscos

- Docs antigos em YBY (`YBY_DOSSIE_MESTRE_*`) podem divergir até revisão incremental.

## Referências

- [ADR 0001](0001-repositorios-canonicos.md)
- [docs/arquitetura-ecossistema.md](../arquitetura-ecossistema.md)
