# All Exported Chat Sessions — Unified Bundle (2026-12-19)

Consolidated archive of all **6 previous chat sessions** whose final prompt was `export this whole chat session to md`, including:
- **Existing exports** and key produced Markdown reports/artifacts from each session (`existing_exports/`)
- **Guaranteed-complete verbatim prompts & replies** regenerated directly from `transcript_full.jsonl` (`verbatim_prompts_and_replies.md`) — every user turn (including the final export turn) and every assistant reply
- **Raw agent logs** (`agent_logs/transcript.jsonl` + `agent_logs/transcript_full.jsonl`), plus **all 3 spawned subagent logs & verbatim messages** (`agent_logs/subagents/`)
- **Prompt docs, text files, and uploaded inputs** (`prompt_docs_and_inputs/`)

## Session Summary

| # | Session | ID | User Turns | Assistant Replies | Steps | Subagents | Existing Exports | Prompt Docs/Inputs | Folder |
|---|---------|----|-----------:|------------------:|------:|----------:|-----------------:|-------------------:|--------|
| 1 | Playwright CLI and MV3 Extension X Capture | `1dad9425` | 3 | 3 | 72 | 0 | 1 | 3 | [`01_Playwright_CLI_and_MV3_Extension_X_Capture__1dad9425/`](01_Playwright_CLI_and_MV3_Extension_X_Capture__1dad9425/) |
| 2 | Inspecting And Cleaning Threejs Skills | `096539f5` | 3 | 5 | 66 | 1 | 4 | 4 | [`02_Inspecting_And_Cleaning_Threejs_Skills__096539f5/`](02_Inspecting_And_Cleaning_Threejs_Skills__096539f5/) |
| 3 | Phase 0b Resume And Integration State | `02fcf502` | 18 | 29 | 351 | 0 | 2 | 13 | [`03_Phase_0b_Resume_And_Integration_State__02fcf502/`](03_Phase_0b_Resume_And_Integration_State__02fcf502/) |
| 4 | Skillburts Drive Document Analysis | `a7ea6fd3` | 5 | 7 | 173 | 2 | 5 | 8 | [`04_Skillburts_Drive_Document_Analysis__a7ea6fd3/`](04_Skillburts_Drive_Document_Analysis__a7ea6fd3/) |
| 5 | $70k / $100k Goal Remap Analysis | `ce2ab8ff` | 3 | 6 | 175 | 0 | 2 | 15 | [`05_70k_100k_Goal_Remap_Analysis__ce2ab8ff/`](05_70k_100k_Goal_Remap_Analysis__ce2ab8ff/) |
| 6 | Burticrazy Forensic Baseline And Handoff | `94761144` | 8 | 20 | 466 | 0 | 2 | 1 | [`06_Burticrazy_Forensic_Baseline_And_Handoff__94761144/`](06_Burticrazy_Forensic_Baseline_And_Handoff__94761144/) |

## Notes on Deduplication, Exclusions & Redaction

- **Total secret redactions applied across copied files:** `6` (original brain logs were NOT modified). Specifically, the live `colab-runtime-proxy-token` JWT inside session `94761144`'s raw `transcript_full.jsonl` copy was replaced with `REDACTED`.
- **Session `02fcf502` (`Google_Search.md`):** Identical by SHA-256 to uploaded `media_1797688688764_66c4be24.md`, so stored once as `uploaded_Google_Search_converted.md`.
- **Session `94761144` (`media_1797691381250_b4081169.md`):** Identical by SHA-256 (`1248840f02ea...`) to `media_1797691161834_2ca54255.md`, so stored once.
- **Session `a7ea6fd3` (`media_1797700845647_8251e016.pdf`):** `0`-byte empty upload — skipped.
- **Session `ce2ab8ff` raw `SHELF_01..08_part*.md` archives (~80+ MB):** Left in place at `/home/burtidev/.gemini/antigravity/brain/ce2ab8ff-32b9-4ffa-a3e5-45d584fbbf3c/scratch/` (and `shelves_rest/`) so this bundle stays compact; the extracted summary `extracted_shelf07_key_sessions.md` and all goal/offer/GPI/pilot docs are included.
- **Session `ce2ab8ff` `MAXIMUS_DeepResearch_Report.pdf` (1.45 MB):** Also preserved at `/home/burtidev/.gemini/antigravity/scratch/00_GOALS_AND_NORTH_STAR/MAXIMUS_DeepResearch_Report.pdf`.
- **Not included (different earlier chats not in the screenshot):** `9d51aec7` (Convert Text To Markdown), `4034aaa9` (Install GitHub CLI), `ddb34276` (WSL Project Folder Setup).

