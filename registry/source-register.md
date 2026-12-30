# B12 — Source Register (RG1)

Total sources: 31 (1 spec, 1 atlas, 1 config, 1 qualification probe, 27 paired vault locations, 1 locator policy).

| ID | Classification | Type | Reference | Verification |
|---|---|---|---|---|
| SRC-SPEC-B12 | source-stated | institutional_master_prompt | attachment_extracted/01_Modular_Master_Prompts_001_041/12_CartWheel_Factory_Law_to_Product_Foundry_M | file hash verified against work/specs.json manifest |
| SRC-ATLAS-B12 | source-stated | portfolio_index | attachment_extracted/00_Atlas_and_Index/00_Master_Portfolio_Index_Dependency_Matrix_UMF_8S_001_041.m | verified in v2.0 package manifest |
| SRC-CONFIG-B12 | implementation-choice | versioned_configuration | config.json | hashed in artifacts_digest.json and preflight/report.json |
| SRC-PROBE-B12 | computed-evidence | qualification_probe | qualification/b12_core.json | executed by src/run_*.py and reproduced in 3 cold replay subprocesses (timing-stripped digest) |
| SRC-FF-D00324 | vault-context (archive-reported) | finished_future_programme | D00324 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00261 | vault-context (archive-reported) | finished_future_programme | D00261 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00421 | vault-context (archive-reported) | finished_future_programme | D00421 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00311 | vault-context (archive-reported) | finished_future_programme | D00311 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00251 | vault-context (archive-reported) | finished_future_programme | D00251 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00471 | vault-context (archive-reported) | finished_future_programme | D00471 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00331 | vault-context (archive-reported) | finished_future_programme | D00331 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00256 | vault-context (archive-reported) | finished_future_programme | D00256 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00264 | vault-context (archive-reported) | finished_future_programme | D00264 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00319 | vault-context (archive-reported) | finished_future_programme | D00319 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-PV-P07080 | vault-context | prompt_workflow_vault_location | P07080 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-FF-D00164 | vault-context (archive-reported) | finished_future_programme | D00164 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00398 | vault-context (archive-reported) | finished_future_programme | D00398 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-PV-P04398 | vault-context | prompt_workflow_vault_location | P04398 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P02006 | vault-context | prompt_workflow_vault_location | P02006 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P09383 | vault-context | prompt_workflow_vault_location | P09383 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P09379 | vault-context | prompt_workflow_vault_location | P09379 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P08624 | vault-context | prompt_workflow_vault_location | P08624 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P00834 | vault-context | prompt_workflow_vault_location | P00834 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P01680 | vault-context | prompt_workflow_vault_location | P01680 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P08635 | vault-context | prompt_workflow_vault_location | P08635 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P00841 | vault-context | prompt_workflow_vault_location | P00841 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P10989 | vault-context | prompt_workflow_vault_location | P10989 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P02579 | vault-context | prompt_workflow_vault_location | P02579 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P00532 | vault-context | prompt_workflow_vault_location | P00532 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P01655 | vault-context | prompt_workflow_vault_location | P01655 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P00832 | vault-context | prompt_workflow_vault_location | P00832 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |

## Locator policy

- Primary-source locators inside vault cards (external URLs/files) are flagged **PRIMARY_SOURCE_UNVERIFIED**; they were not dereferenced in this execution.
- Finished Future archive verdicts are treated as archive-reported context only and are **not** used as build evidence.
- Paired cards are bound by phase in the v2.0 package `phase_crosswalk.csv`; **0 cards are claimed individually satisfied** in this pass.
- v2.0 package counts: {"anchors": 81, "cards": 1091, "cards_finished_future": 144, "cards_prompt_vault": 947, "context": 203, "core": 560, "distinct_locators": 22, "locations": 27, "locations_finished_future": 12, "locations_prompt_vault": 15, "phases": 6, "spine": 247}
