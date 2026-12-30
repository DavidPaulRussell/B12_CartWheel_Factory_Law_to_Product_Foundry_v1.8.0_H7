# Hardened Location Audit - B12_CartWheel_Factory_Law_to_Product_Foundry

- Package version: **1.8.0** / release line **`v1.8.0-neural-kits-hardened`** / hardening revision **H7**
- Audit schema: **`neural-kit-audit/v8`**
- Audit result: **PASS**
- Blocking issues: **0**; warnings: **23**
- Files audited: **178** (1,603,327 bytes; 178 file records; **76,726** text lines)
- Generated audit artifacts excluded from self-scan: HARDENED_LOCATION_AUDIT.md, hardened_location_audit.json
- Manifest file accounting: **178/178** files covered by checksum manifests or declared manifest roots; unaccounted **0**
- Per-file SHA-256 digests recorded: **178** (hash algorithm: `sha256`)
- Encoding detail: UTF-16 text logs line-audited: 0; binary/other skipped: 0
- Line metrics: trailing-whitespace lines 0, non-ASCII lines 294, zero-width-character lines 0, max line length 674
- Text parse totals: JSON 58, JSONL 2 (51 records), Python 13 (13 byte-compiled), JavaScript 26/26, YAML 1/1 (unique-key loader), Markdown 64, CSV 0, SHA manifests 4
- Security scan (AST Python + comment-aware JS + secrets): **0** finding(s)

## Integrity checks

| Check | Result |
|---|---|
| Vendor manifest (59 files / 12 kits) | PASS |
| Sidecar evidence and manifests | PASS |
| Original build SHA256SUMS.txt | PASS |
| Repository integration SHA256SUMS_REPO_INTEGRATION.txt | PASS |
| Cross-document version consistency | PASS |
| Stored audit artifacts (schema/freshness) | PASS |
| Full file accounting (all files covered) | PASS |
| File-level/per-line audit + per-file SHA-256 | PASS |

### SHA-256 manifests verified

| Manifest | Entries | Files checked | Ephemeral skipped | Result | Problems |
|---|---:|---:|---:|---|---|
| `SHA256SUMS.txt` | 87 | 87 | 0 | PASS |  |
| `SHA256SUMS_NEURAL_UPGRADE.txt` | 70 | 70 | 0 | PASS |  |
| `SHA256SUMS_REPO_INTEGRATION.txt` | 18 | 18 | 0 | PASS |  |
| `upgrades/neural_research_kits/SHA256SUMS_UPGRADE.txt` | 68 | 68 | 0 | PASS |  |

## Line-by-line totals by kind

| Kind | Files | Bytes | Lines | Trail ws lines | Non-ASCII lines | Zero-width lines | Max line | Files with issues | Files with warnings |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `gitattributes` | 1 | 102 | 2 | 0 | 0 | 0 | 93 | 0 | 0 |
| `gitignore` | 1 | 207 | 14 | 0 | 0 | 0 | 63 | 0 | 0 |
| `js` | 26 | 142,779 | 3,225 | 0 | 15 | 0 | 240 | 0 | 0 |
| `json` | 58 | 959,570 | 65,418 | 0 | 80 | 0 | 404 | 0 | 0 |
| `jsonl` | 2 | 18,982 | 51 | 0 | 0 | 0 | 548 | 0 | 0 |
| `log` | 5 | 4,611 | 33 | 0 | 0 | 0 | 310 | 0 | 2 |
| `md` | 64 | 243,945 | 3,054 | 0 | 199 | 0 | 674 | 0 | 0 |
| `py` | 13 | 167,235 | 3,882 | 0 | 0 | 0 | 318 | 0 | 0 |
| `txt` | 7 | 63,155 | 972 | 0 | 0 | 0 | 143 | 0 | 0 |
| `yml` | 1 | 2,741 | 75 | 0 | 0 | 0 | 164 | 0 | 0 |

## Line-by-line file audit

Every non-generated file present at audit time is listed with its size, line count, line-ending style, encoding,
line metrics (tabs, trailing whitespace, max line length), per-line NUL/control-character checks,
parser/syntax result, flags, full SHA-256 digest and manifest accounting coverage. The generated audit
artifacts themselves are excluded to avoid self-referential digests.

