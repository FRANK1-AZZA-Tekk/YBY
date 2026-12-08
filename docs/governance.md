# Governança do ecossistema YBY

## Identidade

O projeto se chama **YBY** (*You By Yourself*).

O objetivo é criar um ecossistema open source, local-first e centrado no ser humano para ampliar autonomia, acessibilidade, educação e bem-estar.

## Princípio

**Function over Form.**

Priorizamos funcionalidade real, simplicidade operacional, privacidade e sustentabilidade antes de aparência ou complexidade desnecessária.

## Papéis dos repositórios

| Repositório | Papel |
|---|---|
| `YBY` | Hub de produto, visão, roadmap, requisitos e ADRs de produto |
| `yby-core` | Orquestrador, API, HITL, integrações e Docker Compose canônico |
| `yby-seed` | Runtime local, CLI, skills, voz, segurança e vault |
| `yby-watch` | Firmware do wearable |
| `yby-seed-local` | Benchmarks, evidências e testes locais |
| `YBY-brasil` | Operação, comunidade e conteúdo no Brasil |
| `YBY-YOU-BY-YOURSELF` | Marca, visão de produto e comunicação |
| `FRANK_ZERO` | Arquivo histórico |
| `FRANK_ZER0` | Arquivo histórico |

## Convenções

| Elemento | Padrão |
|---|---|
| Projeto | `YBY` |
| Pacote Python | `yby` |
| Variáveis de ambiente | `YBY_` |
| Containers Docker | `yby-*` |
| Rede Docker | `yby-net` |
| Branch principal | `main` |
| Adapters LoRA | `yby-*` |
| Configuração de perfil | `yby_profile.json` |

## Fluxo de contribuição

1. Abra uma issue usando o template adequado.
2. Defina o objetivo, problema, solução proposta e critérios de aceite.
3. Crie um branch descritivo, por exemplo `feat/yby-onboarding`.
4. Envie um pull request vinculado à issue.
5. Atualize a documentação relevante.
6. Só faça merge após testes e revisão.

## Versionamento

Use versionamento semântico:

- `MAJOR`: mudança incompatível.
- `MINOR`: funcionalidade compatível.
- `PATCH`: correção compatível.

Exemplo: `v0.1.0`.

## Segurança

- Nunca commite chaves, tokens, senhas ou dados pessoais.
- Use `.env` local a partir de `.env.example`.
- Revise permissões antes de integrar novos serviços.
- Prefira execução local e minimize dependências externas.
