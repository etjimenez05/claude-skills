# How to Use Claude Code for Free

Based on the open-source [free-claude-code](https://github.com/Alishahryar1/free-claude-code) project (AGPL-3.0).

**What it does:** runs a local proxy that sends Claude Code's requests to free models (NVIDIA NIM, DeepSeek, Kimi, OpenRouter, or a local Ollama model) instead of Anthropic's. You keep the Claude Code interface; the model behind it is a free one, so expect it to be less capable than Claude.

## You need

- A terminal (Mac/Linux) or PowerShell (Windows)
- About 5 minutes

## Step 1: Install

Mac / Linux:
```bash
curl -fsSL "https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/scripts/install.sh" | sh
```

Windows (PowerShell):
```powershell
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/scripts/install.ps1")))
```

This installs the Claude Code CLI, Python, `uv`, and the proxy (`fcc-server`, `fcc-claude`).

## Step 2: Start the proxy

- **Linux:** run `fcc-server` and keep that terminal open.
- **Mac:** open **Free Claude Code** from your desktop or Applications folder.
- **Windows:** open **Free Claude Code** from the Start menu or desktop.

The Admin UI opens automatically. If it doesn't, open the link printed in the server log.

## Step 3: Get a free API key (NVIDIA NIM)

1. Go to [build.nvidia.com/settings/api-keys](https://build.nvidia.com/settings/api-keys).
2. Sign up or log in (free).
3. Click **Generate Key** and copy it.

## Step 4: Configure the Admin UI

1. Paste your key into the `NVIDIA_NIM_API_KEY` field.
2. Keep the default model or pick another.
3. Click **Validate**, then **Apply**.

## Step 5: Run Claude Code

In a new terminal tab:
```bash
fcc-claude
```

Done. Claude Code is now running on a free model.

## Optional: VS Code

In the Claude Code VS Code extension, open `settings.json` and add:
```json
"claudeCode.environmentVariables": [
  { "name": "ANTHROPIC_BASE_URL", "value": "http://localhost:8082" },
  { "name": "ANTHROPIC_AUTH_TOKEN", "value": "freecc" },
  { "name": "CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY", "value": "1" },
  { "name": "CLAUDE_CODE_AUTO_COMPACT_WINDOW", "value": "190000" }
]
```
Then reload the extension.

## Other free providers

Swap the model in the Admin UI:

| Provider | Get a key | Example model |
|---|---|---|
| OpenRouter | [openrouter.ai/keys](https://openrouter.ai/keys) | `open_router/deepseek/deepseek-r1-0528:free` |
| DeepSeek | [platform.deepseek.com](https://platform.deepseek.com/api_keys) | `deepseek/deepseek-chat` |
| Kimi | [platform.moonshot.ai](https://platform.moonshot.ai/console/api-keys) | `kimi/kimi-k2.5` |
| Ollama (local, no key) | [ollama.com](https://ollama.com/) | `ollama/llama3.1` |

OpenRouter and Ollama both have free options with no credit card. Model names change often; check the [project README](https://github.com/Alishahryar1/free-claude-code) for current ones.

## Recap

```
1. Run the install command
2. Start the proxy (fcc-server or the Free Claude Code app)
3. Get a free NVIDIA NIM key
4. Paste it in the Admin UI → Validate → Apply
5. fcc-claude
```

---

Made by [@et_jimenez](https://instagram.com/et_jimenez). More guides: [back to the full list](../README.md).
