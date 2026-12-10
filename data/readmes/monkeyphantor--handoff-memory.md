# Handoff Memory

![Handoff Memory: one memory chip handing a spark off to another](assets/handoff-memory-banner.svg)

**Seamless Multi-Agent Collaboration with Shared Memory**

> **Handoff Memory** enables multi-agent AI workflows by providing a **shared SQLite-backed memory store** for autonomous agents to coordinate, checkpoint state, and hand off work seamlessly across different AI backends.

## Overview

**Handoff Memory** is a sophisticated **ACP (Agent Client Protocol) JSON-RPC proxy** that multiplexes a single virtual session across an ordered chain of ACP servers. It automatically handles:

- 🔄 **Multi-Backend Orchestration**: Switch between different AI agents and models seamlessly
- 💾 **Shared Agent Memory**: SQLite-based persistent memory store (`agent-memory` MCP)
- 🤝 **Intelligent Handoff**: Automatic failover and on-demand agent switching based on context usage
- 📊 **Unified Model Picker**: Browse and select models from all discovered backends
- ⏱️ **Token/Context Tracking**: Monitor token usage across the entire session
- 🔌 **Registry Discovery**: Auto-discovers ACP servers from Zed's configuration and package registry

Perfect for:
- Building complex multi-step AI-assisted workflows
- Failing over gracefully when one agent hits its context limit
- Coordinating handoffs between specialized AI tools
- Maintaining persistent agent state across backend switches

## Features

✨ **Core Capabilities**
- Transparently multiplexes multiple ACP backends into a single virtual session
- Auto-discovers custom and registry ACP servers from Zed's `settings.json` and `external_agents/registry/`
- Aggregates models from all backends into Zed's unified model picker
- Automatic session state preservation across proxy restarts (no virtual ID leakage)
- Seamless `/handoff` and `/status` commands for live diagnostics

🔧 **Intelligent Session Management**
- Monitors token/context usage and auto-triggers failover at configurable thresholds
- Receives native `usage_update` notifications from backends
- Falls back to character-based token estimation for silent backends
- Properly handles `session/cancel` and `$/cancel_request` during active turns
- Injects Homebrew, Zed-managed Node, and user bin directories into child process PATH

📋 **Shared Agent Memory Protocol**
- Automatic `AGENTS.md` generation with structured checkpoint protocol
- Supports `get_handoff_context`, `upsert_task`, and `log_dead_end` operations
- Enables agents to record architectural decisions and avoid repeating failed hypotheses
- Integrates with agent-memory MCP for persistent distributed state

## Installation

### Prerequisites

