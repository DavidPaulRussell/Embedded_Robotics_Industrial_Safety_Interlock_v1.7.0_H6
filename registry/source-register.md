# B09 — Source Register (RG1)

Total sources: 31 (1 spec, 1 atlas, 1 config, 1 qualification probe, 27 paired vault locations, 1 locator policy).

| ID | Classification | Type | Reference | Verification |
|---|---|---|---|---|
| SRC-SPEC-B09 | source-stated | institutional_master_prompt | attachment_extracted/01_Modular_Master_Prompts_001_041/09_Embedded_Robotics_Industrial_Safety_Interl | file hash verified against work/specs.json manifest |
| SRC-ATLAS-B09 | source-stated | portfolio_index | attachment_extracted/00_Atlas_and_Index/00_Master_Portfolio_Index_Dependency_Matrix_UMF_8S_001_041.m | verified in v2.0 package manifest |
| SRC-CONFIG-B09 | implementation-choice | versioned_configuration | config.json | hashed in artifacts_digest.json and preflight/report.json |
| SRC-PROBE-B09 | computed-evidence | qualification_probe | qualification/b09_core.json | executed by src/run_*.py and reproduced in 3 cold replay subprocesses (timing-stripped digest) |
| SRC-PV-P12393 | vault-context | prompt_workflow_vault_location | P12393 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P09640 | vault-context | prompt_workflow_vault_location | P09640 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P11979 | vault-context | prompt_workflow_vault_location | P11979 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P05519 | vault-context | prompt_workflow_vault_location | P05519 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-FF-D00244 | vault-context (archive-reported) | finished_future_programme | D00244 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00258 | vault-context (archive-reported) | finished_future_programme | D00258 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00245 | vault-context (archive-reported) | finished_future_programme | D00245 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00249 | vault-context (archive-reported) | finished_future_programme | D00249 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00252 | vault-context (archive-reported) | finished_future_programme | D00252 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-PV-P01718 | vault-context | prompt_workflow_vault_location | P01718 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-FF-D00250 | vault-context (archive-reported) | finished_future_programme | D00250 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00253 | vault-context (archive-reported) | finished_future_programme | D00253 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-PV-P06626 | vault-context | prompt_workflow_vault_location | P06626 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-FF-D00248 | vault-context (archive-reported) | finished_future_programme | D00248 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00255 | vault-context (archive-reported) | finished_future_programme | D00255 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-PV-P06446 | vault-context | prompt_workflow_vault_location | P06446 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-FF-D00260 | vault-context (archive-reported) | finished_future_programme | D00260 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-FF-D00246 | vault-context (archive-reported) | finished_future_programme | D00246 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-PV-P10894 | vault-context | prompt_workflow_vault_location | P10894 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-FF-D00247 | vault-context (archive-reported) | finished_future_programme | D00247 | cards read during v2.0 portfolio build; archive verdict NOT used as build evidence; external locators PRIMARY_SOURCE_UNVERIFIED |
| SRC-PV-P07948 | vault-context | prompt_workflow_vault_location | P07948 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P07090 | vault-context | prompt_workflow_vault_location | P07090 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P00032 | vault-context | prompt_workflow_vault_location | P00032 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P01198 | vault-context | prompt_workflow_vault_location | P01198 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P01969 | vault-context | prompt_workflow_vault_location | P01969 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P06065 | vault-context | prompt_workflow_vault_location | P06065 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |
| SRC-PV-P00205 | vault-context | prompt_workflow_vault_location | P00205 | cards read during v2.0 portfolio build; external locators NOT dereferenced (PRIMARY_SOURCE_UNVERIFIED) |

## Locator policy

- Primary-source locators inside vault cards (external URLs/files) are flagged **PRIMARY_SOURCE_UNVERIFIED**; they were not dereferenced in this execution.
- Finished Future archive verdicts are treated as archive-reported context only and are **not** used as build evidence.
- Paired cards are bound by phase in the v2.0 package `phase_crosswalk.csv`; **0 cards are claimed individually satisfied** in this pass.
- v2.0 package counts: {"anchors": 80, "cards": 1070, "cards_finished_future": 144, "cards_prompt_vault": 926, "context": 39, "core": 704, "distinct_locators": 17, "locations": 27, "locations_finished_future": 12, "locations_prompt_vault": 15, "phases": 6, "spine": 247}
