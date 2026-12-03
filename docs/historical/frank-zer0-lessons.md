# Lições históricas — FRANK_ZER0 → yby-watch

> Espelho no hub YBY. **Fonte canônica:** [yby-watch/docs/historical/frank-zer0-lessons.md](https://github.com/FRANK1-AZZA-Tekk/yby-watch/blob/main/docs/historical/frank-zer0-lessons.md) (após merge do PR docs).

O firmware canônico do T-Watch S3 Plus vive em **yby-watch**, não em FRANK_ZER0.

## Referência de linhagem (somente leitura)

- Repo legado: https://github.com/FRANK1-AZZA-Tekk/FRANK_ZER0
- Tip SHA de código (`esp32/`): `adac4a400c4a3b4794fe2f5b56f576665bf68036`
- **Não** copiar sketches como SoT.

## O que aproveitar como lição (docs)

- Energia / sleep / BLE-first
- Wearable = cliente fino (yby-core ADR 0006)
- UI/HUD minimalista; HITL no dispositivo

## O que NÃO migrar

- Compose / backend TS / Railway
- Senhas Wi-Fi em sketches
- Voz cloud (Groq/Gemini) como padrão privado
