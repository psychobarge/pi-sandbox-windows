# pi-sandbox-windows

[![version](https://img.shields.io/github/v/tag/psychobarge/pi-sandbox-windows?label=version)](https://github.com/psychobarge/pi-sandbox-windows/tags)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![pi companion](https://img.shields.io/badge/pi-companion-8A2BE2)](https://pi.dev)
[![Windows](https://img.shields.io/badge/Windows-Docker-2496ED)](https://www.docker.com/products/docker-desktop/)

Run the [pi](https://pi.dev) coding agent in a Docker container on Windows, as
[Pi-Bolt](https://github.com/opensec-git/Pi-Bolt) (pi compiled ahead of time to
native code: same commands, sessions and extensions, faster and lighter). The
agent sees **only the folders you allow**: not your user profile, not
`~\.ssh`, not your host `~\.pi\agent`, and never your API keys. It has limits:
see [what the sandbox does not protect](#known-limitations-what-the-sandbox-does-not-protect).

Windows / PowerShell port of
[pi-sandbox](https://github.com/psychobarge/pi-sandbox) (macOS), at the same
security level.

## Features

- **Allowed folders only** : each folder in `ALLOWED` is mounted at its real path, nothing else
- **Keys stay outside** : a proxy sidecar adds the real key, the agent only sees `proxy`
- **21 providers** : DeepSeek, Anthropic, OpenAI, Gemini, Mistral… ready with no setup
- **Credential Manager storage** : keys live in Windows Credential Manager, not in a dotfile
- **Pi-Bolt** : pi compiled to native code, download checked against a signed `SHA256SUMS`
- **Default extensions** : plan mode, ask mode, web access, llama.cpp… installed on first launch
- **Fewer tokens** : [rtk](https://github.com/rtk-ai/rtk) compresses shell output
- **Auto-updates** : each launch checks Pi-Bolt and rtk and rebuilds the image in the background
- **Persistent** : sessions, settings and extensions survive across launches

## Install

Requires [Docker Desktop](https://www.docker.com/products/docker-desktop/) and
PowerShell 5.1 (preinstalled) or 7. In Docker Desktop → *Settings → General*,
keep **"Expose daemon on tcp://localhost:2375 without TLS" off**: on, the
container could drive Docker, and so your PC.

```powershell
git clone https://github.com/psychobarge/pi-sandbox-windows; cd pi-sandbox-windows
.\install.ps1
```

The installer builds the image, asks for your API keys (stored in Windows
Credential Manager) and installs the `pi` command (cmd, PowerShell and Git
Bash). Open a new terminal, then, from any project:

```powershell
cd E:\my-project
pi
```

The first time, pi asks to add the folder to the allowed list. Answer `y`.
That's it.

## Use

### Configuration

Everything lives in `pi.config.ps1` (created from `pi.config.example.ps1`, gitignored):

```powershell
$ALLOWED = @(                 # folders the agent may see
  "E:\my-project"
)
$API_KEYS = @("DEEPSEEK_API_KEY", "OPENAI_API_KEY", "TAVILY_API_KEY")   # see "Supported keys"
```

Edit it, quit pi (`Ctrl-D`) and relaunch. Sessions, settings and extensions are
kept across launches. A folder is mounted at its real path (`E:\x` appears as
`/e/x`). The repo itself, its parents, the launchers and your PowerShell
profiles are never mounted, even if listed.

To add or change a key later, delete it then re-run the installer, which asks
for it with hidden input:

```powershell
cmdkey /delete:pi-sandbox:OPENAI_API_KEY
.\install.ps1
```

Never use `cmdkey /pass:<key>`: the key would land in your shell history.

A key set in your shell (`$env:OPENAI_API_KEY = …`) **overrides Credential
Manager** for that launch. Never store keys with `setx`: they sit in plain text
in the registry and every program you start inherits them. pi warns you if one
is still there. **Use Credential Manager to keep your keys secure.**

### Supported keys

For these keys, add the name to `$API_KEYS` (`pi.config.example.ps1` lists them
all, commented out) and re-run `.\install.ps1` to store it. Nothing else to set
up: the agent only sees the value `proxy`, and pi uses the key right away.

| Key | Provider | Used by |
|-----|----------|---------|
| `ANTHROPIC_API_KEY` | Anthropic | pi models |
| `ANT_LING_API_KEY` | Ant Ling | pi models |
| `BASETEN_API_KEY` | Baseten | pi models |
| `CEREBRAS_API_KEY` | Cerebras | pi models |
| `DEEPSEEK_API_KEY` | DeepSeek | pi models |
| `GEMINI_API_KEY` | Google Gemini | pi models |
| `GROQ_API_KEY` | Groq | pi models |
| `HF_TOKEN` | Hugging Face | pi models |
| `KIMI_API_KEY` | Kimi Coding | pi models |
| `META_API_KEY` | Meta | pi models |
| `MINIMAX_API_KEY` | MiniMax (global) | pi models |
| `MISTRAL_API_KEY` | Mistral | pi models |
| `MOONSHOT_API_KEY` | Moonshot AI (global, not `moonshotai-cn`) | pi models |
| `NVIDIA_API_KEY` | NVIDIA | pi models |
| `OPENAI_API_KEY` | OpenAI | pi models |
| `QWEN_TOKEN_PLAN_API_KEY` | Qwen Token Plan (international) | pi models |
| `TAVILY_API_KEY` | Tavily | web search (pi-web-access) |
| `TOGETHER_API_KEY` | Together AI | pi models |
| `XAI_API_KEY` | xAI | pi models |
| `XIAOMI_API_KEY` | Xiaomi MiMo | pi models |
| `ZAI_API_KEY` | Z.ai | pi models |

OpenRouter, Fireworks, OpenCode and the cloud providers (Bedrock, Vertex,
Azure, Cloudflare) are not proxied yet. Any other key in `$API_KEYS` is passed
to the agent as a plain env var, readable by it (pi warns you at launch).

## Extensions

Installed on first launch (`config/settings.json`):

| Extension | What it does |
|---|---|
| [@narumitw/pi-plan-mode](https://www.npmjs.com/package/@narumitw/pi-plan-mode) | Plan mode: the agent plans before it edits |
| [pi-ask-mode](https://www.npmjs.com/package/pi-ask-mode) | Ask mode: questions without edits |
| [pi-web-access](https://www.npmjs.com/package/pi-web-access) | Web search and page fetching |
| [@dietrichgebert/ponytail](https://www.npmjs.com/package/@dietrichgebert/ponytail) | Smallest-change coding mode |
| [pi-llama-cpp](https://pi.dev/packages/pi-llama-cpp) | Reaches a llama.cpp server on Windows at `http://host.docker.internal:8083` (`llamaServerUrl`) |
| rtk hook | Compresses shell output (installed by `install.ps1`) |

With the DeepSeek opt-in of `install.ps1`, also
[pi-deepseek-peak](https://github.com/psychobarge/pi-deepseek-peak).

An existing `pi-agent-home` volume keeps its settings: a default added later
is not installed there, run `!pi install npm:<package>` for it.

To add your own, from inside a pi session, then reload:

```
!pi install npm:@author/package
/reload
```

Extensions run with the agent's permissions: only install what you trust.
Pi-Bolt interprets extensions (no JIT): light ones don't notice, heavy ones
(search, parsing) run slower than on stock pi.

## Updates

Automatic. Each launch checks for new Pi-Bolt and rtk releases and rebuilds
the image in the background; relaunch to use it. To update right away:

```powershell
.\update-pi-sandbox.ps1
```

Inside pi, `!pi-bolt update --extensions` updates your extensions (kept in the
volume). Plain `pi-bolt update` updates Pi-Bolt itself and is lost on exit (the
container is thrown away): leave that to the rebuild.

### Coming from stock pi

Nothing to do: the first launch sees an image without Pi-Bolt as out of date
and rebuilds it in the background; relaunch once it is done. The
`pi-agent-home` volume (settings, sessions, extensions) is used as is. To check
the install from inside pi: `!pi-bolt doctor`.

## How it works

- **Isolation** — only the folders in `ALLOWED` are mounted, at their real path.
  pi's data lives in Docker volumes, never in your host `~\.pi`.
- **Keys stay outside** — the container only sees the value `proxy`. A small
  sidecar ([`proxy/keyproxy.mjs`](proxy/keyproxy.mjs)) adds the real key to
  requests sent to the [supported providers](#supported-keys). The agent can
  use a key but not read it.
- **Verified downloads** — the Pi-Bolt tarball is checked against the
  release's `SHA256SUMS`, itself checked against its Ed25519 signature (key
  pinned in `Dockerfile.pi`); rtk against pinned SHA-256 hashes.
- **Fewer tokens** — [rtk](https://github.com/rtk-ai/rtk) compresses the output
  of shell commands.

WSL is not used directly: only Docker Desktop runs its engine there.

## Known limitations: what the sandbox does not protect

Plain pi has every one of these limits, and more: there the agent sees your
whole PC and reads your keys. This list is what is left once it runs here.

| | Limitation | What to do |
|---|---|---|
| 🔴 | **Written files can run on your PC**: git hooks, `core.fsmonitor` in `.git/config` (run by the `git status` of a posh-git / oh-my-posh prompt as soon as you `cd` into the folder), `.vscode/tasks.json`, npm scripts, `.ps1` / `.bat`… | Review the agent's changes before running anything |
| 🔴 | **`/login` in pi** saves the key where the agent can read it | Never use `/login`: store keys in Credential Manager |
| 🟠 | **Files in allowed folders** are readable: `.env`, tokens, credentials | Keep secrets out of them |
| 🟠 | **Keys can be spent.** The agent could call any proxied provider, whatever model you picked: with a DeepSeek and an OpenAI key, a session on a DeepSeek model can still call the OpenAI API. **This is true of pi without the sandbox too** (there it can even read the keys) | Keep only the keys you use and set a spending cap on each |
| 🟠 | **Credential Manager is not a vault**: unlike the macOS Keychain, any program running under your account can read a generic credential | Don't run untrusted programs under your account |
| 🟠 | **Host services** stay reachable through `host.docker.internal` (llama.cpp, but also any other local server) | Don't leave an unauthenticated service listening on the host |
| 🟠 | **pi's config persists and the agent can rewrite it.** The `pi-agent-home` volume (`settings.json`, `extensions/`…) survives across sessions. A compromised agent (prompt injection) can leave an extension or a config entry there that runs again in every later session, with access to your allowed folders. It never gets the real keys or leaves the container | If in doubt: `docker volume rm pi-agent-home` then `.\install.ps1` (this also deletes your sessions and installed extensions) |
| 🟢 | **Pi-Bolt is a third-party build** of pi (by OpenSec), not the official package. The signature proves the binary is OpenSec's release, not that it does only what pi does | It runs inside the sandbox and never sees your keys |
| 🟢 | **Keys without a proxy route** (not in [supported keys](#supported-keys)) are passed to the agent as plain env vars | pi warns you at launch: prefer a supported key |

🔴 your action is needed · 🟠 keep in mind · 🟢 low risk or opt-in

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `failed to connect to the docker API` | Start Docker Desktop |
| `⚠ folder not found` | Fix the path in `ALLOWED` |
| `⚠ skipping …` | The folder is the repo, a parent of it, or a profile folder: pick a project folder |
| pi doesn't see a folder | Add it to `ALLOWED`, then relaunch |
| Provider not authenticated | `cmdkey /list` should show `pi-sandbox:<KEY>` |
| `pi` not recognized | Open a new terminal, or re-run `.\install.ps1` |
| `pi-bolt: command not found` inside pi | The image predates Pi-Bolt: run `.\update-pi-sandbox.ps1`, then relaunch |
| An extension is slow to load | Pi-Bolt interprets extensions: `!pi-bolt doctor` shows each one's load time |

## Develop

```powershell
Invoke-Pester .\tests                  # host-side checks: no Docker, no network (Pester 5+)
node .\proxy\keyproxy.mjs --selftest   # keyproxy routes and config/models.json
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## My other pi extensions & tools

| Extension/tool | What it does | Install |
|---|---|---|
| [pi-sandbox](https://github.com/psychobarge/pi-sandbox) | The macOS version: runs pi in a Docker container that sees only the folders you allow | `git clone` + `./install.sh` |
| [pi-spec-mode](https://github.com/psychobarge/pi-spec-mode) | Writes feature specs with the agent and keeps them true to the code | `pi install npm:pi-spec-mode` |
| [pi-memory-forge](https://github.com/psychobarge/pi-memory-forge) | Gives the agent a per-project memory across sessions | `pi install npm:pi-memory-forge@beta` |
| [pi-deepseek-peak](https://github.com/psychobarge/pi-deepseek-peak) | Shows DeepSeek peak-hour status and corrects session prices | `pi install npm:pi-deepseek-peak` |
| [pi-deepseek-vision](https://github.com/psychobarge/pi-deepseek-vision) | Gives DeepSeek vision through a local or remote vision LLM | `pi install npm:pi-deepseek-vision` |
| [pi-sessions](https://github.com/psychobarge/pi-sessions) | Terminal UI for browsing, previewing, resuming and managing Pi sessions | `pipx install pi-sessions-tui` |

## License

MIT