## Complete File Manifest

| Session Folder | Relative File | Bytes | SHA-256 (prefix) | Redactions |
|----------------|---------------|------:|------------------|-----------:|
| `01_Playwright_CLI_and_MV3_Extension_X_Capture__1dad9425` | `existing_exports/CHAT_EXPORT_2026-12-19.md` | 37,389 | `a17b097ccdd8` | 0 |
| `01_Playwright_CLI_and_MV3_Extension_X_Capture__1dad9425` | `prompt_docs_and_inputs/SESSION_HANDOFF.md` | 26,955 | `4f4971feaa1b` | 0 |
| `01_Playwright_CLI_and_MV3_Extension_X_Capture__1dad9425` | `prompt_docs_and_inputs/harpa_x_pipeline_README.md` | 1,249 | `00a369c81617` | 0 |
| `01_Playwright_CLI_and_MV3_Extension_X_Capture__1dad9425` | `prompt_docs_and_inputs/chrome_extension_README.md` | 1,861 | `6f9f3ee90e81` | 0 |
| `01_Playwright_CLI_and_MV3_Extension_X_Capture__1dad9425` | `agent_logs/transcript.jsonl` | 126,183 | `d5d6f29c6309` | 0 |
| `01_Playwright_CLI_and_MV3_Extension_X_Capture__1dad9425` | `agent_logs/transcript_full.jsonl` | 233,659 | `907489e3f9b5` | 0 |
| `01_Playwright_CLI_and_MV3_Extension_X_Capture__1dad9425` | `verbatim_prompts_and_replies.md` | 33,149 | `7c7c217bd70c` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `existing_exports/chat_session_export.md` | 8,372 | `d3d76e63732b` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `existing_exports/chat_export_096539f5.md` | 84,115 | `be9f63308a5b` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `existing_exports/chat_session_clean.md` | 8,484 | `cff0ae0fed7d` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `existing_exports/INGESTION_REPORT_x_2123178116604416115.md` | 8,170 | `097c75c934b1` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `prompt_docs_and_inputs/grok_pipeline_README.md` | 2,259 | `1a2e4ea58ebf` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `prompt_docs_and_inputs/link_manifest.json` | 2,080 | `b20a2c5c2a78` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `prompt_docs_and_inputs/contract.json` | 565 | `eb052ef7b8b4` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `prompt_docs_and_inputs/browser_evidence_final_step_6.png` | 308,075 | `923596dea4da` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `agent_logs/transcript.jsonl` | 107,407 | `ea1313f67bbf` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `agent_logs/transcript_full.jsonl` | 174,483 | `fcb1d9a17731` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `verbatim_prompts_and_replies.md` | 10,261 | `f1e18f3d29d0` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `agent_logs/subagents/a5383983-b108-4bf6-9136-cb99ff5b280f/transcript.jsonl` | 26,171 | `41ea01d43e31` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `agent_logs/subagents/a5383983-b108-4bf6-9136-cb99ff5b280f/transcript_full.jsonl` | 90,437 | `6dcba737459c` | 0 |
| `02_Inspecting_And_Cleaning_Threejs_Skills__096539f5` | `agent_logs/subagents/a5383983-b108-4bf6-9136-cb99ff5b280f/verbatim_messages.md` | 1,492 | `aef283b9b99f` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `existing_exports/BUrticrazy_Chat_Session_Export_2026-12-19.md` | 215,157 | `34038233c49e` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `existing_exports/BURTICRAZY_MASTER_ROUNDUP_AND_HANDOFF.md` | 19,700 | `8166b61c7b8c` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/uploaded_media_1797678294921_3b2b7369.md` | 341,196 | `7c45587a4325` | 1 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/uploaded_media_1797686893367_7a9547a4.mhtml` | 2,513,133 | `1f47ba3782cd` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/uploaded_media_1797688498668_cf497254.mhtml` | 4,346,627 | `ec3b6f201d53` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/uploaded_Google_Search_converted.md` | 92,752 | `f0cd1326f57d` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/Harpa_AI_Browser_Features_-_Google_Search.md` | 77,429 | `4dc2795d55cc` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/TOPOLOGICAL_BUILD_ORDER.md` | 3,151 | `ec644566b34b` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/gpi_docs/Gpi.md` | 71,385 | `2bf73d2d69f1` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/gpi_docs/gpi_v1.txt` | 381,102 | `51370a16829f` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/gpi_docs/MAXIMUS_GPI_CHECKPOINT_2026-12-14.md` | 16,876 | `c648f697ceab` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/gpi_docs/master_disposition_3plane.md` | 14,097 | `7022bcedcee0` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/bsringer_code/RINGER_TEE_PILOT.md` | 6,098 | `b13cb7d22b21` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/bsringer_code/RINGER_TEE_PROCESS_LOG.md` | 5,851 | `3d212ddfdef2` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `prompt_docs_and_inputs/gpi_bridge/FBL008_REPORT.txt` | 11,225 | `24a0d0da456b` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `agent_logs/transcript.jsonl` | 594,750 | `0fd4f331f3be` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `agent_logs/transcript_full.jsonl` | 1,169,548 | `f5e40aea2b43` | 0 |
| `03_Phase_0b_Resume_And_Integration_State__02fcf502` | `verbatim_prompts_and_replies.md` | 269,201 | `e4f272f2a336` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `existing_exports/chat_session_a7ea6fd3_export.md` | 86,349 | `425917768d14` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `existing_exports/skillburts_deep_analysis_report.md` | 18,651 | `c931ee404770` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `existing_exports/canonical_trouser_and_research_layer_blueprint.md` | 13,132 | `d6aabedcfe9b` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `existing_exports/grok_share_67de3c23_ingested.md` | 1,958 | `5f2e5b9ee338` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `existing_exports/KNITWEAR_HARVEST_SPEC.md` | 4,830 | `cc1758e2865c` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `prompt_docs_and_inputs/skillburts_doc.md` | 143,221 | `0ecfe9571191` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `prompt_docs_and_inputs/ttt_doc.md` | 10,793 | `67fd1d24aeba` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `prompt_docs_and_inputs/BUrticrazy_Forensic_Recovery.txt` | 670,951 | `3036309fe578` | 3 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `prompt_docs_and_inputs/arrange_BS_RINGER_001.txt` | 152,778 | `e1d23974e3a3` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `prompt_docs_and_inputs/uploaded_media_1797699735659_4c7db755.mhtml` | 7,163,621 | `15df6ff35f1c` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `prompt_docs_and_inputs/uploaded_media_1797699779826_b08a38a7.mhtml` | 6,643,221 | `176912ac5b55` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `prompt_docs_and_inputs/uploaded_media_1797700489058_479bb0c0.jpg` | 268,759 | `54060172f63b` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `prompt_docs_and_inputs/browser_evidence_final_step_52.png` | 107,645 | `9e079ee4249c` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `agent_logs/transcript.jsonl` | 359,816 | `e018df69ba1a` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `agent_logs/transcript_full.jsonl` | 724,982 | `1b4d17f45a9b` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `verbatim_prompts_and_replies.md` | 28,563 | `584b0884fbab` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `agent_logs/subagents/3df122e0-2094-4a36-b738-938ea1bfece7/transcript.jsonl` | 182,602 | `7edaeed3770d` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `agent_logs/subagents/3df122e0-2094-4a36-b738-938ea1bfece7/transcript_full.jsonl` | 728,990 | `8a84ecc7bc0b` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `agent_logs/subagents/3df122e0-2094-4a36-b738-938ea1bfece7/verbatim_messages.md` | 44,810 | `0402a8a5e965` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `agent_logs/subagents/a3ab3f2b-b0dd-4e87-9512-b0119fc97c94/transcript.jsonl` | 61,953 | `aeb6a144d747` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `agent_logs/subagents/a3ab3f2b-b0dd-4e87-9512-b0119fc97c94/transcript_full.jsonl` | 82,780 | `6af9748d2228` | 0 |
| `04_Skillburts_Drive_Document_Analysis__a7ea6fd3` | `agent_logs/subagents/a3ab3f2b-b0dd-4e87-9512-b0119fc97c94/verbatim_messages.md` | 2,174 | `5b24dba3ae04` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `existing_exports/session_export.md` | 33,003 | `7c2c186664df` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `existing_exports/MERGED_GOALS_NORTH_STAR.md` | 3,951 | `08f5fb60b013` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/DEEP_RESEARCH_MISSION.txt` | 27,313 | `90407e0a19be` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/GOAL.md` | 3,092 | `bd1bb4835015` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/GOAL_BOARD.md` | 970 | `ab1e283680ab` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/GOAL_STATE.json` | 2,748 | `1bfd766b4f0a` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/GPI_DOC.md` | 71,217 | `23151ce4a969` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/JV_AGREEMENT_GTA6_IP_RINGFENCE.md` | 2,823 | `0568f80514b8` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/MAXIMUS_GPI_CHECKPOINT.md` | 16,270 | `82cc16c2fd99` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/OFFER_A.md` | 1,207 | `53cba0d6b022` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/OFFER_B.md` | 1,000 | `51918d71a3b9` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/OFFER_C.md` | 2,368 | `6eb5ca182a4a` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/RINGER_TEE_PILOT.md` | 6,153 | `49ccf670377a` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/RINGER_TEE_PROCESS_LOG.md` | 5,886 | `48b05039358c` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/extracted_shelf07_key_sessions.md` | 70,315 | `b5572c3812b4` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/maximus_60day.md` | 74,922 | `50600d86c66f` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `prompt_docs_and_inputs/Shirt_Pilot_Execution.md` | 488,992 | `4db90a02f636` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `agent_logs/transcript.jsonl` | 367,372 | `5a9fb8ce0e91` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `agent_logs/transcript_full.jsonl` | 633,770 | `c0d2fb230415` | 0 |
| `05_70k_100k_Goal_Remap_Analysis__ce2ab8ff` | `verbatim_prompts_and_replies.md` | 28,773 | `f67903e22df5` | 0 |
| `06_Burticrazy_Forensic_Baseline_And_Handoff__94761144` | `existing_exports/CHAT_SESSION_94761144_FULL.md` | 1,199,770 | `9676800d248f` | 0 |
| `06_Burticrazy_Forensic_Baseline_And_Handoff__94761144` | `existing_exports/CHAT_SESSION_94761144_CLEAN.md` | 127,165 | `cd01ccb3d46e` | 0 |
| `06_Burticrazy_Forensic_Baseline_And_Handoff__94761144` | `prompt_docs_and_inputs/uploaded_media_1797691161834_2ca54255.md` | 136,190 | `1248840f02ea` | 0 |
| `06_Burticrazy_Forensic_Baseline_And_Handoff__94761144` | `agent_logs/transcript.jsonl` | 899,841 | `32be047dcafd` | 1 |
| `06_Burticrazy_Forensic_Baseline_And_Handoff__94761144` | `agent_logs/transcript_full.jsonl` | 1,583,710 | `1a1b3c84e156` | 1 |
| `06_Burticrazy_Forensic_Baseline_And_Handoff__94761144` | `verbatim_prompts_and_replies.md` | 105,034 | `036362a70bea` | 0 |

**Total files (excluding this `INDEX.md`):** `87` | **Total size:** `34,838,528` bytes (`33.22` MiB)
