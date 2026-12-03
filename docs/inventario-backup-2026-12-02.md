# Inventário e backup (cópia)

Cópia do relatório Phase 0 gerado na consolidação.

# YBY Ecosystem — Inventory & Backup Report (Phase 0)

- **Date (UTC):** 2026-12-02
- **Principle:** Function over Form
- **Scope:** Canonical + related/legacy remotes under `FRANK1-AZZA-Tekk`
- **Method:** local `git clone --mirror` / `git bundle --all` + `gh` read-only inventory + ripgrep secret patterns (gitleaks not installed)

## 1. Mirror location

`/opt/cursor/artifacts/yby-ecosystem-mirrors/`

Artifacts per repo:

- `<repo>.bundle` — full `git bundle --all` (primary portable backup)
- `<repo>.git` — bare mirror/shared clone
- `<repo>.bare.tar` — tar of bare repo for hashing/transport
- `hashes-full.sha256` — SHA-256 of bundles and bare tars

## 2. SHA-256 (bundles + bare tars)

See `/opt/cursor/artifacts/yby-ecosystem-mirrors/hashes-full.sha256`.

| Artifact | SHA-256 (prefix) | Size (approx) |
|---|---|---|
| YBY.bundle | 896329a56bcf… | 98K |
| yby-core.bundle | bb583b53ee57… | 103K |
| yby-seed.bundle | 498bd8cc4dfc… | 2.6M |
| yby-watch.bundle | 38da8e32cb69… | 277K |
| yby-seed-local.bundle | b01c35e03bfb… | 19K |
| YBY-brasil.bundle | b737ade8b93a… | 2.0K |
| YBY-YOU-BY-YOURSELF.bundle | 4010a51f1145… | 2.0K |
| FRANK_ZERO.bundle | fbe0751aa45f… | 2.0K |
| FRANK_ZER0.bundle | ea0544486f29… | 341K |
| empathic-voice-interface-starter.bundle | acc4fc50cc6a… | 213K |
| codexskills.bundle | c6b02f144d82… | 116K |

Full digests in `hashes-full.sha256` (authoritative).

## 3. Canonical repos snapshot

| Repo | Role | Default | HEAD (local at inventory) | Open PRs | Notes |
|---|---|---|---|---|---|
| YBY | Product/vision | main | fc0b3e9 | #13, #14 | Has docker-compose.yml (non-canonical; product docs should point to yby-core) |
| yby-core | Orchestrator + canonical Docker | main | on branch ADR-0008 (5b35f05) | #1, #3, #4 | ADRs 0001–0006 (+0008 on PR #4); compose present |
| yby-seed | CLI/safety/vault/skills | main | d1371f0 | many (~52) | Hub operacional; do not archive |
| yby-watch | Firmware | main | 221b7a9 (nearly empty) | #1 | PR branch has full ESP-IDF tree; clone OK; register-cloned-repo blocked (not RequestAccess-granted) |

## 4. Related / legacy snapshot

| Repo | Private | Open PRs | Content signal | Archive candidate |
|---|---|---|---|---|
| yby-seed-local | yes | #1 | benchmarks + open-webui compose | optional private ops |
| YBY-brasil | yes | #1 | stub README | yes |
| YBY-YOU-BY-YOURSELF | yes | #1 | stub README | yes |
| FRANK_ZERO | no | #1 | stub README | yes |
| FRANK_ZER0 | no | #2 | blueprint + esp32 sketches + compose | yes (after extract) |
| empathic-voice-interface-starter | yes | 0 | Next.js EVI starter | yes |
| codexskills | yes | 0 | skills | **never archive** |

## 5. Secret scan

- **Tool:** gitleaks **not available**; used `git grep` with common secret patterns.
- **Tracked `.env`:** only `.env.example` variants (OK).
- **No private key files tracked.**
- **Hits to review (no values printed):**
  - `yby-seed` test fixtures (`tests/test_cloud_sanitizer.py`, `tests/test_evo.py`, etc.) — expected fake/sanitizer samples.
  - `FRANK_ZER0` `docker-compose.yml` / ESPHome YAML / `.ino` — likely compose env refs / placeholders; verify before any copy into canonical repos.
- **Action:** do not commit real `.env`; do not copy FRANK_ZER0 env values into yby-watch/yby-core.

## 6. Notable prior work (do not redo blindly)

- yby-core PR #4 / branch `cursor/adr-0008-nod-privacidade-8e81` — Nod as reference; telemetry default off; browser agent outside private mode.
- yby-watch PR #1 / branch `cursor/yby-watch-core-v01-7a34` — substantial firmware + docs already proposed.
- Several legacy repos already have “point to yby-seed” PRs (`cursor/point-to-yby-seed-fef8`).