| File | Kind | Bytes | Lines | Endings | Enc | Tabs | Trail ws | Max len | Status | Covered by | SHA-256 | Flags |
|---|---|---:|---:|---|---|---:|---:|---:|---|---|---|---|
| `.gitattributes` | gitattributes | 102 | 2 | lf | utf-8 | 0 | 0 | 93 | ok | integration | ed372ba07377972c6f83f2a3d8ac0efe17a468da2eff2b6392dbb72f113b8b12 |  |
| `.github/workflows/ci.yml` | yml | 2,741 | 75 | lf | utf-8 | 0 | 0 | 164 | ok | integration | 8c8c5599ff1dc34416072c32425af24486afa565266ebdb2d59791720cdfbb47 |  |
| `.gitignore` | gitignore | 207 | 14 | lf | utf-8 | 0 | 0 | 63 | ok | integration | 03b4c04ccd4ac1a40a06b1046c677fe391df1b4d2207539d9475b474b9837b0c |  |
| `CHANGELOG.md` | md | 11,622 | 231 | lf | utf-8 | 0 | 0 | 125 | ok | integration | caf9aa0f50122a3906c92adea0b771105d4d94e775d9aa98c1c6e97c6426945d |  |
| `COPYRIGHT` | txt | 1,406 | 29 | lf | utf-8 | 0 | 0 | 74 | ok | integration | 714a41216da4e78bcc74212799a7e617c3afdfbee571e11a13209ae0567d665e |  |
| `LICENSE` | txt | 35,149 | 674 | lf | utf-8 | 0 | 0 | 78 | ok | integration | 3972dc9744f6499f0f9b2dbf76696f2ae7ad8af9b23dde66d6af86c9dfb36986 |  |
| `NEURAL_UPGRADE.md` | md | 3,033 | 44 | lf | utf-8 | 0 | 0 | 128 | ok | sidecar-root | e5daa628b3bf8a95cf3a3f90951abcafa2b08bba717de2e2bbf068f84c7ef80f |  |
| `NOTICE` | txt | 1,242 | 26 | lf | utf-8 | 0 | 0 | 84 | ok | integration | f430b09c1b12f987adfc078be2a6ec7f890b7206f0753ba7013a2ab6cb56cc57 |  |
| `README.md` | md | 3,062 | 40 | lf | utf-8 | 0 | 0 | 361 | ok | original | a48626ff65aaedb35ebf2e6793f16e1d53b1d41644bcd36157702829daf847e1 |  |
| `README_RELEASE.md` | md | 4,364 | 49 | lf | utf-8 | 0 | 0 | 428 | ok | integration | bb02b7020ca7e1025432520bdaf513d21b9fda138997845801693c6555721f1e |  |
| `SHA256SUMS.txt` | txt | 7,662 | 87 | lf | utf-8 | 0 | 0 | 102 | ok | manifest-root | a1753a692598a6e359929a64af0c45812209fe2373e116c08ed2261dc444ae17 |  |
| `SHA256SUMS_NEURAL_UPGRADE.txt` | txt | 9,159 | 70 | lf | utf-8 | 0 | 0 | 143 | ok | manifest-root | bd5fab89d1fd6ce0cdd66d475c52fafb8b2b9a3d373a781461db02d251bbb75d |  |
| `SHA256SUMS_REPO_INTEGRATION.txt` | txt | 1,621 | 18 | lf | utf-8 | 0 | 0 | 108 | ok | manifest-root | 8e5f21ea652ffa9181532ea8d1fe694b1881f60118c339c7f173078855d9d8fc |  |
| `artifacts_digest.json` | json | 6,827 | 223 | lf | utf-8 | 0 | 0 | 88 | ok | original | 412123cfe2b677dea4bbe3f0ede0c57dc4d37a4b66e7f794af03d7c36f319e9a |  |
| `build-receipt.json` | json | 2,667 | 98 | lf | utf-8 | 0 | 0 | 122 | ok | original | 67037c001e90587224e923e4f8b2ecdeb121e332026cff258c3a80072f696e27 |  |
| `component-run.json` | json | 1,959 | 71 | lf | utf-8 | 0 | 0 | 133 | ok | original | 40d529fc118c81120a3d60bf6496633e3b7f29fa33d7dc9df93c3f3d97cc3c98 |  |
| `config.json` | json | 2,335 | 83 | lf | utf-8 | 0 | 0 | 275 | ok | original | 34df6c8b423184b48b0e41d6ef3d793466129bfd3ef34a6080c904f049bd70f8 |  |
| `contract/boundary.schema.json` | json | 1,307 | 59 | lf | utf-8 | 0 | 0 | 182 | ok | original | eedca443d2c67eb33dfa06b7af32d8fd4c57d66a3f112600fc3f5167968e24bb |  |
| `contract/errors.json` | json | 643 | 18 | lf | utf-8 | 0 | 0 | 104 | ok | original | f42c04b1687b66883f3e8c642e80aeb19eef89bc239d921651ce01dd21dafb55 |  |
| `decisions.md` | md | 1,963 | 12 | lf | utf-8 | 0 | 0 | 261 | ok | original | e60180b4e1db0e2d2bfad6494ee61b3b44ac392f61259ea0acfbeb2990a3bfaa |  |
| `dossier/README.md` | md | 3,062 | 40 | lf | utf-8 | 0 | 0 | 361 | ok | original | a48626ff65aaedb35ebf2e6793f16e1d53b1d41644bcd36157702829daf847e1 |  |
| `dossier/b12_core.json` | json | 717 | 21 | lf | utf-8 | 0 | 0 | 133 | ok | original | 9b17d047c4f7444b7e7614ce0d17474d34a0c81bafda03d4d88d8c85b6a07068 |  |
| `dossier/component-run.json` | json | 1,959 | 71 | lf | utf-8 | 0 | 0 | 133 | ok | original | 3eeca0a19b65eadad177f77dac6cc3a7244c2693d3c7ad12339f50ce5dfe0fc2 |  |
| `dossier/config.json` | json | 2,335 | 83 | lf | utf-8 | 0 | 0 | 275 | ok | original | 34df6c8b423184b48b0e41d6ef3d793466129bfd3ef34a6080c904f049bd70f8 |  |
| `dossier/decisions.md` | md | 1,963 | 12 | lf | utf-8 | 0 | 0 | 261 | ok | original | e60180b4e1db0e2d2bfad6494ee61b3b44ac392f61259ea0acfbeb2990a3bfaa |  |
| `dossier/failure-cards.md` | md | 1,457 | 24 | lf | utf-8 | 0 | 0 | 153 | ok | original | f24a38eb8706036720de9fa3c79fe754d2e382d76896b4eb5567b2a0c629e8fa |  |
| `dossier/ff_triage.md` | md | 2,719 | 41 | lf | utf-8 | 0 | 0 | 218 | ok | original | ff52de65e3f3d68949fe44ba9a55cc57a0a359d97776a251da0d03c007a1639c |  |
| `dossier/handoff.md` | md | 1,344 | 18 | lf | utf-8 | 0 | 0 | 316 | ok | original | 44adf0d4aa709887a0b86b0258f38b9e12dc9764c763f1869d81c76c5a9c021d |  |
| `dossier/hardening.md` | md | 1,553 | 15 | lf | utf-8 | 0 | 0 | 187 | ok | original | f49e6b14a577da2bb5f503f50cceb65e53699a6ecf8c76fcb95b6edd5e40b99b |  |
| `dossier/limitations.md` | md | 1,735 | 21 | lf | utf-8 | 0 | 0 | 204 | ok | original | 0699dc72eb5bd704fc48286a79c996cf7365cf36820e9b8fe9d16f0748a6212f |  |
| `dossier/mechanism-design.md` | md | 1,942 | 34 | lf | utf-8 | 0 | 0 | 298 | ok | original | f316b8dfa1184c2de9316c1d1d4e9f1f241dfdd0078f351bd63a4ed244170e2e |  |
| `dossier/next-iteration-plan.md` | md | 1,460 | 15 | lf | utf-8 | 0 | 0 | 240 | ok | original | 3fdda949914338f429140e92b1d2eda6d6c65be09be1aafb7d0702ba1fac8d41 |  |
| `dossier/phase_0.json` | json | 2,572 | 61 | lf | utf-8 | 0 | 0 | 295 | ok | original | 9a87e97197957d9c77270824e1726614dce55ba681a10f92a0c8d6d7b73da924 |  |
| `dossier/phase_0_report.md` | md | 1,824 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | c1302a2c259e5bf1c7582e532659a070d9f15faadc94a61d09e93f78b628aa87 |  |
| `dossier/phase_1.json` | json | 2,445 | 55 | lf | utf-8 | 0 | 0 | 295 | ok | original | adf8b60a465973deadcddaf82e48f425b4e4509180a2d2365cb286784b14b4e0 |  |
| `dossier/phase_1_report.md` | md | 1,801 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | 40aa94311790f05e8e42950dab5d681e7193990442b2f67b8534fce95510106a |  |
| `dossier/phase_2.json` | json | 2,708 | 55 | lf | utf-8 | 0 | 0 | 404 | ok | original | 1448e530c6b953dbb5b97f9fa13015a33d3a9b3d1991b11f98f6f00f2b1a5d47 |  |
| `dossier/phase_2_report.md` | md | 1,947 | 42 | lf | utf-8 | 0 | 0 | 394 | ok | original | 6353ee20fd79d5e9adc831f401d6892ee3e2e4df36c2e0b3a81172b9f163202a |  |
| `dossier/phase_3.json` | json | 2,446 | 55 | lf | utf-8 | 0 | 0 | 295 | ok | original | 82f6f73b54b0826e4e9ac9273afc3f528815bee6d3520135fbcb4a8f61f15297 |  |
| `dossier/phase_3_report.md` | md | 1,814 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | 426fb12a02485f56b48d4794199505a784eff4b5bd2c086d357ec035bb3756cb |  |
| `dossier/phase_4.json` | json | 2,324 | 55 | lf | utf-8 | 0 | 0 | 295 | ok | original | d5ed5f7894bdbb043730f0f7a2dc8d3b37e353b68373e71c802466283be14522 |  |
| `dossier/phase_4_report.md` | md | 1,746 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | 9799844c77733ae603861e525a6e3614f7e839c3f85118286e5f6b1700f3b43e |  |
| `dossier/phase_5.json` | json | 2,225 | 57 | lf | utf-8 | 0 | 0 | 156 | ok | original | 670fb070f4ff63054b272faed3eda624b6dde186e905a31e688857f4f9f209bc |  |
| `dossier/phase_5_report.md` | md | 1,676 | 42 | lf | utf-8 | 0 | 0 | 186 | ok | original | 5daf6a183ffc66da296ba6f6bbdf02bd2b4d27082bb3ee880285bf424a1d98f0 |  |
| `dossier/replay.json` | json | 817 | 30 | lf | utf-8 | 0 | 0 | 113 | ok | original | 2045e01b1405a0492eeebcc1e5939c10d30779b6739a00df1c250f3fef4a0e9b |  |
| `dossier/replay_baseline.json` | json | 3,889 | 85 | lf | utf-8 | 0 | 0 | 155 | ok | original | 9435495875200b4ffbdb51cd622ee7b6d573f02d39232529b419c646ebe29d93 |  |
| `dossier/report.json` | json | 5,146 | 188 | lf | utf-8 | 0 | 0 | 318 | ok | original | 69ba4ab13d842964041e6843298013f53ea1a997d643e14b6c1fd795ec9192e5 |  |
| `dossier/results.md` | md | 4,234 | 45 | lf | utf-8 | 0 | 0 | 472 | ok | original | 553c262421c7d54ccd8def3a557c8c9ce25431b02db424d9776aff7f07c32077 |  |
| `dossier/resume.md` | md | 800 | 17 | lf | utf-8 | 0 | 0 | 191 | ok | original | 3a411a63bb9204cb8c50feb4649890fd26527d3b9a22c169cf7345dd64ccf9c8 |  |
| `dossier/rollback-register.md` | md | 866 | 9 | lf | utf-8 | 0 | 0 | 254 | ok | original | 3344e225ccc9a334f5c638347ea1708addb7d4e6b30bdb5b810ebff64d88c3bc |  |
| `dossier/spec-scope.md` | md | 3,728 | 43 | lf | utf-8 | 0 | 0 | 218 | ok | original | b0023de19ed8db0ffbbd28a9ca59e31255e3612a81f921cf603abad9d6c01270 |  |
| `dossier/task-evidence.md` | md | 19,380 | 120 | lf | utf-8 | 0 | 0 | 362 | ok | original | 2bdc1bf3b09f77b666b6d9e98bcac5e07fe8962ad2ccdf0c7dc39e65353fe678 |  |
| `dossier/threat-model.md` | md | 1,960 | 14 | lf | utf-8 | 0 | 0 | 264 | ok | original | e648d508be9cb97fa1f94a51c57ceb351314e46ababef74e3891f8d5a5fc05fe |  |
| `failure-cards.md` | md | 1,457 | 24 | lf | utf-8 | 0 | 0 | 153 | ok | original | f24a38eb8706036720de9fa3c79fe754d2e382d76896b4eb5567b2a0c629e8fa |  |
| `ff_triage.md` | md | 2,719 | 41 | lf | utf-8 | 0 | 0 | 218 | ok | original | ff52de65e3f3d68949fe44ba9a55cc57a0a359d97776a251da0d03c007a1639c |  |
| `fixtures/expected.jsonl` | jsonl | 6,449 | 20 | lf | utf-8 | 0 | 0 | 322 | ok | original | b5124f56db274de8c47f27b9b5457a78b77e4768f4a7a7210780225855f1651d |  |
| `handoff.md` | md | 1,344 | 18 | lf | utf-8 | 0 | 0 | 316 | ok | original | 44adf0d4aa709887a0b86b0258f38b9e12dc9764c763f1869d81c76c5a9c021d |  |
| `hardening.md` | md | 1,553 | 15 | lf | utf-8 | 0 | 0 | 187 | ok | original | f49e6b14a577da2bb5f503f50cceb65e53699a6ecf8c76fcb95b6edd5e40b99b |  |
| `limitations.md` | md | 1,735 | 21 | lf | utf-8 | 0 | 0 | 204 | ok | original | 0699dc72eb5bd704fc48286a79c996cf7365cf36820e9b8fe9d16f0748a6212f |  |
| `logs/preflight.log` | log | 1,025 | 8 | crlf | utf-8 | 0 | 0 | 310 | ok | original | 7de3ab570929fa0267fc9eb30f90585333050ef1ed4c2fcd43c65b25c7a6e59d |  |
| `logs/pytest.log` | log | 302 | 3 | crlf | utf-8 | 0 | 0 | 199 | ok | original | 2374c6000a03a8e3fb3d6924813038d010c80c8d94d167dc946af1100ffb66b5 |  |
| `logs/replay.log` | log | 1,701 | 10 | mixed | utf-8 | 0 | 0 | 268 | warning | original | bfe6d63029e9ca9925b01ce391bc3585626746f923e07f942aa3203a29a7aad8 | mixed line endings (CRLF/LF/CR) |
| `logs/reports.log` | log | 791 | 7 | mixed | utf-8 | 0 | 0 | 199 | warning | original | a43adb677724ed6183ecce4671144d9853edb53ae801a5818016a64472634d92 | mixed line endings (CRLF/LF/CR) |
| `logs/run.log` | log | 792 | 5 | crlf | utf-8 | 0 | 0 | 282 | ok | original | 6b4c239fa7241527ea995e0c8ed17f20aef834705d11583391c56bb6cf408813 |  |
| `mechanism-design.md` | md | 1,942 | 34 | lf | utf-8 | 0 | 0 | 298 | ok | original | f316b8dfa1184c2de9316c1d1d4e9f1f241dfdd0078f351bd63a4ed244170e2e |  |
| `neural_research_kits/INTEGRATION_MATRIX.md` | md | 5,219 | 31 | lf | utf-8 | 0 | 0 | 343 | ok | integration | 968e50f389868e07ff9ab9e4c6c4967ad35de87f6c9708d564aa443827dc191d |  |
| `neural_research_kits/PROVENANCE.md` | md | 9,739 | 152 | lf | utf-8 | 0 | 0 | 172 | ok | integration | 1982e3a663a2c1b742c48b90f14be9a7b98fb68f68f2f5a5d2f6fba7cf782914 |  |
| `neural_research_kits/README.md` | md | 7,607 | 153 | lf | utf-8 | 0 | 0 | 147 | ok | integration | 543a9058a53c254ab550486a1cc921facf7c9c6bc06a1d0fa539424f4cfb6c5a |  |
| `neural_research_kits/__init__.py` | py | 1,910 | 61 | lf | utf-8 | 0 | 0 | 102 | ok | integration | b96d3876d3e997745ff4a900e6d877c2b80c461ff9d35f2352a4fb3e2b372e7f |  |
| `neural_research_kits/__main__.py` | py | 6,065 | 149 | lf | utf-8 | 0 | 0 | 109 | ok | integration | da3f3f1dd5a0907ce04581599b5f19cb854df453d621442e10c0bb6e9124d2ed |  |
| `neural_research_kits/affine.py` | py | 11,611 | 325 | lf | utf-8 | 0 | 0 | 98 | ok | integration | 7cac505ff78b2769a8e24ae7b342154b26fa6f3d3967cbc17206d07c765450c5 |  |
| `neural_research_kits/audit.py` | py | 48,704 | 1041 | lf | utf-8 | 0 | 0 | 318 | ok | integration | bc47c35d0998cd26b44080a73c80c99d84b08f16a52a28a8f08419e3310219c0 |  |
| `neural_research_kits/bindings.py` | py | 8,604 | 202 | lf | utf-8 | 0 | 0 | 116 | ok | integration | bf02d174c408854eec6caa36e75f9e00080dcb327801f9bc5f3e945aaf85c162 |  |
| `neural_research_kits/runner.py` | py | 25,690 | 576 | lf | utf-8 | 0 | 0 | 107 | ok | integration | b3fa6481f95becd56dd5c9a413f8a382c279eb865d1facd800f2c0c4a24ab763 |  |
| `next-iteration-plan.md` | md | 1,460 | 15 | lf | utf-8 | 0 | 0 | 240 | ok | original | 3fdda949914338f429140e92b1d2eda6d6c65be09be1aafb7d0702ba1fac8d41 |  |
| `preflight/report.json` | json | 5,146 | 188 | lf | utf-8 | 0 | 0 | 318 | ok | original | 69ba4ab13d842964041e6843298013f53ea1a997d643e14b6c1fd795ec9192e5 |  |
| `qualification/b12_core.json` | json | 717 | 21 | lf | utf-8 | 0 | 0 | 133 | ok | original | 9b17d047c4f7444b7e7614ce0d17474d34a0c81bafda03d4d88d8c85b6a07068 |  |
| `registry/anchors.json` | json | 32,003 | 1077 | lf | utf-8 | 0 | 0 | 150 | ok | original | a037bf39aec8e51a2b9dad1905eec1f978397da32da547fd4fbe2e4819ed06ed |  |
| `registry/source-register.md` | md | 7,031 | 44 | lf | utf-8 | 0 | 0 | 271 | ok | original | f5b8fc786d9a8ffdf00475cf7345a14fcadae26545b44a81601aa82d9034969e |  |
| `registry/sources.jsonl` | jsonl | 12,533 | 31 | lf | utf-8 | 0 | 0 | 548 | ok | original | 07bb4fb1989225e6a69700f440641c0db936876aaf5b74d20008047d2bbca618 |  |
| `results.md` | md | 4,234 | 45 | lf | utf-8 | 0 | 0 | 472 | ok | original | 553c262421c7d54ccd8def3a557c8c9ce25431b02db424d9776aff7f07c32077 |  |
| `resume.md` | md | 800 | 17 | lf | utf-8 | 0 | 0 | 191 | ok | original | 3a411a63bb9204cb8c50feb4649890fd26527d3b9a22c169cf7345dd64ccf9c8 |  |
| `rollback-register.md` | md | 866 | 9 | lf | utf-8 | 0 | 0 | 254 | ok | original | 3344e225ccc9a334f5c638347ea1708addb7d4e6b30bdb5b810ebff64d88c3bc |  |
| `spec-scope.md` | md | 3,728 | 43 | lf | utf-8 | 0 | 0 | 218 | ok | original | b0023de19ed8db0ffbbd28a9ca59e31255e3612a81f921cf603abad9d6c01270 |  |
| `src/preflight_b12.py` | py | 385 | 10 | lf | utf-8 | 0 | 0 | 91 | ok | original | 356c46d50dc537a8bde3a22251a5a55c73e96d2d4a98c72d799b61ca2fe200dd |  |
| `src/replay_b12.py` | py | 557 | 13 | lf | utf-8 | 0 | 0 | 91 | ok | original | d4e94a23baab6c9fd9eb4a28e8f03b5687c9e4015facdacb6070d6d3359e409a |  |
| `src/run_b12.py` | py | 399 | 10 | lf | utf-8 | 0 | 0 | 102 | ok | original | 653d22f9a4bc56c1c4e94585fd3e6864c295f50a78882da5104653f6f6f5dc82 |  |
| `src/write_reports_b12.py` | py | 380 | 10 | lf | utf-8 | 0 | 0 | 90 | ok | original | f057e8fbb7fcfb1b4c246946b894240c4f77e53eda208780c413a16653589c60 |  |
| `task-evidence.md` | md | 19,380 | 120 | lf | utf-8 | 0 | 0 | 362 | ok | original | 2bdc1bf3b09f77b666b6d9e98bcac5e07fe8962ad2ccdf0c7dc39e65353fe678 |  |
| `tests/test_b12.py` | py | 5,232 | 130 | lf | utf-8 | 0 | 0 | 149 | ok | original | 9aa24429898fbd92ac365d7044ae638cab22e101e58833e16c0ffeaf7a27ce25 |  |
| `tests/test_neural_kits.py` | py | 28,937 | 718 | lf | utf-8 | 0 | 0 | 115 | ok | integration | 6ae722f5c1856f4d1ddeae0f90c26fe5ad1f5e327e3350f9549e07ce3911ee04 |  |
| `threat-model.md` | md | 1,960 | 14 | lf | utf-8 | 0 | 0 | 264 | ok | original | e648d508be9cb97fa1f94a51c57ceb351314e46ababef74e3891f8d5a5fc05fe |  |
| `upgrades/neural_research_kits/ABILITY_REPORT.md` | md | 6,288 | 60 | lf | utf-8 | 0 | 0 | 322 | ok | sidecar-root, sidecar-inner | 2adba4aea014b4c79d7c93e64eba61c35caede9e84e659dbe3e3db67e7b4a9df |  |
| `upgrades/neural_research_kits/PERFORMANCE_REPORT.md` | md | 1,224 | 21 | lf | utf-8 | 0 | 0 | 97 | ok | sidecar-root, sidecar-inner | dbbc1bde1d211f3de6a8434d60e1444c95b4b96df1225f19c268c305bec1d296 |  |
| `upgrades/neural_research_kits/README.md` | md | 3,001 | 57 | lf | utf-8 | 0 | 0 | 94 | ok | sidecar-root, sidecar-inner | 83ab55b3ba9d8f6bc7bbd1ec0843fac9b2becde5dffb7a583641b7787ba370c3 |  |
| `upgrades/neural_research_kits/SHA256SUMS_UPGRADE.txt` | txt | 6,916 | 68 | lf | utf-8 | 0 | 0 | 113 | ok | sidecar-root | f9e70b1595daef94869e6e0d45993c72cd646824b28357e090894a2f534c6132 |  |
| `upgrades/neural_research_kits/apply_kits.js` | js | 22,867 | 607 | lf | utf-8 | 0 | 0 | 114 | ok | sidecar-root, sidecar-inner | 47e7ee0c7d99826a6cfcfe23c0e2e0fdacfd08ce2fa3851a5987ab06116a5460 |  |
| `upgrades/neural_research_kits/apply_kits.py` | py | 28,761 | 637 | lf | utf-8 | 0 | 0 | 198 | ok | sidecar-root, sidecar-inner | 26fd18d0141c703124b18078cefa86ef9a1eda4f5638486c5b481c2567da2b50 |  |
| `upgrades/neural_research_kits/kit_application.json` | json | 12,231 | 528 | lf | utf-8 | 0 | 0 | 100 | ok | sidecar-root, sidecar-inner | 1da647976c971b1d5ec06105d32c6b90e051d9d08480ff4c20d854819bd892b8 |  |
| `upgrades/neural_research_kits/performance_report.json` | json | 1,201 | 42 | lf | utf-8 | 0 | 0 | 95 | ok | sidecar-root, sidecar-inner | d3288427858e355d573f6f3ba65175e34b60937e548023f387bd3f20aff6eb16 |  |
| `upgrades/neural_research_kits/upgrade_results.json` | json | 11,923 | 513 | lf | utf-8 | 0 | 0 | 114 | ok | sidecar-root, sidecar-inner | ed0fe5879ebcf3d41eb180e231ebcfeaee5e130694b21921b2583ee0337329ca |  |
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
| `validation/phase_0.json` | json | 2,572 | 61 | lf | utf-8 | 0 | 0 | 295 | ok | original | 9a87e97197957d9c77270824e1726614dce55ba681a10f92a0c8d6d7b73da924 |  |
| `validation/phase_0_report.md` | md | 1,824 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | c1302a2c259e5bf1c7582e532659a070d9f15faadc94a61d09e93f78b628aa87 |  |
| `validation/phase_1.json` | json | 2,445 | 55 | lf | utf-8 | 0 | 0 | 295 | ok | original | adf8b60a465973deadcddaf82e48f425b4e4509180a2d2365cb286784b14b4e0 |  |
| `validation/phase_1_report.md` | md | 1,801 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | 40aa94311790f05e8e42950dab5d681e7193990442b2f67b8534fce95510106a |  |
| `validation/phase_2.json` | json | 2,708 | 55 | lf | utf-8 | 0 | 0 | 404 | ok | original | 1448e530c6b953dbb5b97f9fa13015a33d3a9b3d1991b11f98f6f00f2b1a5d47 |  |
| `validation/phase_2_report.md` | md | 1,947 | 42 | lf | utf-8 | 0 | 0 | 394 | ok | original | 6353ee20fd79d5e9adc831f401d6892ee3e2e4df36c2e0b3a81172b9f163202a |  |
| `validation/phase_3.json` | json | 2,446 | 55 | lf | utf-8 | 0 | 0 | 295 | ok | original | 82f6f73b54b0826e4e9ac9273afc3f528815bee6d3520135fbcb4a8f61f15297 |  |
| `validation/phase_3_report.md` | md | 1,814 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | 426fb12a02485f56b48d4794199505a784eff4b5bd2c086d357ec035bb3756cb |  |
| `validation/phase_4.json` | json | 2,324 | 55 | lf | utf-8 | 0 | 0 | 295 | ok | original | d5ed5f7894bdbb043730f0f7a2dc8d3b37e353b68373e71c802466283be14522 |  |
| `validation/phase_4_report.md` | md | 1,746 | 42 | lf | utf-8 | 0 | 0 | 285 | ok | original | 9799844c77733ae603861e525a6e3614f7e839c3f85118286e5f6b1700f3b43e |  |
| `validation/phase_5.json` | json | 2,225 | 57 | lf | utf-8 | 0 | 0 | 156 | ok | original | 670fb070f4ff63054b272faed3eda624b6dde186e905a31e688857f4f9f209bc |  |
| `validation/phase_5_report.md` | md | 1,676 | 42 | lf | utf-8 | 0 | 0 | 186 | ok | original | 5daf6a183ffc66da296ba6f6bbdf02bd2b4d27082bb3ee880285bf424a1d98f0 |  |
| `validation/replay.json` | json | 817 | 30 | lf | utf-8 | 0 | 0 | 113 | ok | original | 2045e01b1405a0492eeebcc1e5939c10d30779b6739a00df1c250f3fef4a0e9b |  |
| `validation/replay_baseline.json` | json | 3,889 | 85 | lf | utf-8 | 0 | 0 | 155 | ok | original | 9435495875200b4ffbdb51cd622ee7b6d573f02d39232529b419c646ebe29d93 |  |
| `verification/replay/run1/digest.json` | json | 274 | 9 | lf | utf-8 | 0 | 0 | 88 | ok | original | f357b31972f1798839afeb94c90ea5eb433c9ca8eea06125412aeee2be310996 |  |
| `verification/replay/run2/digest.json` | json | 274 | 9 | lf | utf-8 | 0 | 0 | 88 | ok | original | 8c60fafdfc6486c8ea8dd5e3cdcbc80d1a375917c60859d735abeb485849a890 |  |
| `verification/replay/run3/digest.json` | json | 274 | 9 | lf | utf-8 | 0 | 0 | 88 | ok | original | 173ca3810bb6a4e64efc99390353cfe6b867723658844b1c152072ec4470f80d |  |
