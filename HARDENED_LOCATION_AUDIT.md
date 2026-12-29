# Hardened Location Audit - B09_Embedded_Robotics_Industrial_Safety_Interlock

- Package version: **1.7.0** / release line **`v1.7.0-neural-kits-hardened`** / hardening revision **H6**
- Audit schema: **`neural-kit-audit/v7`**
- Audit result: **PASS**
- Blocking issues: **0**; warnings: **24**
- Files audited: **177** (1,570,982 bytes; 177 file records; **75,953** text lines)
- Manifest file accounting: **177/177** files covered by checksum manifests or declared manifest-root/generated artifacts; unaccounted **0**
- Per-file SHA-256 digests recorded: **177** (hash algorithm: `sha256`)
- Encoding detail: UTF-16 text logs line-audited: 0; binary/other skipped: 0
- Line metrics: trailing-whitespace lines 0, non-ASCII lines 286, zero-width-character lines 0, max line length 674
- Text parse totals: JSON 58, JSONL 2 (51 records), Python 13 (13 byte-compiled), JavaScript 26/26, YAML 1/1 (unique-key loader), Markdown 64, CSV 0, SHA manifests 4
- Security scan (AST Python + comment-aware JS + secrets): **1** finding(s)

## Integrity checks

| Check | Result |
|---|---|
| Vendor manifest (59 files / 12 kits) | PASS |
| Sidecar evidence and manifests | PASS |
| Original build SHA256SUMS.txt | PASS |
| Cross-document version consistency | PASS |
| Full file accounting (all files covered) | PASS |
| File-level/per-line audit + per-file SHA-256 | PASS |

### SHA-256 manifests verified

| Manifest | Entries | Files checked | Ephemeral skipped | Result | Problems |
|---|---:|---:|---:|---|---|
| `SHA256SUMS.txt` | 87 | 87 | 0 | PASS |  |
| `SHA256SUMS_NEURAL_UPGRADE.txt` | 70 | 70 | 0 | PASS |  |
| `SHA256SUMS_REPO_INTEGRATION.txt` | 17 | 17 | 0 | PASS |  |
| `upgrades/neural_research_kits/SHA256SUMS_UPGRADE.txt` | 68 | 68 | 0 | PASS |  |

## Line-by-line totals by kind

| Kind | Files | Bytes | Lines | Trail ws lines | Non-ASCII lines | Zero-width lines | Max line | Files with issues | Files with warnings |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `gitignore` | 1 | 207 | 14 | 0 | 0 | 0 | 63 | 0 | 0 |
| `js` | 26 | 142,605 | 3,223 | 0 | 15 | 0 | 240 | 0 | 0 |
| `json` | 58 | 957,861 | 65,349 | 0 | 74 | 0 | 404 | 0 | 0 |
| `jsonl` | 2 | 18,988 | 51 | 0 | 0 | 0 | 554 | 0 | 0 |
| `log` | 5 | 4,499 | 33 | 0 | 0 | 0 | 310 | 0 | 2 |
| `md` | 64 | 238,938 | 2,940 | 0 | 197 | 0 | 674 | 0 | 0 |
| `py` | 13 | 142,381 | 3,302 | 0 | 0 | 0 | 318 | 0 | 1 |
| `txt` | 7 | 63,081 | 971 | 0 | 0 | 0 | 143 | 0 | 0 |
| `yml` | 1 | 2,422 | 70 | 0 | 0 | 0 | 164 | 0 | 0 |

## Line-by-line file audit

Every file present at audit time is listed with its size, line count, line-ending style, encoding,
line metrics (tabs, trailing whitespace, max line length), per-line NUL/control-character checks,
parser/syntax result, flags, full SHA-256 digest and manifest accounting coverage.

