# Contratos de integração do YBY

Este documento define as fronteiras entre os repositórios do ecossistema YBY.

## Repositórios

| Repositório | Responsabilidade |
|---|---|
| YBY | Produto, visão, requisitos, roadmap e ADRs de produto |
| yby-core | Orquestração, API, HITL, integrações e Docker Compose canônico |
| yby-seed | Runtime local, skills, voz, segurança e vault |
| yby-watch | Firmware do wearable, cliente fino |
| yby-seed-local | Benchmarks, evidências e testes locais |

## Regras

1. O Docker Compose canônico vive apenas em `yby-core`.
2. O repositório `YBY` não deve conter runtime executável no branch `main`.
3. Novas funcionalidades de runtime vão para `yby-seed` ou `yby-core`.
4. O firmware do wearable vive exclusivamente em `yby-watch`.
5. Benchmarks e evidências locais vivem em `yby-seed-local`.
6. Decisões de produto são registradas como ADRs em `YBY/docs/adr/`.
7. Decisões técnicas de stack, Compose e memória são registradas em `yby-core/docs/adr/`.
8. Nenhuma chave, token ou segredo deve ser commitado.

## Fluxo de dados

```text
YBY Watch / celular / fones
        |
        | BLE / MQTT / HTTPS
        v
yby-core (orquestrador)
        |
        +--> yby-seed (voz, skills, safety, vault)
        +--> Ollama / modelos locais
        +--> RAG / memória
        +--> automações e integrações
```

## Responsabilidades por evento

| Evento | Produtor | Consumidor | Ação |
|---|---|---|---|
| Comando de voz | yby-watch ou cliente | yby-core | Roteia para STT e LLM |
| Transcrição concluída | yby-seed | yby-core | Envia texto para interpretação |
| Intenção reconhecida | yby-core | yby-seed | Executa skill ou automação |
| Resposta textual | yby-core | yby-seed | Converte em fala quando aplicável |
| Evento de sensor | yby-watch | yby-core | Registra, avalia e dispara regra |
| Atualização de perfil | yby-core | yby-seed | Atualiza preferências e contexto |

## Perfil do usuário

O perfil do usuário é gerado pelo onboarding e armazenado como `yby_profile.json`.

Ele deve conter apenas preferências e configurações não sensíveis. Dados sensíveis permanecem no vault local do `yby-seed`.

## Privacidade

- O modo local-first é o padrão.
- Telemetria é desativada por padrão.
- Nenhum dado pessoal deve sair do dispositivo sem consentimento explícito.
- Modelos e adapters LoRA devem permanecer sob controle do usuário.
