# 🚀 Setup Guide - TradingView MCP Jackson

## Prerequisites

- **Node.js 18+** ([Download](https://nodejs.org/))
- **TradingView Desktop** (paid subscription)
- **Claude Code** (for MCP integration)
- **macOS, Windows, or Linux**

## Step 1: Clone and Install

```bash
# Clone your fork
git clone https://github.com/GdemerklGeethub/tradingview-mcp-jackson.git
cd tradingview-mcp-jackson

# Install dependencies
npm install

# Install CLI globally (optional)
npm link
```

## Step 2: Configure Environment

```bash
# Copy environment template
cp .env.example .env

# Edit .env with your settings (optional - most values auto-detect)
nano .env
```

## Step 3: Set Up Trading Rules

```bash
# Copy rules template
cp rules.example.json rules.json

# Edit your watchlist, bias criteria, and risk rules
nano rules.json
```

### rules.json Structure:

```json
{
  "watchlist": ["BTCUSD", "ETHUSD", "SOLUSD"],
  "bias_criteria": {
    "bullish": "RSI > 50 AND price > 20 EMA",
    "bearish": "RSI < 50 AND price < 20 EMA",
    "neutral": "RSI between 40-60"
  },
  "risk_rules": [
    "Never risk more than 1% per trade",
    "Stop loss below key support level",
    "Take profit at 2:1 risk/reward minimum"
  ]
}
```

## Step 4: Launch TradingView with Debug Port

### macOS:
```bash
./scripts/launch_tv_debug_mac.sh
```

### Windows:
```bash
scripts\launch_tv_debug.bat
```

### Linux:
```bash
./scripts/launch_tv_debug_linux.sh
```

**Or use the MCP tool:**
```
Ask Claude: "Use tv_launch to start TradingView in debug mode"
```

## Step 5: Configure Claude Code

### macOS/Linux:
```bash
# Create MCP config directory
mkdir -p ~/.claude

# Add to ~/.claude/.mcp.json (merge with existing if present):
# {
#   "mcpServers": {
#     "tradingview": {
#       "command": "node",
#       "args": ["/Users/YOUR_USERNAME/tradingview-mcp-jackson/src/server.js"]
#     }
#   }
# }

# Find your username:
echo $USER
```

### Windows PowerShell:
```powershell
# Config location: %APPDATA%\Claude\claude_desktop_config.json
# Add the tradingview MCP server block
```

## Step 6: Verify Connection

```bash
# From terminal:
tv health_check

# From Claude Code:
# "Use tv_health_check to verify TradingView is connected"
```

Expected output:
```
✓ Chrome DevTools Protocol connected
✓ TradingView instance detected
✓ MCP server ready
```

## Step 7: Run Your First Morning Brief

```bash
# From terminal:
tv brief

# From Claude Code:
# "Run morning_brief and give me my session bias"
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `cdp_connected: false` | TradingView not running with debug port. Use launch script. |
| `ECONNREFUSED` | Port 9222 blocked or TradingView not running |
| `tv` command not found | Run `npm link` from project directory |
| MCP server missing in Claude | Restart Claude Code and check `~/.claude/.mcp.json` |
| `morning_brief` errors | Check `rules.json` exists and is valid JSON |
| Stale data from tools | Wait a few seconds, TradingView might still be loading |

## Next Steps

- 📚 Read [CLAUDE.md](CLAUDE.md) for AI decision trees
- 📖 Check [README.md](README.md) for full tool reference
- 🔄 See [SYNC.md](SYNC.md) to stay updated with upstream
- 🤝 Read [CONTRIBUTING.md](CONTRIBUTING.md) to contribute back

## Need Help?

- Check the [Troubleshooting](README.md#troubleshooting) section in README.md
- Review [Architecture](README.md#architecture) to understand how it works
- Open an issue on GitHub
