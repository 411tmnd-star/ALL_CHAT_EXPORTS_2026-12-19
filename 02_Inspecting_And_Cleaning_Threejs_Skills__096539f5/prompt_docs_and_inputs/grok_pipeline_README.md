# grok_pipeline

Captures Grok conversations into untouched raw JSON, splits them into lossless, SHA-256-verified `PROMPTS` and `REPLIES` Markdown (via `chatgpt_takeout_split`), writes interleaved full transcripts (`CONVERSATIONS/`), and extracts deduplicated X status URLs, X handles, and GitHub repositories for downstream handoff.

## Usage

```powershell
# 1. Public Grok /share/ link (headless Chrome/Edge, no login required)
python -I -X utf8 code\grok_pipeline.py https://grok.com/share/<share-id>

# 2. Private Grok /c/ link (launch Chrome with --remote-debugging-port=9222 logged into grok.com)
python -I -X utf8 code\grok_pipeline.py https://grok.com/c/<conversation-id>

# 3. Offline DevTools mode (drop share_link.json or response-node.json + load-responses.json into in/)
python -I -X utf8 code\grok_pipeline.py --raw-dir in

# 4. Official xAI Data Controls export (Settings -> Data Controls -> Download your data)
python -I -X utf8 code\grok_pipeline.py --export-json in\prod-grok-backend.json

# 5. Deduplicate harvested X links against live CORPUS_KNOWLEDGE.sqlite and hand off to x_link.py
python -I -X utf8 code\grok_pipeline.py https://grok.com/share/<share-id> `
  --corpus-db "C:\Users\USER\Desktop\artifacts\01_x_and_media_corpus\00_CORPUS_INDEX\CORPUS_KNOWLEDGE.sqlite" `
  --x-pipeline-script "C:\Users\USER\Desktop\4041_MechMix\01_code_library\30_LENS_research_and_capture\x_pipeline\capabilities\code\x_link.py" `
  --handoff-x
```

## Outputs

- `out\_raw\conversations.json` — normalized DAG mapping + untouched raw captures in `out\_raw\sources\`
- `out\PROMPTS\conversations\*.md` — verified user prompts only (compatible with `knowledge_recovery`)
- `out\REPLIES\conversations\*.md` — verified Grok replies only (compatible with `knowledge_recovery`)
- `out\CONVERSATIONS\*.md` — interleaved chronological transcript + captured citations
- `out\handoff\x_status_links_net_new.txt` — deduplicated `x.com/.../status/...` URLs ready for `x_link.py`
- `out\handoff\x_profile_handles.txt` — extracted handles ready for `x_profile.py`
- `out\handoff\github_repos.txt` — extracted GitHub repos ready for `repo_inspect`
- `out\handoff\link_manifest.json`, `out\adapter_manifest.json`, `out\manifest.csv`, `out\verify.log`
