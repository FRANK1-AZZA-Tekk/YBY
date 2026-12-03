# ADR 0009 — Browser agent fora do modo privado

**Escopo:** produto/fronteira (YBY)

- Status: Aceito
- Data: 2026-12-02

## Contexto

Browser/computer-use amplia injection, egress e captura de dados de páginas não confiáveis. Conflita com modo privado total.

## Decisão

1. **Browser agent / computer-use ficam fora do modo privado** — sempre.
2. Avaliação futura só em **perfil separado**, opt-in, isolado (rede/dados), nunca misturado ao path privado.
3. Agenda e ações externas usam **APIs estruturadas** + HITL — não scraping.
4. Wearable não embute browser agent.
5. Alinha ao yby-core ADR 0008 § decisão 4.

## Alternativas

1. Browser no modo privado com “prompt guard” — rejeitado (insuficiente).
2. Banir browser para sempre — adiado (pode existir perfil isolado futuro).

## Consequências

- Produto documenta dois perfis: privado (default) vs. pesquisa/automação isolada.
- Vane/SearXNG no Core são busca, não computer-use; ainda assim desligados no `--private`.

## Fronteiras

- n8n workflows locais sem browser remoto permanecem válidos sob política HITL.
- Extensões de browser do usuário não são o agente YBY.

## Critérios de aceite

- [x] Decisão em ADR + privacidade/segurança.
- [x] Sem contradição com Core ADR 0005/0008.

## Riscos

- Pressão de features “agent that uses Chrome” — exigir ADR e isolamento.

## Referências

- yby-core ADR 0005, ADR 0008
- [ADR 0007](0007-nod-referencia.md), [ADR 0008](0008-telemetria-default-off.md)