| File | Kind | Bytes | Lines | Endings | Enc | Tabs | Trail ws | Max len | Status | Covered by | SHA-256 | Flags |
|---|---|---:|---:|---|---|---:|---:|---:|---|---|---|---|
| `.github/workflows/ci.yml` | yml | 2,422 | 70 | lf | utf-8 | 0 | 0 | 164 | ok | integration | 0c44057b347abafb623e4492972108cc746a503ef62c4994cd86d0457a38c95c |  |
| `.gitignore` | gitignore | 207 | 14 | lf | utf-8 | 0 | 0 | 63 | ok | integration | 03b4c04ccd4ac1a40a06b1046c677fe391df1b4d2207539d9475b474b9837b0c |  |
| `CHANGELOG.md` | md | 8,883 | 181 | lf | utf-8 | 0 | 0 | 125 | ok | integration | 81ff1d92b5711ef81efa8e0d8a0242e2b7661608e58c751d76021d0685b18cb5 |  |
| `COPYRIGHT` | txt | 1,408 | 29 | lf | utf-8 | 0 | 0 | 74 | ok | integration | e043999d082649c5521d341e32fe3511dbf75f6f5463845eaeaa024e1448e80b |  |
| `LICENSE` | txt | 35,149 | 674 | lf | utf-8 | 0 | 0 | 78 | ok | integration | 3972dc9744f6499f0f9b2dbf76696f2ae7ad8af9b23dde66d6af86c9dfb36986 |  |
| `NEURAL_UPGRADE.md` | md | 3,038 | 44 | lf | utf-8 | 0 | 0 | 128 | ok | sidecar-root | cc516932b28503e93ba438e0b994b389f6e84b712228fa0c1738158f18d51f50 |  |
| `NOTICE` | txt | 1,247 | 26 | lf | utf-8 | 0 | 0 | 84 | ok | integration | 482c5089dc76e7adb23f4653a4ce2762badeeb66b3b0504ce4162f47875badd1 |  |
| `README.md` | md | 3,048 | 40 | lf | utf-8 | 0 | 0 | 361 | ok | original | acc379ab2a240e20693853e37b7afb0b45e373edee925364ed8cc19c46638463 |  |
| `README_RELEASE.md` | md | 3,304 | 43 | lf | utf-8 | 0 | 0 | 336 | ok | integration | ab25cae24f112fe4bb8dab299c86120e428ab615588a8f4bfda4f96ba6114b6c |  |
| `SHA256SUMS.txt` | txt | 7,662 | 87 | lf | utf-8 | 0 | 0 | 102 | ok | manifest-root | 0c2eaf1448a6d69773f55871edd357da012373daca35e2a392f5232e881735dd |  |
| `SHA256SUMS_NEURAL_UPGRADE.txt` | txt | 9,159 | 70 | lf | utf-8 | 0 | 0 | 143 | ok | manifest-root | 3af8ddf18c6ffd1ac2a851b484ff029ec81f1f6c3cb52c5d7bf105b50cbdafbc |  |
| `SHA256SUMS_REPO_INTEGRATION.txt` | txt | 1,540 | 17 | lf | utf-8 | 0 | 0 | 108 | ok | manifest-root | 9ad97b2b1fdec0f0e858c33e90324ba9777fd7f5d4d42887dda38725b5dcb281 |  |
| `artifacts_digest.json` | json | 6,827 | 223 | lf | utf-8 | 0 | 0 | 88 | ok | original | 03c483cdc14f623b73cdd05d7909d911695130d624a780577f6a436cd1e0b166 |  |
| `build-receipt.json` | json | 2,681 | 98 | lf | utf-8 | 0 | 0 | 126 | ok | original | 7516a73e2df2909ad6b958457269f49cb6c23a63e7c4cf228b80d27ed5660bae |  |
| `component-run.json` | json | 1,822 | 68 | lf | utf-8 | 0 | 0 | 110 | ok | original | 206614258e2340faf8b73bba319ef41e2c2e2c3d2035e96b4e89321aa6339384 |  |
| `config.json` | json | 2,360 | 83 | lf | utf-8 | 0 | 0 | 275 | ok | original | 4d01255808fd3bd9137584ff6ac3fa61f3c3651465b913447fd5f80a427428a0 |  |
| `contract/boundary.schema.json` | json | 1,312 | 59 | lf | utf-8 | 0 | 0 | 182 | ok | original | b6c2e000527221e2a6514a2212bc8b4383cb85d8a20c999446f95e598e4d9274 |  |
| `contract/errors.json` | json | 643 | 18 | lf | utf-8 | 0 | 0 | 104 | ok | original | 12af2ea686bc636e2e8392076eae6115fe4c9bee0b0426244691affa5cbf8d38 |  |
| `decisions.md` | md | 1,946 | 12 | lf | utf-8 | 0 | 0 | 261 | ok | original | de48fa9170a08086d892f9b870dc1aa35845f19be14c8fca1efaf0d12740cc6a |  |
| `dossier/README.md` | md | 3,048 | 40 | lf | utf-8 | 0 | 0 | 361 | ok | original | acc379ab2a240e20693853e37b7afb0b45e373edee925364ed8cc19c46638463 |  |
| `dossier/b09_core.json` | json | 560 | 18 | lf | utf-8 | 0 | 0 | 110 | ok | original | e91a096e23dffd7b28385064676852cf04f7940ccb2faabf01f71dc7a09dcee2 |  |
| `dossier/component-run.json` | json | 1,822 | 68 | lf | utf-8 | 0 | 0 | 110 | ok | original | a204627d5abc67ec55f00360d98bcd821508b0e426c8e2669d7426f579a5bf43 |  |
| `dossier/config.json` | json | 2,360 | 83 | lf | utf-8 | 0 | 0 | 275 | ok | original | 4d01255808fd3bd9137584ff6ac3fa61f3c3651465b913447fd5f80a427428a0 |  |
| `dossier/decisions.md` | md | 1,946 | 12 | lf | utf-8 | 0 | 0 | 261 | ok | original | de48fa9170a08086d892f9b870dc1aa35845f19be14c8fca1efaf0d12740cc6a |  |
| `dossier/failure-cards.md` | md | 1,457 | 24 | lf | utf-8 | 0 | 0 | 153 | ok | original | 13b3db72ae7a09c9d03a85de14e1aaf3b9e05b3be4752a261855b539dded5c12 |  |
| `dossier/ff_triage.md` | md | 2,718 | 41 | lf | utf-8 | 0 | 0 | 218 | ok | original | c4fdc8889e87da952bc30eb501811acfa12f603803218be7887f3aed33389dce |  |
| `dossier/handoff.md` | md | 1,353 | 18 | lf | utf-8 | 0 | 0 | 321 | ok | original | 0effa512020deff9682bc52120bd8052fcdb2e2e63f5d403493ef568316276aa |  |
| `dossier/hardening.md` | md | 1,558 | 15 | lf | utf-8 | 0 | 0 | 192 | ok | original | 4fbf5da2740fa3bbd85b1177d981d0a93912202d670be848dd70d2d2f70d7200 |  |
| `dossier/limitations.md` | md | 1,735 | 21 | lf | utf-8 | 0 | 0 | 204 | ok | original | e6333590b705886ab714ce40de32cf45253935b2663c12282f620726d5226a1c |  |
| `dossier/mechanism-design.md` | md | 1,791 | 31 | lf | utf-8 | 0 | 0 | 298 | ok | original | 5264a940c57e75b99d1152a6c2452db8fc66a7c748735a2e24f50bd5ed9e59ac |  |
| `dossier/next-iteration-plan.md` | md | 1,464 | 15 | lf | utf-8 | 0 | 0 | 240 | ok | original | 3c7482fada94846fcebfbfcd417cad2d24c5a464c478a463c84ceb42532d9060 |  |
| `dossier/phase_0.json` | json | 2,576 | 58 | lf | utf-8 | 0 | 0 | 404 | ok | original | d94faf736a0ea9a9f35282835e26d59ed0f5711d294075006892bf04f7630432 |  |
| `dossier/phase_0_report.md` | md | 1,771 | 39 | lf | utf-8 | 0 | 0 | 394 | ok | original | a9a239bd665f5216bea2c05afec5f0755a4bff13b6f2460bb07a363d7d4709b8 |  |
| `dossier/phase_1.json` | json | 2,298 | 52 | lf | utf-8 | 0 | 0 | 295 | ok | original | 073ebcf421567d85f54a319c04e23d2b4d7a0446cd90580a6483ef8520fb644c |  |
| `dossier/phase_1_report.md` | md | 1,655 | 39 | lf | utf-8 | 0 | 0 | 285 | ok | original | 0079989bd7ea051de7ca292eeb6fad304f937875009113a2f84d3b1580cc17ff |  |
| `dossier/phase_2.json` | json | 2,522 | 52 | lf | utf-8 | 0 | 0 | 404 | ok | original | d68f62ef93c11c534523c9ae5f9c856f39dc1b5a66c9b233a513ef81742a2f89 |  |
| `dossier/phase_2_report.md` | md | 1,781 | 39 | lf | utf-8 | 0 | 0 | 394 | ok | original | 2125d1705a27e2dea8ff8323d2d90c5b0e1eee92710563177b1e4f49205f74db |  |
| `dossier/phase_3.json` | json | 2,639 | 52 | lf | utf-8 | 0 | 0 | 404 | ok | original | 7827f6acf0bf99c40e639176af63f2379f95ce7ac0f5e69679eb0c50ff46d54b |  |
| `dossier/phase_3_report.md` | md | 1,819 | 39 | lf | utf-8 | 0 | 0 | 394 | ok | original | a7f86578932efb2ac8093e00a4936d5f1a99b801b235a91c2fa03aea84d0665f |  |
| `dossier/phase_4.json` | json | 2,255 | 52 | lf | utf-8 | 0 | 0 | 290 | ok | original | 049a1fbf7dd1f8ddfa530f0329d66249a314b377800a4e8f0d9d8a76dca52c8e |  |
| `dossier/phase_4_report.md` | md | 1,664 | 39 | lf | utf-8 | 0 | 0 | 280 | ok | original | 675358040233d263622a68f4a333864f32d3e6a7e8dfd8ec538ea1b98a6daaf5 |  |
| `dossier/phase_5.json` | json | 2,039 | 54 | lf | utf-8 | 0 | 0 | 156 | ok | original | 4e1a9619a982e922bf00492d1facbe432f8897c568b4bc326270b3bbbc392076 |  |
| `dossier/phase_5_report.md` | md | 1,502 | 39 | lf | utf-8 | 0 | 0 | 186 | ok | original | 3791662a8a7ece925ac873b689bef6a1436b447d08ab7f970067060c798ff08f |  |
| `dossier/replay.json` | json | 817 | 30 | lf | utf-8 | 0 | 0 | 113 | ok | original | a936b57e936fe14d21f838d929bc8dbf5c3109af7b7449a4bfaf999d2718ad7b |  |
| `dossier/replay_baseline.json` | json | 3,775 | 82 | lf | utf-8 | 0 | 0 | 181 | ok | original | 679ac79bc7e33a9cd8104b89253da08b0ffd79187d1fd24aed2259a399aa82bc |  |
| `dossier/report.json` | json | 5,156 | 188 | lf | utf-8 | 0 | 0 | 318 | ok | original | c58f9a80da839638d1b0971c41ec39f839ea371affa2bfa948655a471d855a19 |  |
| `dossier/results.md` | md | 4,320 | 42 | lf | utf-8 | 0 | 0 | 464 | ok | original | 29271f631e150888a44005293597319721256d88e757e6eae93b6823dff281ef |  |
| `dossier/resume.md` | md | 811 | 17 | lf | utf-8 | 0 | 0 | 196 | ok | original | 2cee8213b16de5ec254bd1348e2f8a9687d8d0c5c754cf4c4e876e63c80c00e7 |  |
| `dossier/rollback-register.md` | md | 848 | 9 | lf | utf-8 | 0 | 0 | 238 | ok | original | a021a83531951f3106e7d3f1393ad0e96ebfd3f72986c750caad0cbc01ee31a2 |  |
| `dossier/spec-scope.md` | md | 3,914 | 43 | lf | utf-8 | 0 | 0 | 305 | ok | original | 2425fbc918e379b23e84f882e5c839f7a834a8cd1c71315d0cf39b4f005f00ba |  |
| `dossier/task-evidence.md` | md | 19,501 | 119 | lf | utf-8 | 0 | 0 | 334 | ok | original | 207860270cf0da952c071842b33f8c570c693ebbb3a8ad9bb31c666dcaac3cf4 |  |
| `dossier/threat-model.md` | md | 1,960 | 14 | lf | utf-8 | 0 | 0 | 264 | ok | original | 319e9a4f05b3fe539ba0622657fffb8edef6f0aaca886f0ebd1aa13a3cc1465d |  |
| `failure-cards.md` | md | 1,457 | 24 | lf | utf-8 | 0 | 0 | 153 | ok | original | 13b3db72ae7a09c9d03a85de14e1aaf3b9e05b3be4752a261855b539dded5c12 |  |
| `ff_triage.md` | md | 2,718 | 41 | lf | utf-8 | 0 | 0 | 218 | ok | original | c4fdc8889e87da952bc30eb501811acfa12f603803218be7887f3aed33389dce |  |
| `fixtures/expected.jsonl` | jsonl | 6,450 | 20 | lf | utf-8 | 0 | 0 | 322 | ok | original | 6301bff5f1072727e5bf5b9aff23c89fe268ccf9ce5ad1748d459b5ae667f1d9 |  |
| `handoff.md` | md | 1,353 | 18 | lf | utf-8 | 0 | 0 | 321 | ok | original | 0effa512020deff9682bc52120bd8052fcdb2e2e63f5d403493ef568316276aa |  |
| `hardening.md` | md | 1,558 | 15 | lf | utf-8 | 0 | 0 | 192 | ok | original | 4fbf5da2740fa3bbd85b1177d981d0a93912202d670be848dd70d2d2f70d7200 |  |
| `limitations.md` | md | 1,735 | 21 | lf | utf-8 | 0 | 0 | 204 | ok | original | e6333590b705886ab714ce40de32cf45253935b2663c12282f620726d5226a1c |  |
| `logs/preflight.log` | log | 1,025 | 8 | crlf | utf-8 | 0 | 0 | 310 | ok | original | 57bd47ca274fec5e055a618dec85d36cd8c5611ec84fea1e2050cca673649dae |  |
| `logs/pytest.log` | log | 302 | 3 | crlf | utf-8 | 0 | 0 | 199 | ok | original | 73046629bf7cb057389b87a68941932b7bf1a95d1d4d1012957de419b063569b |  |
| `logs/replay.log` | log | 1,711 | 10 | mixed | utf-8 | 0 | 0 | 273 | warning | original | 17b5282e56e44f13476e8100fa10a4029482c5e7dcad926e691b43d4c880bcbd | mixed line endings (CRLF/LF/CR) |
| `logs/reports.log` | log | 791 | 7 | mixed | utf-8 | 0 | 0 | 199 | warning | original | 083ddafca448da3c0934397cb0292655a7e72eed4a7add73a7427cfb790eb77d | mixed line endings (CRLF/LF/CR) |
| `logs/run.log` | log | 670 | 5 | crlf | utf-8 | 0 | 0 | 199 | ok | original | 23aac129d748c4ab7d01a0e037566b5b45763c58bbf7d402874a052224325e43 |  |
| `mechanism-design.md` | md | 1,791 | 31 | lf | utf-8 | 0 | 0 | 298 | ok | original | 5264a940c57e75b99d1152a6c2452db8fc66a7c748735a2e24f50bd5ed9e59ac |  |
| `neural_research_kits/INTEGRATION_MATRIX.md` | md | 5,289 | 31 | lf | utf-8 | 0 | 0 | 348 | ok | integration | fad0e5102952be35a8ccd94741fc0488f15243013c3f3e013823c99f3ce94196 |  |
| `neural_research_kits/PROVENANCE.md` | md | 9,744 | 152 | lf | utf-8 | 0 | 0 | 172 | ok | integration | d47ee0faf0303f01d70afb2a39ebfb1c2c9ed08cdff36a49427fe7df311f62a4 |  |
| `neural_research_kits/README.md` | md | 7,101 | 145 | lf | utf-8 | 0 | 0 | 147 | ok | integration | 84b18d3fc147829c0c105e723e625d5190b0cee8753149d4935e37808ac42319 |  |
| `neural_research_kits/__init__.py` | py | 1,782 | 58 | lf | utf-8 | 0 | 0 | 85 | ok | integration | 91963a62ce8448a8cea3cd82cd917161b972d2269d0cfb077c6de056165a7c60 |  |
| `neural_research_kits/__main__.py` | py | 5,657 | 140 | lf | utf-8 | 0 | 0 | 109 | ok | integration | c2b0c64571d1b3ad2929314f69a954de2ba7bdab5ea492f639dbeb9a198329bc |  |
| `neural_research_kits/affine.py` | py | 11,705 | 329 | lf | utf-8 | 0 | 0 | 98 | ok | integration | a9807e06c50434048246d31c24c7ddb417bd8ee22fcc6b994b0bf77a84154f47 |  |
| `neural_research_kits/audit.py` | py | 40,466 | 842 | lf | utf-8 | 0 | 0 | 318 | ok | integration | 99c2bcd4fe772676329e6acb38e2ad028f308176b968cae688c8e78f05285f33 |  |
| `neural_research_kits/bindings.py` | py | 7,527 | 176 | lf | utf-8 | 0 | 0 | 116 | ok | integration | a0e3470a6bc3d067eded62cf0d044416e0bc52518c3058bec598f3a4db4aefd5 |  |
| `neural_research_kits/runner.py` | py | 20,341 | 466 | lf | utf-8 | 0 | 0 | 105 | ok | integration | 5ee8fbfcc56c6d6dd359bebc5de7987b24f03a16560770d0feece4c92aea5d2a |  |
| `next-iteration-plan.md` | md | 1,464 | 15 | lf | utf-8 | 0 | 0 | 240 | ok | original | 3c7482fada94846fcebfbfcd417cad2d24c5a464c478a463c84ceb42532d9060 |  |
| `preflight/report.json` | json | 5,156 | 188 | lf | utf-8 | 0 | 0 | 318 | ok | original | c58f9a80da839638d1b0971c41ec39f839ea371affa2bfa948655a471d855a19 |  |
| `qualification/b09_core.json` | json | 560 | 18 | lf | utf-8 | 0 | 0 | 110 | ok | original | e91a096e23dffd7b28385064676852cf04f7940ccb2faabf01f71dc7a09dcee2 |  |
| `registry/anchors.json` | json | 31,904 | 1064 | lf | utf-8 | 0 | 0 | 139 | ok | original | 163b700b9530b94855c29c5a7876aafe09317a2e6757c36731d60cd16e5a0370 |  |
| `registry/source-register.md` | md | 7,030 | 44 | lf | utf-8 | 0 | 0 | 270 | ok | original | c1f13be467d83a1f388861294dd3a253aa69eca2cb653a5de636ddf07bf49ab9 |  |
| `registry/sources.jsonl` | jsonl | 12,538 | 31 | lf | utf-8 | 0 | 0 | 554 | ok | original | c734b5d0fb3a5dab9e2b5ae0b2d3cf6869c43ded4e85e5085e9f88b61e935471 |  |
| `results.md` | md | 4,320 | 42 | lf | utf-8 | 0 | 0 | 464 | ok | original | 29271f631e150888a44005293597319721256d88e757e6eae93b6823dff281ef |  |
| `resume.md` | md | 811 | 17 | lf | utf-8 | 0 | 0 | 196 | ok | original | 2cee8213b16de5ec254bd1348e2f8a9687d8d0c5c754cf4c4e876e63c80c00e7 |  |
| `rollback-register.md` | md | 848 | 9 | lf | utf-8 | 0 | 0 | 238 | ok | original | a021a83531951f3106e7d3f1393ad0e96ebfd3f72986c750caad0cbc01ee31a2 |  |
| `spec-scope.md` | md | 3,914 | 43 | lf | utf-8 | 0 | 0 | 305 | ok | original | 2425fbc918e379b23e84f882e5c839f7a834a8cd1c71315d0cf39b4f005f00ba |  |
| `src/preflight_b09.py` | py | 385 | 10 | lf | utf-8 | 0 | 0 | 91 | ok | original | 61b397833c7f51130f0b043d4fdf701996e216676047177d588b99d14c563a48 |  |
| `src/replay_b09.py` | py | 557 | 13 | lf | utf-8 | 0 | 0 | 91 | ok | original | 1bf4ab67950c4e1edb5ba621aa2a19adaff93484f8002e6893e3b97177e86570 |  |
| `src/run_b09.py` | py | 399 | 10 | lf | utf-8 | 0 | 0 | 102 | ok | original | 76b856e61c40edcb561bf625e04e1ec777041e254359af915cc0307d01c7a946 |  |
| `src/write_reports_b09.py` | py | 380 | 10 | lf | utf-8 | 0 | 0 | 90 | ok | original | 003186e68044875b3dc32417fb213e38aa8d785f4a28bc649365db49ecb7c2ff |  |
| `task-evidence.md` | md | 19,501 | 119 | lf | utf-8 | 0 | 0 | 334 | ok | original | 207860270cf0da952c071842b33f8c570c693ebbb3a8ad9bb31c666dcaac3cf4 |  |
| `tests/test_b09.py` | py | 5,232 | 130 | lf | utf-8 | 0 | 0 | 149 | ok | original | 6c64971e00f96f3d4a3e1c553e26fa1ec5000034c855d71a112454cce53b9657 |  |
| `tests/test_neural_kits.py` | py | 19,954 | 502 | lf | utf-8 | 0 | 0 | 106 | ok | integration | 2e9f515fa03bfeea07b097cc4f2e7a7965c6b461470bf8884fcf28283a352a05 |  |
| `threat-model.md` | md | 1,960 | 14 | lf | utf-8 | 0 | 0 | 264 | ok | original | 319e9a4f05b3fe539ba0622657fffb8edef6f0aaca886f0ebd1aa13a3cc1465d |  |
| `upgrades/neural_research_kits/ABILITY_REPORT.md` | md | 6,292 | 60 | lf | utf-8 | 0 | 0 | 322 | ok | sidecar-root, sidecar-inner | 421fd6fc78d5537fe44e5a2b55820622350d7818a69fba6a8d74059b6796aa18 |  |
| `upgrades/neural_research_kits/PERFORMANCE_REPORT.md` | md | 1,229 | 21 | lf | utf-8 | 0 | 0 | 97 | ok | sidecar-root, sidecar-inner | 877aa66cdd4e593bffb7d7bba5c1d726edb5ca5a7d000ad732822efec5e6d0ed |  |
| `upgrades/neural_research_kits/README.md` | md | 3,001 | 57 | lf | utf-8 | 0 | 0 | 94 | ok | sidecar-root, sidecar-inner | 83ab55b3ba9d8f6bc7bbd1ec0843fac9b2becde5dffb7a583641b7787ba370c3 |  |
| `upgrades/neural_research_kits/SHA256SUMS_UPGRADE.txt` | txt | 6,916 | 68 | lf | utf-8 | 0 | 0 | 113 | ok | sidecar-root | 42c171ba61d893774a5457f9ed7c02b5afe8fd49f9f9719a29fe28bbd4250556 |  |
| `upgrades/neural_research_kits/apply_kits.js` | js | 22,693 | 605 | lf | utf-8 | 0 | 0 | 114 | ok | sidecar-root, sidecar-inner | ff64da4aaaa4dbb44a6e0ca97c85b63fe70e5759991d39a58069e5ed0afe4817 |  |
| `upgrades/neural_research_kits/apply_kits.py` | py | 27,996 | 616 | lf | utf-8 | 0 | 0 | 198 | warning | sidecar-root, sidecar-inner | 3449fcfa49fda5973d87da2930275852a48cc5be75622eb47ea5dea618a91428 | line 176: use of exec() |
| `upgrades/neural_research_kits/kit_application.json` | json | 12,178 | 527 | lf | utf-8 | 0 | 0 | 100 | ok | sidecar-root, sidecar-inner | a7a09f1aa15e353a2903c81c3c2f2442e7919a5fd6f3ec8993d0ff09685874a5 |  |
| `upgrades/neural_research_kits/performance_report.json` | json | 1,208 | 42 | lf | utf-8 | 0 | 0 | 95 | ok | sidecar-root, sidecar-inner | 4cbb72f2c25e597e6fb1de7560f04c3195764b6d343b4513c39b42bfa02eff26 |  |
| `upgrades/neural_research_kits/upgrade_results.json` | json | 11,868 | 512 | lf | utf-8 | 0 | 0 | 114 | ok | sidecar-root, sidecar-inner | ad701edcc2bcb2a573424cb9e24499fd8ee514abcf80f9200ac0e5d475370729 |  |
| `upgrades/neural_research_kits/vendor/K01_Formula_Neural/README.md` | md | 4,184 | 46 | lf | utf-8 | 0 | 0 | 583 | ok | sidecar-root, sidecar-inner | a2a94305a87620d59bf2671728af88b08c31fd07b818100f896d54c691d361eb |  |
| `upgrades/neural_research_kits/vendor/K01_Formula_Neural/network.js` | js | 12,495 | 279 | crlf | utf-8 | 0 | 0 | 197 | ok | sidecar-root, sidecar-inner | 7ba5d9120d5df516d82913daaef0bc467e89160d2f8a58c8252526331b033b97 |  |
| `upgrades/neural_research_kits/vendor/K02_Sentence_Network/README.md` | md | 3,878 | 45 | lf | utf-8 | 0 | 0 | 435 | ok | sidecar-root, sidecar-inner | 9893dad4b80a8752efd581a04ac7a1b3903d639fc76169821680183babc80395 |  |
| `upgrades/neural_research_kits/vendor/K02_Sentence_Network/fabric.js` | js | 10,672 | 207 | crlf | utf-8 | 0 | 0 | 240 | ok | sidecar-root, sidecar-inner | f4571ddc79fa6507a6ab65946872573568583b0dce2a0e35e87d1ebad97fbd10 |  |
| `upgrades/neural_research_kits/vendor/K03_Event_Memory/README.md` | md | 6,604 | 74 | lf | utf-8 | 0 | 0 | 584 | ok | sidecar-root, sidecar-inner | 1df988af1ea0d3d772d631ceef511588a539fe506d731a0f89988afd6e60941e |  |
| `upgrades/neural_research_kits/vendor/K03_Event_Memory/circuits.json` | json | 27,051 | 1976 | lf | utf-8 | 0 | 0 | 25 | ok | sidecar-root, sidecar-inner | d32fd7ecb505295ca83e92e321f95325daa1c27aa81dd5b7b2ba0344b5fc50d8 |  |
| `upgrades/neural_research_kits/vendor/K03_Event_Memory/events.js` | js | 7,174 | 150 | lf | utf-8 | 0 | 0 | 136 | ok | sidecar-root, sidecar-inner | 878cc77e429cf37d877c465f3f468612e1ca410870a0a18fe6174117d14b7b22 |  |
| `upgrades/neural_research_kits/vendor/K03_Event_Memory/world.js` | js | 2,324 | 47 | lf | utf-8 | 0 | 0 | 140 | ok | sidecar-root, sidecar-inner | fb60f99ef3f37f77e8550629b1486544573bf3bacfba94fef753533b0b555646 |  |
| `upgrades/neural_research_kits/vendor/K04_Neural_Memory_Discovery/README.md` | md | 5,039 | 53 | lf | utf-8 | 0 | 0 | 515 | ok | sidecar-root, sidecar-inner | fdfb1eab305130a5b402c2534e1d7dd72d939400e15e311138e19a793b60f995 |  |
| `upgrades/neural_research_kits/vendor/K04_Neural_Memory_Discovery/answers.js` | js | 915 | 24 | lf | utf-8 | 0 | 0 | 102 | ok | sidecar-root, sidecar-inner | 879b51eacc3883042b38c29120125de781a1444e32019efd952231e792b1b093 |  |
| `upgrades/neural_research_kits/vendor/K04_Neural_Memory_Discovery/compile.js` | js | 5,426 | 130 | lf | utf-8 | 0 | 0 | 109 | ok | sidecar-root, sidecar-inner | c409bae5fd934373a7ec5ff6d6ed00fe401f2747d86af3c22cd87dae19f0a189 |  |
| `upgrades/neural_research_kits/vendor/K04_Neural_Memory_Discovery/graphs.json` | json | 231,392 | 16838 | lf | utf-8 | 0 | 0 | 25 | ok | sidecar-root, sidecar-inner | 32f295aab0e8998ecf419eae37ff0cf214b31259fc6d67ea8355fc2801b778ab |  |
| `upgrades/neural_research_kits/vendor/K04_Neural_Memory_Discovery/learn.js` | js | 3,425 | 89 | lf | utf-8 | 0 | 0 | 91 | ok | sidecar-root, sidecar-inner | c1b27991060746780bde7b081462a422f2a5303ef3965ad64990a866817c3b4c |  |
| `upgrades/neural_research_kits/vendor/K05_Neural_Memory/README.md` | md | 5,889 | 56 | lf | utf-8 | 0 | 0 | 674 | ok | sidecar-root, sidecar-inner | 417d9f958016568641adf6c0312ec2ec2357063def3808b660e66b2410feb1ff |  |
| `upgrades/neural_research_kits/vendor/K05_Neural_Memory/network.js` | js | 11,873 | 271 | crlf | utf-8 | 0 | 0 | 169 | ok | sidecar-root, sidecar-inner | 4cd3b92b2ccb2978c38d6043a3625d6c727aa6ced712820f1a4153dac672a2a5 |  |
| `upgrades/neural_research_kits/vendor/K05_Neural_Memory/results.json` | json | 5,717 | 334 | lf | utf-8 | 0 | 0 | 37 | ok | sidecar-root, sidecar-inner | ce87fb5cd17a0b6fe389cf336b4e14ad639784019c953e9f1086888827131261 |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/README.md` | md | 5,918 | 58 | lf | utf-8 | 0 | 0 | 464 | ok | sidecar-root, sidecar-inner | 659a76cba5dd66eea9cf9cc9e1f1d7fba3e5665f641dd499d57c8d1bea27ba1e |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/compile.js` | js | 5,426 | 130 | lf | utf-8 | 0 | 0 | 109 | ok | sidecar-root, sidecar-inner | c409bae5fd934373a7ec5ff6d6ed00fe401f2747d86af3c22cd87dae19f0a189 |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/model.json` | json | 83,782 | 6734 | lf | utf-8 | 0 | 0 | 25 | ok | sidecar-root, sidecar-inner | 4c9f33c83bd7dcad097bfe9f8119bef100781fd7022626b07c30bbcd375eeed6 |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/network.js` | js | 2,371 | 45 | lf | utf-8 | 0 | 0 | 101 | ok | sidecar-root, sidecar-inner | 66291c060eaaf3328e2ad5ee77f9b5f4f635122cf2a283881afe38b3bdbe32fc |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/reader.js` | js | 5,015 | 104 | lf | utf-8 | 0 | 0 | 191 | ok | sidecar-root, sidecar-inner | 10189c621f6952544e0ca4214c60dba4deae80102c53ac9635c32cff5734c6b0 |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/scenes.json` | json | 1,411 | 114 | lf | utf-8 | 0 | 0 | 13 | ok | sidecar-root, sidecar-inner | 0298e454494e6fc7ffa460fddb663d92dd2b8b9cd761763636f2145b6f235424 |  |
| `upgrades/neural_research_kits/vendor/K06_Question_Circuit/test-questions.json` | json | 40,889 | 2972 | lf | utf-8 | 0 | 0 | 73 | ok | sidecar-root, sidecar-inner | 8bd8f9ee3aba84f928ce0d09034a6df4797470b074a954f15a824662505b0111 |  |
| `upgrades/neural_research_kits/vendor/K07_Neural_Action/README.md` | md | 5,687 | 50 | lf | utf-8 | 0 | 0 | 431 | ok | sidecar-root, sidecar-inner | 7836fb9b3c5cfb1fc2fc851c1b93f976fcee08286d42518071b2dd0e030281a1 |  |
| `upgrades/neural_research_kits/vendor/K07_Neural_Action/action-model.json` | json | 8,095 | 857 | lf | utf-8 | 0 | 0 | 25 | ok | sidecar-root, sidecar-inner | e9812082ac21faa26a75137934154e9477e70750dfb3a13452689bc234d6a849 |  |
| `upgrades/neural_research_kits/vendor/K07_Neural_Action/actions.js` | js | 5,913 | 124 | lf | utf-8 | 0 | 0 | 185 | ok | sidecar-root, sidecar-inner | d11696688e09c76976ca0816e68bf3db0df63f9da7b6558b5f6e4aec700d8fab |  |
| `upgrades/neural_research_kits/vendor/K07_Neural_Action/examples.json` | json | 3,908 | 326 | lf | utf-8 | 0 | 0 | 44 | ok | sidecar-root, sidecar-inner | 50179dbd8f2c3ea8fee11fe8266aca25f588005aeff5434aab3ee19e794424f9 |  |
| `upgrades/neural_research_kits/vendor/K07_Neural_Action/teacher.js` | js | 2,388 | 54 | crlf | utf-8 | 0 | 0 | 127 | ok | sidecar-root, sidecar-inner | 62ab7293901db710b782793bd4f98aa22d1f496d92bb12bf4943c895951f684f |  |
| `upgrades/neural_research_kits/vendor/K08_Neural_Connection/README.md` | md | 6,173 | 49 | lf | utf-8 | 0 | 0 | 465 | ok | sidecar-root, sidecar-inner | 6d3d95a6844293fb6ee1d5e0833e47d6e313553ed5b19a3e43e08c786cca8d81 |  |
| `upgrades/neural_research_kits/vendor/K08_Neural_Connection/discover.js` | js | 5,043 | 116 | crlf | utf-8 | 0 | 0 | 115 | ok | sidecar-root, sidecar-inner | 31706d5747c827ac593ac9b4f5f7a2213a09b39b6f6c934c0402d505cfe585b3 |  |
| `upgrades/neural_research_kits/vendor/K08_Neural_Connection/graph.js` | js | 2,922 | 63 | lf | utf-8 | 0 | 0 | 165 | ok | sidecar-root, sidecar-inner | 2ce5525cdfa47775e2f20d1cc95babea6cf04cdf96e56246b5d5f79fed90ba7a |  |
| `upgrades/neural_research_kits/vendor/K08_Neural_Connection/model.json` | json | 5,352 | 463 | lf | utf-8 | 0 | 0 | 30 | ok | sidecar-root, sidecar-inner | 524ca681b1db3943a0374d75aa698063d2a504ea4d556ce7da9788d7e57e0891 |  |
| `upgrades/neural_research_kits/vendor/K08_Neural_Connection/scenes.js` | js | 1,476 | 26 | crlf | utf-8 | 0 | 0 | 128 | ok | sidecar-root, sidecar-inner | 613d8bd7063c50f12ab4d5af51143a1dc0dbbcceeee74fe54365dc82ebc8eb40 |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/README.md` | md | 5,369 | 92 | lf | utf-8 | 0 | 0 | 408 | ok | sidecar-root, sidecar-inner | 9c2188a0a505f7f4532407e06a646b8f7346c88816a4fe80d98fd2cc83d5afe0 |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/discover.js` | js | 5,043 | 116 | crlf | utf-8 | 0 | 0 | 115 | ok | sidecar-root, sidecar-inner | 31706d5747c827ac593ac9b4f5f7a2213a09b39b6f6c934c0402d505cfe585b3 |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/graph.js` | js | 2,922 | 63 | lf | utf-8 | 0 | 0 | 165 | ok | sidecar-root, sidecar-inner | 2ce5525cdfa47775e2f20d1cc95babea6cf04cdf96e56246b5d5f79fed90ba7a |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/model.json` | json | 9,490 | 815 | lf | utf-8 | 0 | 0 | 52 | ok | sidecar-root, sidecar-inner | cdbdb8d888011fd6ee306da8be9ffc197994ce1c3ade7bbaeae6ed17de146ef1 |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/recurrent.js` | js | 5,040 | 104 | crlf | utf-8 | 0 | 0 | 124 | ok | sidecar-root, sidecar-inner | a1a24a1f297e78eb85ce99d87a7ee01cef20e75f7e226bd3f6f72e029488929c |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/share.js` | js | 2,397 | 60 | lf | utf-8 | 0 | 0 | 112 | ok | sidecar-root, sidecar-inner | 002557e782912e9e844a7c32765c1e20f1345dedc2ef1f82e53d2521bcbda657 |  |
| `upgrades/neural_research_kits/vendor/K09_Memory_Growth/shared.json` | json | 5,889 | 590 | lf | utf-8 | 0 | 0 | 23 | ok | sidecar-root, sidecar-inner | 17d202a658d482422b0c5ea93941f3bf5548bbed527ac3c09ce9cadcf50db680 |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/README.md` | md | 6,162 | 92 | lf | utf-8 | 0 | 0 | 586 | ok | sidecar-root, sidecar-inner | b2854d02204a27444f22944f146f3fc942bed20b947a6981a52f9dc9802bfadf |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/clear.json` | json | 11,214 | 1136 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 33b337fce57d146f2d1dbe7aae0502c2ee995cf50a2ded773bca7b3247932331 |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/moved.json` | json | 8,999 | 911 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 4eac70e0efb33e0e9e31a0cad37df6133fc3bf86acb75e7e29646aa9bb0c6f26 |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/original.json` | json | 8,847 | 895 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 63f7f5359f36ebbaba01e1c683abae0ae5b205796aa0bfd2d02952cad857fd6d |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/pair.json` | json | 10,302 | 1043 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 09b271c4eb51f497afdd4cb0f5e9e19bf070da3565cda01104c538eb8992ba2d |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/rare.json` | json | 23,497 | 2388 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 2dd7b7a490d52ab8c923fc83c8f89266d8103bca9f5f0f425050bb5b4cd40c5a |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/runtime.js` | js | 1,626 | 33 | crlf | utf-8 | 0 | 0 | 131 | ok | sidecar-root, sidecar-inner | 4b738918fb87424b043a410f08cc6b16f6ffd77a5c4e75e6dd9f96e57f2a58e3 |  |
| `upgrades/neural_research_kits/vendor/K10_Neural_Variable/xor.json` | json | 11,432 | 1159 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 17024f7d4e0d5fa28427edb18e3e5c8a066043734d1eb0b41107c1f96341c4be |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/README.md` | md | 5,683 | 80 | lf | utf-8 | 0 | 0 | 500 | ok | sidecar-root, sidecar-inner | c809a11bb2885aab4da1f94889afb26045af47c1427963791b5e8c8bed3ae034 |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/base-model.json` | json | 5,352 | 463 | lf | utf-8 | 0 | 0 | 30 | ok | sidecar-root, sidecar-inner | 524ca681b1db3943a0374d75aa698063d2a504ea4d556ce7da9788d7e57e0891 |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/expand.js` | js | 3,255 | 73 | crlf | utf-8 | 0 | 0 | 92 | ok | sidecar-root, sidecar-inner | a196cbee74349e83c65e117a68f1a9c291c83fd759a5552c276aae053129d18c |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/learner.js` | js | 4,934 | 109 | crlf | utf-8 | 0 | 0 | 137 | ok | sidecar-root, sidecar-inner | 42f878abb3945b4df7bf158e5b06778dbe53a1d8b2e85a41ef10be63056c3a68 |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/network.js` | js | 4,978 | 103 | lf | utf-8 | 0 | 0 | 132 | ok | sidecar-root, sidecar-inner | c39620de03f992c0b0d31edcfbe7ba61c98e53699d07534448fe8e25656bc9d1 |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/thrice.json` | json | 6,659 | 669 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | b409e0cdfeccf94070671fb4cad15d5e0d3b08228972ed09b1a53ee66e1f3abb |  |
| `upgrades/neural_research_kits/vendor/K11_Active_Neural/twice.json` | json | 5,961 | 597 | lf | utf-8 | 0 | 0 | 32 | ok | sidecar-root, sidecar-inner | 598866f1aab0ebf8b9868965e8908036a2c8e40039ad9a571930a6ebf78661c7 |  |
| `upgrades/neural_research_kits/vendor/K12_Ownership_Neural/README.md` | md | 6,209 | 77 | lf | utf-8 | 0 | 0 | 567 | ok | sidecar-root, sidecar-inner | 8ea4e201a82baf93ab974e1b78136808c6c77ad584764a82f9da1174b89f539c |  |
| `upgrades/neural_research_kits/vendor/K12_Ownership_Neural/claim.json` | json | 149,231 | 9798 | lf | utf-8 | 0 | 0 | 27 | ok | sidecar-root, sidecar-inner | 370d11c1951ad9397dad86f83e6b35930eddc07222b9c4b67b99f9494c6e642a |  |
| `upgrades/neural_research_kits/vendor/K12_Ownership_Neural/model.json` | json | 146,875 | 9641 | lf | utf-8 | 0 | 0 | 27 | ok | sidecar-root, sidecar-inner | 445bb2080f249803fc73d0bdb99ebc531e40e7d69c9f0714788038712e147eb6 |  |
| `upgrades/neural_research_kits/vendor/K12_Ownership_Neural/runtime.js` | js | 4,859 | 98 | crlf | utf-8 | 0 | 0 | 144 | ok | sidecar-root, sidecar-inner | 2017d66ae3a56eed0e1e5e279aad6607550a9785ab7422953f9b8af1719259a3 |  |
| `upgrades/neural_research_kits/vendor/vendor_manifest.json` | json | 19,435 | 482 | lf | utf-8 | 0 | 0 | 115 | ok | sidecar-root, sidecar-inner | 031c4067075ec7464202c1eb6b6bb892cb20ad9fb7b3abd71b55bb01305d3ad9 |  |
| `validation/phase_0.json` | json | 2,576 | 58 | lf | utf-8 | 0 | 0 | 404 | ok | original | d94faf736a0ea9a9f35282835e26d59ed0f5711d294075006892bf04f7630432 |  |
| `validation/phase_0_report.md` | md | 1,771 | 39 | lf | utf-8 | 0 | 0 | 394 | ok | original | a9a239bd665f5216bea2c05afec5f0755a4bff13b6f2460bb07a363d7d4709b8 |  |
| `validation/phase_1.json` | json | 2,298 | 52 | lf | utf-8 | 0 | 0 | 295 | ok | original | 073ebcf421567d85f54a319c04e23d2b4d7a0446cd90580a6483ef8520fb644c |  |
| `validation/phase_1_report.md` | md | 1,655 | 39 | lf | utf-8 | 0 | 0 | 285 | ok | original | 0079989bd7ea051de7ca292eeb6fad304f937875009113a2f84d3b1580cc17ff |  |
| `validation/phase_2.json` | json | 2,522 | 52 | lf | utf-8 | 0 | 0 | 404 | ok | original | d68f62ef93c11c534523c9ae5f9c856f39dc1b5a66c9b233a513ef81742a2f89 |  |
| `validation/phase_2_report.md` | md | 1,781 | 39 | lf | utf-8 | 0 | 0 | 394 | ok | original | 2125d1705a27e2dea8ff8323d2d90c5b0e1eee92710563177b1e4f49205f74db |  |
| `validation/phase_3.json` | json | 2,639 | 52 | lf | utf-8 | 0 | 0 | 404 | ok | original | 7827f6acf0bf99c40e639176af63f2379f95ce7ac0f5e69679eb0c50ff46d54b |  |
| `validation/phase_3_report.md` | md | 1,819 | 39 | lf | utf-8 | 0 | 0 | 394 | ok | original | a7f86578932efb2ac8093e00a4936d5f1a99b801b235a91c2fa03aea84d0665f |  |
| `validation/phase_4.json` | json | 2,255 | 52 | lf | utf-8 | 0 | 0 | 290 | ok | original | 049a1fbf7dd1f8ddfa530f0329d66249a314b377800a4e8f0d9d8a76dca52c8e |  |
| `validation/phase_4_report.md` | md | 1,664 | 39 | lf | utf-8 | 0 | 0 | 280 | ok | original | 675358040233d263622a68f4a333864f32d3e6a7e8dfd8ec538ea1b98a6daaf5 |  |
| `validation/phase_5.json` | json | 2,039 | 54 | lf | utf-8 | 0 | 0 | 156 | ok | original | 4e1a9619a982e922bf00492d1facbe432f8897c568b4bc326270b3bbbc392076 |  |
| `validation/phase_5_report.md` | md | 1,502 | 39 | lf | utf-8 | 0 | 0 | 186 | ok | original | 3791662a8a7ece925ac873b689bef6a1436b447d08ab7f970067060c798ff08f |  |
| `validation/replay.json` | json | 817 | 30 | lf | utf-8 | 0 | 0 | 113 | ok | original | a936b57e936fe14d21f838d929bc8dbf5c3109af7b7449a4bfaf999d2718ad7b |  |
| `validation/replay_baseline.json` | json | 3,775 | 82 | lf | utf-8 | 0 | 0 | 181 | ok | original | 679ac79bc7e33a9cd8104b89253da08b0ffd79187d1fd24aed2259a399aa82bc |  |
| `verification/replay/run1/digest.json` | json | 274 | 9 | lf | utf-8 | 0 | 0 | 88 | ok | original | cdace93dd77c04e6ef63f3046b94a0e1d6e71a3c86aed528aae13ea2af71d4b2 |  |
| `verification/replay/run2/digest.json` | json | 274 | 9 | lf | utf-8 | 0 | 0 | 88 | ok | original | eda291f453274e3f3561e2a4a163ab78ad4269872e12f1ffea4bdc56c7f8b1b4 |  |
| `verification/replay/run3/digest.json` | json | 274 | 9 | lf | utf-8 | 0 | 0 | 88 | ok | original | 2ec74f23553187cd1b496b9182797c5590fe258126378f05556bff25c2b4bfa2 |  |
