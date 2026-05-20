# CipherShell: AI-Native Terminal Operating Environment

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://Gokul-S-2509.github.io)

**CipherShell is not a code editor. It is an operating environment for the terminal that reimagines how developers interact with artificial intelligence. Built entirely in Rust, this 20MB native binary transforms any terminal session into a collaborative workspace where you and an AI agent share control of the terminal, filesystem, and execution flow.**

Unlike traditional coding assistants that operate inside a web browser or IDE plugin, CipherShell embeds itself directly into your shell session, giving the AI agent first-class citizenship alongside your own commands. It works with any Large Language Model accessible via OpenRouter, OpenAI, Anthropic, or Ollama, supporting over 20 terminal themes and providing a unified interface for both human and machine interaction.

---

## What Makes CipherShell Different

Traditional AI coding tools are visitors in your environment. They read your code, suggest changes, but never truly participate in the execution. CipherShell inverts this relationship. The AI agent operates as a true collaborator with its own terminal session, its own toolset, and the ability to execute commands, read outputs, and iterate in real-time alongside you.

Think of it as a pair programming partner that lives inside your terminal, uses your tools, and learns from your system's actual behavior rather than static code dumps.

---

## System Architecture

```mermaid
graph TB
    A[User Terminal] --> B[CipherShell Daemon]
    B --> C[Session Manager]
    C --> D[Human Command Pipeline]
    C --> E[Agent Command Pipeline]
    D --> F[Shared Filesystem]
    E --> F
    F --> G[Execution Engine]
    G --> H[Stdout/Stderr Stream]
    H --> I[Parser & Analyzer]
    I --> J[Context Builder]
    J --> K[LLM Router]
    K --> L[OpenRouter]
    K --> M[OpenAI]
    K --> N[Anthropic]
    K --> O[Ollama]
    L --> P[Response Processor]
    M --> P
    N --> P
    O --> P
    P --> Q[Action Executor]
    Q --> R[Agent Terminal]
    R --> C
    P --> S[Human-Facing Suggestions]
    S --> A
```

The architecture follows a bi-directional command flow where human and agent commands converge at the execution engine, while context flows continuously from execution results to the LLM router, enabling the agent to understand the full state of your session.

---

## Core Feature Matrix

### Agent Capabilities

| Feature | Description | Status |
|---------|-------------|--------|
| Terminal Manipulation | AI can execute any command in its own isolated terminal | Stable |
| Tool Calling | 12 built-in tools including file read, write, search, git operations | Stable |
| Session Memory | Agent maintains context across multiple command executions | Stable |
| Error Learning | Agent analyzes stderr and adjusts its approach automatically | Beta |
| Multi-Turn Debugging | Conversational debugging where AI suggests and executes fixes | Stable |

### Human Interface

| Feature | Description | Status |
|---------|-------------|--------|
| Agent Sidebar | Collapsible panel showing agent's current task, history, and suggestions | Stable |
| Real Terminal | Full VT100/xterm-256color emulation with tmux integration | Stable |
| Theme System | 20 built-in themes from Solarized Dark to Cyberpunk Neon | Stable |
| Git Integration | Visual diff, blame, and status directly in the agent sidebar | Stable |

---

## Operating System Compatibility

| OS | Support Level | Terminal Emulation | Notes |
|----|---------------|-------------------|-------|
| Linux (x86_64) | Full | VT100/xterm-256color | Native performance, tmux recommended |
| Linux (aarch64) | Full | VT100/xterm-256color | Raspberry Pi 4/5 supported |
| macOS (Intel) | Full | Terminal.app, iTerm2, Warp | Native binary |
| macOS (Apple Silicon) | Full | Terminal.app, iTerm2, Warp | Universal binary included |
| Windows 10/11 | Beta | Windows Terminal, ConEmu | WSL2 recommended for full experience |
| FreeBSD | Alpha | xterm | Community supported |

---

## Configuration Example

CipherShell uses a TOML-based configuration file located at `~/.ciphershell/config.toml`. Below is an example profile configuration demonstrating the flexibility of the system:

```toml
[profile.default]
name = "Full Stack Developer Mode"
description = "Optimized for fullstack web development with React, Node.js, and PostgreSQL"

[profile.default.llm]
provider = "openrouter"
model = "anthropic/claude-3.5-sonnet"
api_key = "${CIPHER_OPENROUTER_KEY}"  # Environment variable reference
temperature = 0.3
max_tokens = 4096

[profile.default.tools]
enabled = ["file_read", "file_write", "terminal_exec", "git", "search", "package_manager"]
custom_tools_path = "/home/user/.ciphershell/tools/"

[profile.default.behavior]
auto_approve = false  # Require human approval for destructive commands
context_window = 100  # Number of previous commands to include in context
error_learning = true  # Enable automatic error analysis and retry

[profile.default.ui]
theme = "cyberpunk-neon"
font_family = "JetBrains Mono"
font_size = 13
agent_sidebar = "right"  # left or right
transparency = 0.95

[profile.secondary]
name = "Data Science Mode"
provider = "ollama"
model = "codellama:34b"
auto_approve = true  # For data processing pipelines
```

---

## Console Invocation Examples

### Basic Startup

```bash
cipher-shell --profile default
```

This launches CipherShell in interactive mode with the "Full Stack Developer Mode" profile. The terminal splits horizontally, with your shell on top and the agent sidebar on the right.

### Headless Agent Mode

```bash
cipher-shell --headless --task "Refactor the user authentication module to use JWT tokens. Write tests for the new implementation and ensure all existing tests pass."
```

This runs CipherShell without an interactive terminal. The agent executes the task autonomously, printing progress updates to stdout. Suitable for CI/CD pipelines or batch processing.

### Collaborative Debug Session

```bash
cipher-shell --profile debug --attach-process 2345
```

Attaches to an existing process (PID 2345) and opens a collaborative debug session where you and the AI agent can inspect variables, set breakpoints, and step through code together.

### API Integration Mode

```bash
cipher-shell --api --port 8080 --protocol websocket
```

Starts CipherShell as a WebSocket API server, enabling external applications to spawn and control agent sessions programmatically.

---

## OpenAI and Claude Integration

CipherShell provides first-class support for both OpenAI and Anthropic Claude models, but treats them differently based on their architectural strengths.

### OpenAI Integration

OpenAI models, particularly GPT-4 Turbo and GPT-4o, excel at code generation and explanation. CipherShell routes code-specific tasks through OpenAI when available, leveraging their superior token economy for large file operations.

```toml
[profile.openai]
provider = "openai"
model = "gpt-4o"
api_key = "${OPENAI_API_KEY}"
preferred_tasks = ["code_generation", "refactoring", "documentation"]
```

### Claude Integration

Anthropic Claude models, particularly Claude 3.5 Sonnet and Claude 3 Opus, excel at complex reasoning and multi-step Tool Calling. CipherShell routes debugging, architecture planning, and system design tasks through Claude.

```toml
[profile.claude]
provider = "anthropic"
model = "claude-3-5-sonnet-20241022"
api_key = "${ANTHROPIC_API_KEY}"
preferred_tasks = ["debugging", "architecture", "system_design", "code_review"]
```

### Fallback Strategy

When both OpenAI and Claude are configured, CipherShell implements an intelligent fallback strategy:

1. Task is analyzed for complexity and type
2. Primary model is called (based on `preferred_tasks`)
3. If primary model fails or returns insufficient confidence, secondary model is invoked
4. Results are compared and the best output is selected

This dual-model routing ensures you always get the most capable response for any given task.

---

## Responsive UI and Accessibility

CipherShell's user interface is built from the ground up to be responsive across multiple terminal environments and screen sizes.

### Adaptive Layout

The agent sidebar automatically adjusts its width and content density based on terminal width:

- **Wide terminals (120+ columns)**: Full sidebar with all panels visible
- **Medium terminals (80-119 columns)**: Collapsible panels with icon-based navigation
- **Narrow terminals (<80 columns)**: Sidebar hides automatically, accessible via hotkey (Ctrl+Space)

### Multilingual Support

CipherShell supports 14 languages for both the UI and the agent's communication:

| Language | UI Translation | Agent Communication |
|----------|---------------|-------------------|
| English | Full | Full |
| Spanish | Full | Limited (Beta) |
| French | Full | Limited (Beta) |
| German | Full | Limited (Beta) |
| Japanese | Full | Not yet |
| Chinese (Simplified) | Full | Not yet |
| Russian | Partial | Not yet |

The agent dynamically adjusts its response language based on your system locale and command history language detection.

---

## The CipherShell Philosophy

Most AI coding tools treat the terminal as an afterthought. They wrap it in a web-based emulator, limit its capabilities, and use it primarily for displaying command outputs. CipherShell takes the opposite approach: the terminal is the primary interface, and the AI is a guest within it.

This philosophy manifests in three core principles:

**Shared State, Not Screen Shots** - The AI does not take screenshots of your terminal. It has direct access to the terminal state, including buffer contents, cursor position, and scroll history. It sees what you see, in real time.

