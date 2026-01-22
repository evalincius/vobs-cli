# VOBS CLI

A command-line tool to bootstrap offer-driven development projects with AI assistant integration.

## Installation

### Using uv (recommended)

```bash
# Run directly without installing
uvx --from https://github.com/evalincius/vobs-cli.git vobsify init my-project

# Or install globally
uv tool install vobs-cli --from git+https://github.com/evalincius/vobs-cli.git
```

## Usage

### Initialize a new project

```bash
# Create a new project directory
vobsify init my-project

# Create a new project with a specific AI assistant
vobsify init my-project --ai claude

# Initialize in the current directory
vobsify init .
vobsify init --here

# Force initialization in a non-empty directory
vobsify init --here --force
```

### Check installed tools

```bash
vobsify check
```

### Display version information

```bash
vobsify version
```

## Supported AI Assistants

| Agent | CLI Tool | Config Folder | Install URL |
|-------|----------|---------------|-------------|
| Claude Code | `claude` | `.claude/` | [Setup Guide](https://docs.anthropic.com/en/docs/claude-code/setup) |
| Gemini CLI | `gemini` | `.gemini/` | [GitHub](https://github.com/google-gemini/gemini-cli) |
| Codex CLI | `codex` | `.codex/` | [GitHub](https://github.com/openai/codex) |

## Project Structure

After initialization, your project will contain:

```
my-project/
├── .vobs/
│   ├── memory/
│   │   └── constitution.md    # Project constitution template
│   └── templates/
│       └── commands/
│           └── constitution.md
├── .<agent>/                   # Agent-specific config (e.g., .claude/)
│   └── commands/
│       └── vobs.constitution.md
└── ...
```

## Available Commands

Once your project is initialized, use the following slash command with your AI assistant:

- `/vobs.constitution` - Establish project principles and governance

## Generating Releases

Releases are automatically created via GitHub Actions when changes are pushed to the `main` branch affecting `memory/`, `templates/`, or `.github/workflows/`.

### Manual Release Generation

To generate release packages locally:

```bash
# Build packages for all agents (claude, gemini, codex)
.github/workflows/scripts/create-release-packages.sh v0.1.0

# Build packages for specific agents only
AGENTS=claude .github/workflows/scripts/create-release-packages.sh v0.1.0
AGENTS="claude,gemini" .github/workflows/scripts/create-release-packages.sh v0.1.0
```

This creates ZIP files in `.genreleases/`:

```
.genreleases/
├── vobs-cli-template-claude-v0.1.0.zip
├── vobs-cli-template-gemini-v0.1.0.zip
└── vobs-cli-template-codex-v0.1.0.zip
```

### Release Workflow Scripts

| Script | Purpose |
|--------|---------|
| `get-next-version.sh` | Calculate next version from git tags |
| `check-release-exists.sh` | Check if release already exists |
| `create-release-packages.sh` | Build template ZIP files |
| `generate-release-notes.sh` | Generate changelog from commits |
| `create-github-release.sh` | Upload ZIPs to GitHub release |
| `update-version.sh` | Update version in pyproject.toml |

## Requirements

- Python 3.11+
- Git (optional, for repository initialization)

## License

TBA
