# HiMem — ChatGPT Action

Persistent memory for ChatGPT via GPT Actions.

## Setup — Custom GPT

1. Get your API key at [himem.ai](https://himem.ai)
2. Go to [chat.openai.com](https://chat.openai.com) → Explore GPTs → Create
3. In the GPT editor → Configure → Add Action
4. Import from URL: `https://chatgpt.himem.ai/openapi.json`
5. Set authentication: **API Key** → **Bearer** → paste your `hm_live_...` key
6. Save and publish

## Endpoints

All tool calls go to `https://chatgpt.himem.ai/mcp/{toolname}`:

| Tool | Endpoint |
|---|---|
| load_context | POST /mcp/load_context |
| save_context | POST /mcp/save_context |
| remember | POST /mcp/remember |
| recall | POST /mcp/recall |
| search | POST /mcp/search |
| get_threads | POST /mcp/get_threads |
| status | POST /mcp/status |

## Live endpoints

- Plugin manifest: `https://chatgpt.himem.ai/.well-known/ai-plugin.json`
- OpenAPI spec: `https://chatgpt.himem.ai/openapi.json`