- Python 3.10+
- [Zed](https://zed.dev) text editor
- One or more ACP-compatible backends (Claude, Gemini, GitHub Copilot, etc.)

### Quick Start

1. **Clone the repository:**
   ```bash
   git clone https://github.com/yourusername/handoff-memory.git
   cd handoff-memory
   ```

2. **Install in Zed's ACP servers:**
   
   Add to your Zed `settings.json` (`~/.config/zed/settings.json` on macOS/Linux):
   ```jsonc
   {
     "agent_servers": {
       "handoff": {
         "command": "/path/to/handoff-memory/acp_handoff_proxy.py",
         "type": "stdio"
       }
     }
   }
   ```

3. **Configure backend ACP servers:**
   
   Also in `settings.json`, add your preferred ACP backends:
   ```jsonc
   {
     "agent_servers": {
       "claude": {
         "command": "acp",
         "args": ["claude"]
       },
       "gemini": {
         "command": "gemini",
         "args": ["--acp"]
       }
     }
   }
   ```

4. **Restart Zed** and select the "handoff" agent from the model picker.

## Usage

### Basic Commands

#### `/status`
Displays the current active backend, token usage, and all available backends/models:
```
/status
```

**Output:**
```
### ACP Handoff Proxy Status
- **Active backend:** `claude` (model: `claude-3-5-sonnet-20241022`)
- **Context usage:** 4,850 / 200,000 tokens (2.4%, native; threshold: 80%)

#### Discovered ACP Backends
- `claude`: `acp claude` — 3 model(s) loaded
- `gemini`: `gemini --acp` **(active)** — 2 model(s) loaded
```

#### `/handoff [backend-name] [optional-note]`
Checkpoint current state and switch to the next (or named) backend:
```
/handoff gemini Continuing with Gemini's reasoning capabilities
```

### Model Selection

Click the model selector dropdown to see all available models across all backends:
- `[claude] Claude 3.5 Sonnet`
- `[gemini] Gemini 2.0 Flash`
- `[claude] Claude 3 Opus`

Selecting a model from a different backend automatically switches to that backend.

### Environment Variables

Control proxy behavior with these environment variables:

```bash
# Handoff threshold (default 0.80 = 80% context used)
export ACP_HANDOFF_THRESHOLD=0.75

# Backend initialization timeout (seconds)
export ACP_INIT_TIMEOUT=45

# Probe timeout for discovering secondary backend models (seconds)
export ACP_PROBE_TIMEOUT=20

# Checkpoint timeout when handing off (seconds)
export ACP_CHECKPOINT_TIMEOUT=60

# Token estimation: characters per token (default 4.0)
export ACP_CHARS_PER_TOKEN=4.0

# Estimated max tokens for backends without native usage_update (default 128000)
export ACP_ESTIMATED_MAX_TOKENS=200000

# Baseline tokens to subtract from estimates (default 4000)
export ACP_BASELINE_TOKENS=4000

# Emit estimated usage updates to client (default "1")
export ACP_EMIT_ESTIMATED_USAGE=1

# Auto-create AGENTS.md with Shared Agent Memory Protocol (default "1")
export ACP_AUTO_INIT_AGENTS_MD=1

# Max stdio line size in bytes (default 16MB)
export ACP_STDIO_LIMIT=16777216

# Enable debug logging to stderr (default "0")
export ACP_DEBUG=1

# Backend discovery and ordering
export ACP_BACKEND_ORDER=claude,gemini,copilot
export ACP_EXCLUDE_BACKENDS=legacy-agent
export ACP_BACKEND_MAX_TOKENS='{"claude": 200000, "gemini": 1000000}'

# Manual backend configuration (JSON)
export ACP_BACKENDS='[
  {
    "name": "claude",
    "cmd": ["acp", "claude"],
    "max_tokens": 200000,
    "env": {"ANTHROPIC_API_KEY": "..."}
  }
]'
```

## Architecture

### Session Lifecycle

1. **Client initiates** `session/new` request
2. **Proxy spawns** primary backend and opens virtual session
3. **Proxy probes** secondary backends in parallel (non-blocking) to populate model catalog
4. **Client selects** model → proxy switches backends if needed
5. **Agent sends** prompt → proxy forwards to active backend
6. **Proxy monitors** token usage, triggers handoff if threshold reached
7. **Handoff checkpoint** saves state to `agent-memory` MCP
8. **Next agent hydrates** using `get_handoff_context` before resuming

### Virtual vs. Backend Session IDs

- **Virtual ID** (`v-...`): Persistent across all proxy restarts; visible to Zed
- **Backend ID**: Changes on each backend switch; never leaked to client
- **Mapping**: Proxy maintains a 1:N mapping for session handoff

### Token Usage Tracking

| Source | Method | Priority |
|--------|--------|----------|
| Backend `usage_update` | Native | 1 (highest) |
| Character estimation | Fallback | 2 |
| Handoff threshold | Automatic | Triggers switch |

## Shared Agent Memory Protocol

The proxy automatically injects the **Shared Agent Memory Protocol** into `<workspace>/AGENTS.md` on first `session/new`:

```markdown
## Shared Agent Memory Protocol (`agent-memory` MCP)

Multiple ACP agents share an SQLite memory store via `agent-memory`. Execute these tool calls automatically without waiting for confirmation:

1. **Hydrate on Start:** Before reading files or editing code in a fresh session, call `get_handoff_context` and run `git status` + `git diff --stat`. Use `search_memory` to look up past decisions or dead ends for specific subsystems.

2. **Log Dead Ends Immediately (`log_dead_end`):** Whenever a fix, command, or hypothesis fails, call `log_dead_end` before trying another approach. Include `hypothesis`, `failure_reason`, `files_involved`, and your `agent_name`. Never repeat an entry in Ruled-Out Hypotheses.

3. **Record Architectural Decisions (`log_decision`):** Whenever you choose a library, schema, protocol, or non-obvious design trade-off, call `log_decision` with `topic`, `decision`, and `rationale` so subsequent agents do not reverse or re-debate it.

4. **Checkpoint State (`upsert_task`):** Call `upsert_task` automatically whenever a subtask passes verification, you create a Git commit, hit a blocker, fail 3 debugging attempts, or receive a handoff/checkpoint.

5. **Handoff Precision:** Always set `agent_name` to your model/server name. Record exact `file:line` references in `stopping_point`, passing commands in `verified_files`, and ordered actions in `next_steps`.
```

## Configuration Examples

### Multi-Provider Setup (Claude + Gemini + Copilot)

```jsonc
{
  "agent_servers": {
    "handoff": {
      "command": "/path/to/acp_handoff_proxy.py"
    },
    "claude": {
      "command": "acp",
      "args": ["claude"]
    },
    "gemini": {
      "command": "gemini",
      "args": ["--acp"]
    },
    "copilot": {
      "command": "copilot",
      "args": ["--acp"]
    }
  }
}
```

### Prioritized Backend Order

```bash
export ACP_BACKEND_ORDER=claude,gemini,copilot
```

This ensures Claude is tried first, then Gemini, then Copilot for failover.

### Custom Backend with Environment Variables

```jsonc
{
  "agent_servers": {
    "my-agent": {
      "command": "my-custom-acp",
      "env": {
        "MY_API_KEY": "sk-...",
        "MY_MODEL": "latest"
      }
    }
  }
}
```

## Troubleshooting

### "No usable ACP backends discovered"

**Cause**: No backends configured in Zed's `settings.json` or `external_agents/registry/`.

**Solution**:
```bash
# Check Zed settings
cat ~/.config/zed/settings.json | grep -A 10 agent_servers

# Check registry
ls -la ~/.local/share/zed/external_agents/registry/
```

### "Failed to initialize backend"

**Cause**: Backend not installed or not in PATH.

**Solution**:
```bash
# Ensure backend is installed
which acp
which gemini

# Or verify full path in settings.json
```

### High token usage detected

**Cause**: Active agent approaching context limit.

**Action**: Either:
- Manually switch via `/handoff backend-name`
- Let proxy auto-switch at 80% threshold (configurable)
- Reduce `ACP_HANDOFF_THRESHOLD` for earlier switching

### Enable Debug Logging

```bash
export ACP_DEBUG=1
zed  # Logs will appear in Zed's debug console
```

## Development

### Project Structure

```
handoff-memory/
├── acp_handoff_proxy.py    # Main proxy implementation
├── AGENTS.md               # Shared Agent Memory Protocol docs
├── README.md               # This file
├── LICENSE                 # MIT License
└── skills/                 # Optional Zed skill integrations
    └── system/
        └── run-workflow/
            └── SKILL.md
```

### Running Tests

```bash
python -m pytest tests/  # (Future: test suite to be added)
```

### Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Make your changes and add tests
4. Commit with clear messages
5. Push to your fork and submit a Pull Request

### Code Style

- Python 3.10+ type hints required
- Black code formatting
- Docstrings for all public functions

## Performance Tips

- **Use native `usage_update`** if your backend supports it (more accurate than character estimation)
- **Monitor context usage** via `/status` command
- **Tune token thresholds** based on your typical task complexity
- **Use `/handoff` proactively** rather than waiting for auto-trigger at 80%

## Related Projects

- [Agent Client Protocol (ACP)](https://docs.zed.dev/docs/guides/configuring-language-servers)
- [Zed Editor](https://zed.dev)
- [Claude AI](https://claude.ai)
- [Google Gemini](https://gemini.google.com)

## License

MIT License – see [LICENSE](LICENSE) file for details

## Acknowledgments

Built for the Zed editor ecosystem and inspired by multi-agent collaboration patterns in modern AI workflows.

---

**Questions or Issues?** [Open an issue](https://github.com/monkeyphantor/handoff-memory/issues) on GitHub.

**Want to contribute?** Check out our [Contributing Guidelines](CONTRIBUTING.md) (coming soon).

**Latest Release:** [v0.0.1](https://github.com/monkeyphantor/handoff-memory/releases/tag/v0.0.1)
