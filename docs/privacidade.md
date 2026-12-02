# Privacidade — YBY

## Níveis

| Nível | Significado | Regra |
|---|---|---|
| P0 | Público | Pode usar rotas externas |
| P1 | Pessoal | Preferir local |
| P2 | Sensível | Local por padrão |
| P3 | Crítico | Confirmação humana; sem ação externa só por LLM |

## Políticas aceitas (2026-12-02)

1. **Telemetria default off** — [ADR 0008](adr/0008-telemetria-default-off.md)
2. **Browser agent fora do modo privado** — [ADR 0009](adr/0009-browser-agent-fora-privado.md)
3. **Nod = referência, não dependência** — [ADR 0007](adr/0007-nod-referencia.md)
4. Modo privado total no Core (`--private`) desliga busca web/Vane
5. Vault/segredos fora do alcance do modelo (SEED)

## Dados no wearable

- Sem gravação contínua por padrão
- Fila offline curta; sem memória de longo prazo de identidade no relógio

## Histórico

Versão curta anterior: [architecture/privacy.md](architecture/privacy.md).
Alinhamento técnico: yby-core ADR 0005 e ADR 0008 (PR #4).
