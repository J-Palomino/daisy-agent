# Daisy Agent

AI agent for computer use, deployable via tunnel to your Daisy server.

## Features

- **Tunnel-based connection** - No port forwarding required
- **Auto-registration** - Agents register with your Daisy server automatically
- **LiteLLM integration** - Uses your chatflow as the LLM provider
- **Computer use** - Screen capture, mouse/keyboard control via MCP

## Installation

Get the one-liner install command from your Daisy chatflow's **Embed** modal, then select the **Daisy Agent** tab.

### Windows (PowerShell as Administrator)
```powershell
irm "https://your-daisy-server/api/v1/daisy-agent/installer/YOUR_CHATFLOW_ID/script?platform=windows" | iex
```

### Linux
```bash
curl -sSL "https://your-daisy-server/api/v1/daisy-agent/installer/YOUR_CHATFLOW_ID/script?platform=linux" | bash
```

### macOS
```bash
curl -sSL "https://your-daisy-server/api/v1/daisy-agent/installer/YOUR_CHATFLOW_ID/script?platform=mac" | bash
```

## Downloads

See [Releases](https://github.com/J-Palomino/daisy-agent/releases) for pre-built binaries.

## License

Apache-2.0
