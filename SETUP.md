# Setup Guide — macOS and Windows

`claude_proxy` sits between the Claude Code CLI and an Anthropic-compatible API. It forwards every
request unchanged, and writes each request/response pair to `reports/` so you can read the
conversation back later in the trace viewer.

This guide covers installing and running it on **macOS** and on **Windows**. For an overview of the
code itself, see [README.md](README.md).

---

## 1. Prerequisites

| Tool | Why it is needed | Check |
| --- | --- | --- |
| [`uv`](https://docs.astral.sh/uv/) | Supplies FastAPI / httpx / uvicorn per run. No virtualenv, no lockfile. | `uv --version` |
| Claude Code CLI | The client whose traffic you are capturing. | `claude --version` |
| `python3` | Runs the trace viewer (standard library only). | `python3 --version` |
| `curl` | The launcher health-checks the proxy with it. | `curl --version` |

There is nothing to `pip install` and no virtual environment to create — `uv run --with ...` resolves
dependencies on each start.

---

## 2. Create your `.env`

`.env` is **not** in the repository (it is gitignored) and nothing will start without it. Create it in
the project root. What you put in it depends on which upstream you want to record.

### Option A — a third-party Anthropic-compatible API (GLM, vLLM, …)

```bash
ANTHROPIC_BASE_URL=https://open.bigmodel.cn/api/anthropic
API_KEY=<your upstream key>
MODEL=glm-5.2
```

`ANTHROPIC_BASE_URL` here means the **upstream**, not the proxy. The launcher rewrites the variable to
point the CLI at the local proxy before starting it.

### Option B — the official Anthropic API with your Claude subscription

```bash
ANTHROPIC_BASE_URL=https://api.anthropic.com
```

> **Leave `API_KEY` unset.** If it is present, `run_claude.sh` exports it as `ANTHROPIC_API_KEY` and
> `ANTHROPIC_AUTH_TOKEN`, which overrides your subscription (OAuth) login and the upstream replies
> `401 invalid x-api-key`. With `API_KEY` absent, your existing credentials pass through untouched.

Any variable can also be supplied on the command line instead of in `.env`:

```bash
CLAUDE_PROXY_UPSTREAM=https://api.anthropic.com bash run_proxy.sh
```

---

## 3. macOS

### Install

```bash
brew install uv          # or: curl -LsSf https://astral.sh/uv/install.sh | sh
git clone https://github.com/sast-summer-training-2026/Harness.git
cd Harness
```

Then create `.env` as described above.

### Run

```bash
bash run_claude.sh
```

This health-checks the proxy, starts it if it is not already running, points `ANTHROPIC_BASE_URL` at
`http://127.0.0.1:30012`, and hands over to the `claude` CLI. Arguments are passed straight through,
so `bash run_claude.sh -p "hello"` works too.

To run the proxy on its own — useful when you want it to outlive a single CLI session:

```bash
bash run_proxy.sh        # foreground; Ctrl-C to stop
```

`run_claude.sh` reuses an already-running proxy and leaves it alive when it exits. It only shuts the
proxy down if it started it.

### Notes for macOS

- The stock `/bin/bash` is 3.2. The scripts are written for it — you do not need a newer bash.
- `setsid` does not exist on macOS. The launcher detects this and uses shell job control instead, so
  no action is needed on your side.
- Nothing has to run as root, and no ports below 1024 are used.

---

## 4. Windows

### Recommended: WSL2

The launchers are bash scripts, so the supported path on Windows is WSL2. Install everything **inside**
the WSL distribution, not on the Windows side:

```bash
# in your WSL terminal
curl -LsSf https://astral.sh/uv/install.sh | sh
git clone https://github.com/sast-summer-training-2026/Harness.git
cd Harness
```

Create `.env`, then run exactly as on macOS:

```bash
bash run_claude.sh
```

Two things that commonly go wrong:

- **`claude` must be installed inside WSL.** A Claude Code installed on the Windows side is not on the
  WSL `PATH`, and the launcher stops with `claude command not found in PATH.`
- **Clone into the Linux filesystem** (`~/Harness`), not `/mnt/c/...`. Running from the Windows mount
  is significantly slower and can produce odd file-permission behaviour.

Browse the trace viewer from Windows at `http://127.0.0.1:30013` — WSL2 forwards localhost
automatically.

### Native Windows (PowerShell), without the shell scripts

If you would rather not use WSL, run the same two Python programs directly. You lose the launcher
conveniences (health check, auto-start, cleanup) but the proxy itself is platform-independent.

Start the proxy:

```powershell
uv run --with fastapi --with httpx --with uvicorn `
  python claude_proxy.py `
  --host 127.0.0.1 `
  --port 30012 `
  --upstream https://api.anthropic.com `
  --direct `
  --report
```

Then, in a second terminal, point the CLI at it:

```powershell
$env:ANTHROPIC_BASE_URL = "http://127.0.0.1:30012"
claude
```

And the trace viewer, in a third:

```powershell
python trace_viewer/server.py --host 127.0.0.1 --port 30013 --reports reports
```

Note that `claude_proxy.py`'s own default `--host` is `10.200.0.1`, which is a WSL bridge address —
always pass `--host 127.0.0.1` explicitly when running natively.

---

## 5. Verify it actually works

Three checks, in order. "It started" is not "it works".

```bash
# 1. the proxy is alive
curl -s http://127.0.0.1:30012/healthz
# {"status":"ok","upstream":"...","mode":"direct","report_dir":"..."}

# 2. a real exchange is captured — run any prompt, then look for a new session directory
bash run_claude.sh -p "say hello"
ls -t reports/ | head -3        # newest first; the top entry should be the run you just made

# 3. read it back
bash trace_viewer/run_trace_viewer.sh   # then open http://127.0.0.1:30013
```

A captured trace looks like this, with credentials removed before anything touches the disk:

```jsonc
{
  "forwarded_request": { "method": "POST", "url": "...", "headers": { "authorization": "<redacted>" }, "body": {} },
  "response":          { "status_code": 200, "headers": {}, "body": {} }
}
```

---

## 6. Reading the captured traces

### What gets recorded

Only requests that actually pass through the proxy. `ANTHROPIC_BASE_URL` is read once, when the CLI
starts, which has three consequences worth knowing before you go looking for a missing session:

- A session started with `run_claude.sh`, or with the variable set explicitly, is captured.
- A plain `claude` talks to the upstream directly and leaves no trace.
- **A session that is already running cannot be captured.** Setting the variable afterwards does
  nothing — close that terminal and open a new one.

To capture sessions without going through `run_claude.sh`, keep the proxy up on its own and point new
terminals at it:

```bash
bash run_proxy.sh                                  # terminal 1 — stays up
ANTHROPIC_BASE_URL=http://127.0.0.1:30012 claude   # terminals 2, 3, … — each captured separately
```

One proxy serves any number of CLI sessions; each is filed under its own session id. This is also the
more robust arrangement, because `run_claude.sh` shuts down a proxy it started as soon as its own CLI
exits — which will strand any other session that was relying on it.

### Browsing them

Every exchange lands in `reports/<session-id>/<seq>.json` while you work. To browse them, start the
viewer from the project root in its own terminal:

```bash
cd /path/to/Harness              # wherever you cloned it
bash trace_viewer/run_trace_viewer.sh
# then open http://127.0.0.1:30013
```

It serves a session list, a conversation view, and a separate sub-agent view. `reports/` is re-scanned
on each request, so you can leave the viewer running while a Claude Code session continues in another
terminal and just refresh. Stop it with Ctrl-C.

To use a different port or read traces from somewhere else:

```bash
TRACE_VIEWER_PORT=30113 TRACE_VIEWER_REPORTS=/path/to/other/reports \
  bash trace_viewer/run_trace_viewer.sh
```

Individual traces can exceed 100 KB, which is awkward in an editor. Pull out single fields instead:

```bash
jq -c '.response.body.usage' reports/<session-id>/1.json
jq -r '[.response.body.content[]? | select(.type=="text") | .text] | join("")' reports/<session-id>/1.json
```

---

## 7. Ports and environment variables

| Service | Default address | Override with |
| --- | --- | --- |
| Proxy | `127.0.0.1:30012` | `CLAUDE_PROXY_HOST`, `CLAUDE_PROXY_PORT` |
| Trace viewer | `127.0.0.1:30013` | `TRACE_VIEWER_HOST`, `TRACE_VIEWER_PORT` |
| Upstream | from `.env` | `CLAUDE_PROXY_UPSTREAM` |

Also available: `CLAUDE_PROXY_URL`, `CLAUDE_PROXY_LOG_LEVEL`, `CLAUDE_PROXY_LOG`,
`CLAUDE_PROXY_ENV_FILE`, `TRACE_VIEWER_REPORTS`, `UV_BIN`.

---

## 8. Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `Missing upstream URL` (exit 2) | No `.env`, or no upstream in it | Create `.env` with `ANTHROPIC_BASE_URL`, or pass `CLAUDE_PROXY_UPSTREAM=` |
| `uv is required...` (exit 127) | `uv` not on `PATH` | Install `uv`, or set `UV_BIN=/full/path/to/uv` |
| `claude command not found in PATH.` (exit 127) | On WSL, the CLI is installed on the Windows side | Install Claude Code inside WSL |
| `setsid: command not found` on macOS | Older checkout, before macOS support | Update to a revision that includes the job-control fallback |
| `401 invalid x-api-key` against `api.anthropic.com` | `API_KEY` in `.env` overrode your subscription login | Remove `API_KEY` from `.env` |
| `Proxy did not become healthy` | Port 30012 already taken | `CLAUDE_PROXY_PORT=30112 bash run_claude.sh` |
| Traces land in `reports/unknown-session/` | The request carried no session-id header | Expected for `curl` tests and the CLI's startup probe; real traffic is grouped by session |
| Your session never appears in the viewer | The CLI was started without `ANTHROPIC_BASE_URL` pointing at the proxy | Open a **new** terminal — see section 6. Confirm with `ls -t reports/ \| head -3` |
| `Unable to connect to API (ConnectionRefused)` | The proxy is not running | `curl -s http://127.0.0.1:30012/healthz`, then `bash run_proxy.sh` |
| The proxy dies when you quit the CLI | `run_claude.sh` stops the proxy it started | Start it separately with `bash run_proxy.sh` so it outlives any one session |
| A trace shows `429 rate_limit_error` | An upstream usage limit, not a proxy fault | Reproduce against the upstream directly with `curl` to confirm |

---

## 9. Known limitations

- **Sessions already running cannot be captured.** The proxy is only in the path if the CLI was
  started with `ANTHROPIC_BASE_URL` pointing at it. See section 6.
- **`reports/` grows without bound.** Request bodies are stored verbatim; only auth headers are
  redacted. Read a trace before sharing it.
- **The repository ships with sample traces** under `reports/`, committed by the maintainer. They
  appear in the viewer alongside your own, which is expected — sort by time to find yours.

---

## 10. Security

- `.env` holds a real API key. It is gitignored — keep it that way, and never `git add -f` it.
- Captured traces contain everything in the conversation: file contents the model read, your source
  code, and any secret that appeared in a tool result.
- If a key is ever committed, rotate it upstream first. Rewriting git history is the second step, not
  the fix.

---

Verified on macOS 15 (Apple silicon, bash 3.2, Python 3.13, uv 0.9). The Windows instructions follow
the same code paths; please open an issue if your environment behaves differently.