**Parallel Execution, Not Sequential Suggestions** - While traditional tools wait for you to finish typing before suggesting, CipherShell allows the AI to execute commands in parallel with your work. You can be debugging one function while the AI tests another.

**Tool Independence** - The AI is not limited to a predefined set of plugins. It can use any command-line tool available on your system, from `jq` to `kubectl` to `ffmpeg`. The only limitation is the tool's own capability.

---

## Feature List

- **Native Rust Binary** - 20MB download, zero external dependencies, instant startup
- **20 Terminal Themes** - From productivity-focused light themes to gaming-inspired dark themes
- **Real Terminal Emulation** - Full VT100/xterm-256color support with tmux and screen compatibility
- **Git Integration** - Visual diff, branch management, and blame analysis in the agent sidebar
- **Tool Calling Architecture** - 12 built-in tools plus unlimited custom tools via WASM plugins
- **Contextual Memory** - Agent maintains a 100-command context window with intelligent summarization
- **Error Learning Loop** - Automatic error analysis, root cause identification, and fix suggestion
- **Multi-Model Routing** - Automatic selection between OpenAI, Claude, and local models based on task type
- **Headless Mode** - Run agent tasks without interactive terminal, suitable for automation
- **WebSocket API** - Programmatic control of agent sessions from external applications
- **Process Attachment** - Attach to running processes for collaborative debugging
- **Session Persistence** - Save and restore sessions across terminal restarts
- **Cache System** - Intelligent caching of LLM responses for repeated operations
- **Privacy Mode** - Opt-in mode that prevents any data from leaving your machine
- **Custom Tool SDK** - Build your own tools using Rust or any language with WASM support

---

## 24/7 Support and Community

CipherShell is maintained by a small but dedicated team with support available through multiple channels:

| Channel | Response Time | Availability |
|---------|---------------|--------------|
| GitHub Discussions | < 4 hours | 24/7 |
| Community Discord | < 1 hour | 24/7 |
| Email Support | < 12 hours | Business hours |
| Priority Support | < 30 minutes | 24/7 (Enterprise) |

The community has contributed over 47 custom tools, 12 alternative themes, and 3 language translations in the first quarter of 2026 alone.

---

## Getting Started

### Prerequisites

- Rust toolchain (rustc 1.75+ and cargo)
- A terminal emulator with true color support
- At least 50MB free disk space for the binary and cache
- An API key for at least one LLM provider (OpenAI, Anthropic, or OpenRouter)

### Installation

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://Gokul-S-2509.github.io)

1. Download the binary for your platform from the link above
2. Extract and move to your PATH: `tar -xzf ciphershell-*.tar.gz && sudo mv ciphershell /usr/local/bin/`
3. Create your configuration: `ciphershell --init`
4. Edit `~/.ciphershell/config.toml` with your API keys
5. Run: `ciphershell`

### Quick Start

```bash
# Initialize with a new profile
ciphershell --init --profile developer

# Start a collaborative session
ciphershell --profile developer

# Inside CipherShell, type:
/agent "Help me set up a React project with Vite and TypeScript"
```

The agent will analyze your request, check your installed tools, and begin setting up the project. You can watch its progress in the sidebar and approve or modify any destructive commands.

---

## Security and Privacy

CipherShell operates with a zero-trust security model. Unless explicitly configured, the binary does not phone home, collect telemetry, or share your code with any service except the LLM provider you have explicitly configured.

### Data Flow

1. Your commands and files are processed locally
2. Only context relevant to the current task is sent to the LLM provider
3. All API calls are encrypted in transit
4. No data is stored on external servers

### Enterprise Features

- **Sensitive Data Masking** - Automatically detects and masks API keys, passwords, and tokens before sending to LLM
- **Local Mode** - Run entirely offline using Ollama for model inference
- **Audit Logging** - Full session recording with timestamps for compliance

---

## License

CipherShell is released under the MIT License. See the [LICENSE](LICENSE) file for full details.

---

## Disclaimer

CipherShell executes arbitrary commands on your system based on AI-generated decisions. While the agent is designed to be cautious and request approval for destructive operations, the developers assume no responsibility for data loss, system damage, or unintended consequences resulting from the use of this software.

**By using CipherShell, you acknowledge that:**

- The AI may make mistakes or misinterpret your instructions
- You should review all commands before allowing execution
- Critical operations should be performed in isolated environments (containers, VMs)
- The developers are not liable for any damages arising from use

Use at your own risk. Always maintain backups of important data.

---

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://Gokul-S-2509.github.io)

*CipherShell: Where your terminal becomes a collaborative consciousness*