# Requisitos de produto — YBY

## Funcionais (MVP ecossistema)

1. Subir stack local via **yby-core** Compose (modo normal e `--private`).
2. Conversar com LLM local (Ollama) via UI/CLI.
3. Persistir memória pessoal (Mem0) separada de KB (Open Notebook).
4. Executar automações locais (n8n) com HITL para efeitos colaterais.
5. CLI yby-seed com vault e gates de segurança.
6. Wearable exibe status, vibra, confirma ações; processa no PC.
7. Eventos versionados entre nós; degradação documentada.

## Não-funcionais

| ID | Requisito |
|---|---|
| NFR-P1 | Dados P2+ permanecem locais por padrão |
| NFR-P2 | Telemetria default off ([ADR 0008](adr/0008-telemetria-default-off.md)) |
| NFR-P3 | Browser agent fora do modo privado ([ADR 0009](adr/0009-browser-agent-fora-privado.md)) |
| NFR-S1 | Segredos só em vault / `.env` local — nunca commitados |
| NFR-S2 | Portas Compose em `127.0.0.1` |
| NFR-E1 | Watch: sem LLM/ASR/TTS/browser no dispositivo |
| NFR-E2 | Watch: mic/Wi-Fi/LoRa/GNSS off por política no MVP |

## Aceite (produto)

- Documentação SoT em YBY revisável sem ler quatro repos inteiros.
- Um caminho de instalação: yby-core.
- Watch docs descrevem cliente fino e apontam contrato Core.

## Specs detalhadas (existentes)

- [YBY ZERO Spec v0.1](YBY_ZERO_SPEC_v0.1.md)
- Arquitetura: [architecture/](architecture/)
- Core wearable: [yby-watch-core-v0.1](https://github.com/FRANK1-AZZA-Tekk/yby-core/blob/main/docs/yby-watch-core-v0.1.md)
