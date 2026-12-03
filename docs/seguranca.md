# Segurança — YBY

## Controles mínimos

1. Não commitar segredos / `.env` reais.
2. Compose canônico escuta só `127.0.0.1`.
3. HITL determinístico (código) para HIGH/CRITICAL — LLM-as-checker nunca é única barreira.
4. Sanitização de prompts/egress no SEED antes de cloud opt-in.
5. BLE do watch: pareamento explícito; sem mic permanente no MVP.
6. Dependências com telemetria upstream: desligar ou isolar.

## Fronteiras de confiança

| Zona | Confiança |
|---|---|
| yby-core localhost | Alta (máquina do usuário) |
| yby-seed vault | Alta; modelo não lê segredos |
| Conteúdo web / apps | Não confiável (não vira ordem) |
| Nod / browser agents | Fora do path privado |

## Incidentes / secret scan

Phase 0: hits em testes do SEED (fixtures) e placeholders/legado FRANK_ZER0 (incl. Wi-Fi password em sketch histórico — **não migrar**).

## Referências

- yby-seed `docs/SECURITY.md`
- yby-core `docs/seguranca.md`
- [ADR 0005](adr/0005-fronteira-core-seed.md), [ADR 0008](adr/0008-telemetria-default-off.md)