## 7. Blockers / notes

1. `ManagePullRequest` tool **not available** in this agent toolset; `gh` documented as read-only for writes. Plan: push branches and document PR bodies / attempt `gh pr create` only if permitted.
2. `cursor-cloud register-cloned-repo` refused for yby-watch (clone succeeded manually; workspace hooks may not load AGENTS from it this turn).
3. Initial `git clone --mirror` hung on empathic; completed via `git bundle` + `git clone --bare --shared`.

## 8. Phase 0 acceptance

| Criterion | Status |
|---|---|
| Local mirrors/bundles created | PASS |
| Inventory branches/tags/issues/PRs/releases | PASS |
| Secret scan report (no secret values) | PASS |
| SHA-256 hashes recorded | PASS |
| Report written to artifacts | PASS |
| No product code changes in Phase 0 | PASS |


## Appendix: hashes-full.sha256
```
c6b02f144d823c09244f2b37b4d9060d10cf150abde715c9a8354165bb662946  codexskills.bundle
acc4fc50cc6ae7ce36d2e56b8019a5ea24c52dd7e9f420f3a206c2c89eac4f42  empathic-voice-interface-starter.bundle
ea0544486f29b2642ef9e0a981d7d1c07a35cdff7a61ca994ccf28661520dae9  FRANK_ZER0.bundle
fbe0751aa45fb81e0e9e4a5271b604a77adc5109805738db7a9759ab206299d3  FRANK_ZERO.bundle
b737ade8b93a6fb1564c54b00338706d73959ec4aad12c986ffda4f0506a4606  YBY-brasil.bundle
896329a56bcf94b18be943c8646da2942ce01b59c1a2d791c24b9961b072c313  YBY.bundle
bb583b53ee5738dcab938d1b38531492cbfdce01a08fc6629333c2df9209046d  yby-core.bundle
498bd8cc4dfc060c08aeb9585abdf2d6c07a8081afa5e68ec268c78febeb06f1  yby-seed.bundle
b01c35e03bfb41ea5a1e7b6a7f91105e0d145e946f9accc8a4bb011c5a8f2fea  yby-seed-local.bundle
38da8e32cb69067e64f7de4a32bf01a94501cb7940ed744c87b98b319ad26cfa  yby-watch.bundle
4010a51f11458d46967bb47ed42b0641fc6f58d4f7971d05805da7f716a43f2d  YBY-YOU-BY-YOURSELF.bundle
a9c6cf4afe51b6dc34dbb6593c96faa2ebfea60bb8fb26f801fffc0ede307a5b  codexskills.bare.tar
661bb698a97b0930d69e86d4d88bec1dfa408046e5e83daa66b6aa7d3c85007c  empathic-voice-interface-starter.bare.tar
67c23468afe8829bb8e5cd1711782f5be3d5b87b60dc1782542758a282488125  FRANK_ZER0.bare.tar
70fdd915576e0e6c1b30cbf055e5daba7b63dcbbbfe345dc71c6d8776f5ce9b6  FRANK_ZERO.bare.tar
359c7d2ca76ddb16982a304c8fd9c2890ad4b77ce70cb4a53c08f2d072ea74f0  YBY.bare.tar
58f24b96d6382123421a8eaaa1ea0ae2430dc0f0b0d0f73d643bdbb55c7a58fc  YBY-brasil.bare.tar
8a6b594f1527118ecbae150eeef87cc15aa16537fe90dc858889497e25508c37  yby-core.bare.tar
a337cd965e5d03d69eb31f2ffd21cf45d602831f17ee960e0a42d44ef54e4989  yby-seed.bare.tar
90478722b0abbbe4a95c8099eede4371f998c58210b004973125ee6371322f59  yby-seed-local.bare.tar
71a89707eb788727cc232ff9a38837b7d80d43a9869a4879c10f59920ab02508  yby-watch.bare.tar
3be48eab41150e940a548062f898e20f19c6436e8789160c2de0331a8772c992  YBY-YOU-BY-YOURSELF.bare.tar
```

## 5b. Secret classification (follow-up)

- yby-seed hits: **fixtures/placeholders** in unit tests (sanitizer/engine/evo) — OK.
- FRANK_ZER0 `docker-compose.yml`: env-style password keys (not copied).
- FRANK_ZER0 `hardware/frank_esp32.ino`: **hardcoded Wi-Fi password string** present in legacy history — do not migrate; rotate if that SSID was real.
