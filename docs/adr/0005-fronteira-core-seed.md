# ADR 0005 — Fronteira yby-core × yby-seed

**Escopo:** produto/fronteira (YBY)

- Status: Aceito
- Data: 2026-12-02

## Contexto

Core e SEED ambos lidam com LLM, tools e segurança. Sem fronteira, duplicam engines e políticas.

## Decisão

| Responsabilidade | yby-core | yby-seed |
|---|---|---|
| Docker stack local (Ollama, WebUI, Mem0, n8n, …) | ✅ canônico | ❌ |
| Orquestração app (ports, HITL, wearable bridge) | ✅ | consome/contratos |
| CLI `yby`, ask/run, skills | ❌ | ✅ |
| Vault de segredos / budget cloud / sanitizer | contrato | ✅ implementação |
| Safety gates / confirmação HIGH-CRITICAL | pode orquestrar | ✅ política determinística |
| Produto/visão | link YBY | link YBY |

Princípio: **Core orquestra serviços; SEED executa agente/CLI com safety**.

## Alternativas

1. Fundir Core em SEED — rejeitado (Compose + app vs CLI).
2. Duplicar vault no Core — rejeitado.

## Consequências

- Features de CLI entram em yby-seed; features de compose/orquestrador em yby-core.
- Testes de fronteira devem cobrir contratos, não cópia de código.

## Fronteiras

- Sem cópia de código entre Core e SEED sem plano justificado.
- Sem mover firmware para nenhum dos dois.

## Critérios de aceite

- [x] Tabela de responsabilidades publicada.
- [x] READMEs canônicos apontam um para o outro.

## Riscos

- PRs históricos no SEED ainda carregam “orchestrator Docker” — marcar como legado interno.

## Referências

- [ADR 0001](0001-repositorios-canonicos.md), [ADR 0003](0003-docker-compose-canonico.md)
