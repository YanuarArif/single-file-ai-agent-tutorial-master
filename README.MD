# Single-File AI Agent Tutorial

Build a complete AI agent in 218 lines of Python. No frameworks, no complexity. Just clean code that shows exactly how agents work.

This tutorial demonstrates a working agent that can read, write, and edit files through natural conversation with Claude. Everything runs from a single Python file using `uv`'s inline dependencies: no virtual environments, no pip installs, no dependency conflicts.

You'll understand how AI agents parse responses, execute tools, and maintain conversation context. The mechanics laid bare, without abstractions.

## Credits

This repository is forked from Francis Beeson's implementation: [Single-File AI Agent Tutorial](https://github.com/leobeeson/single-file-ai-agent-tutorial)

The code is based on the tutorial by Thorsten Ball in ["How to Build an Agent"](https://ampcode.com/how-to-build-an-agent) from ampcode.com. Thank you, Thorsten. Brilliant guide.

## Features

- Single-file execution.
- No virtual environment or manual dependency installation required (except for `uv`).
- The AI agent can:
  - Read file contents.
  - List directory contents.
  - Edit existing files or create new ones.
- Interactive chat interface.
- Error handling and feedback.
- Logging of agent tool usage.

## Requirements

- `uv` package manager (see installation instructions below)
- Python 3.12 or higher (though `uv` will [handle this automatically](https://docs.astral.sh/uv/concepts/python-versions/))
- DeepSeek API key (you can get one from [DeepSeek's Platform](https://platform.deepseek.com/api_keys))

DeepSeek exposes an Anthropic-compatible API (`https://api.deepseek.com/anthropic`), so the agent keeps using the official `anthropic` SDK. No other library is required.

## Installing uv

`uv` is an extremely fast Python package manager that simplifies running Python scripts with inline dependencies.

It allows you to run Python scripts [without needing to create a virtual environment or manually install dependencies](https://docs.astral.sh/uv/guides/scripts/#declaring-script-dependencies).

To [install](https://docs.astral.sh/uv/getting-started/installation/) `uv`::

### Linux/macOS

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Windows

```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

After installation, verify it's working:

```bash
uv --version
```

## Running the Agent

1. Create your `.env` file from the example:

```bash
cp .env.example .env
```

Then fill in your DeepSeek API key:

```dotenv
DEEPSEEK_API_KEY=sk-your-deepseek-api-key-here
DEEPSEEK_BASE_URL=https://api.deepseek.com/anthropic
DEEPSEEK_MODEL=deepseek-flash
```

The `.env` file is already git-ignored, so your key never gets committed.

2. Run the agent:

```bash
uv run main.py
```

`uv` installs `anthropic`, `pydantic`, and `python-dotenv` from the inline script header, so no manual dependency installation is needed.

You can still override configuration from the command line or shell environment:

```bash
uv run main.py --model deepseek-v4-pro
# or
DEEPSEEK_API_KEY="sk-..." uv run main.py
```

Precedence: CLI flag > shell environment > `.env` > default.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
