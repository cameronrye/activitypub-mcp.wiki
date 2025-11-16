# Configuration Guide

Learn how to configure the ActivityPub MCP Server for your needs.

## Environment Variables

The server can be configured using environment variables. Create a `.env` file in the project root:

```env
# MCP Server Configuration
MCP_SERVER_NAME=activitypub-mcp
MCP_SERVER_VERSION=1.0.3

# Rate Limiting
RATE_LIMIT_ENABLED=true
RATE_LIMIT_MAX=100
RATE_LIMIT_WINDOW=900000

# Logging
LOG_LEVEL=info
```

### Configuration Options

#### MCP Server Settings

**MCP_SERVER_NAME**
- **Type:** String
- **Default:** `activitypub-mcp`
- **Description:** The name of the MCP server

**MCP_SERVER_VERSION**
- **Type:** String
- **Default:** `1.0.3`
- **Description:** The version of the MCP server

#### Rate Limiting

**RATE_LIMIT_ENABLED**
- **Type:** Boolean
- **Default:** `true`
- **Description:** Enable or disable rate limiting
- **Values:** `true` or `false`

**RATE_LIMIT_MAX**
- **Type:** Number
- **Default:** `100`
- **Description:** Maximum number of requests per window

**RATE_LIMIT_WINDOW**
- **Type:** Number (milliseconds)
- **Default:** `900000` (15 minutes)
- **Description:** Time window for rate limiting

#### Logging

**LOG_LEVEL**
- **Type:** String
- **Default:** `info`
- **Description:** Logging level for the server
- **Values:** `debug`, `info`, `warn`, `error`

## Configuration Examples

### Development Configuration

For development with verbose logging:

```env
MCP_SERVER_NAME=activitypub-mcp-dev
MCP_SERVER_VERSION=1.0.3
RATE_LIMIT_ENABLED=false
LOG_LEVEL=debug
```

### Production Configuration

For production with strict rate limiting:

```env
MCP_SERVER_NAME=activitypub-mcp
MCP_SERVER_VERSION=1.0.3
RATE_LIMIT_ENABLED=true
RATE_LIMIT_MAX=50
RATE_LIMIT_WINDOW=600000
LOG_LEVEL=warn
```

### Testing Configuration

For testing with minimal logging:

```env
MCP_SERVER_NAME=activitypub-mcp-test
MCP_SERVER_VERSION=1.0.3
RATE_LIMIT_ENABLED=false
LOG_LEVEL=error
```

## Platform-Specific Configuration

### Windows

**PowerShell:**
```powershell
# Copy environment template
copy .env.example .env

# Edit configuration
notepad .env
```

**Command Prompt:**
```cmd
copy .env.example .env
notepad .env
```

### macOS/Linux

```bash
# Copy environment template
cp .env.example .env

# Edit configuration
nano .env
# or
vim .env
```

## Claude Desktop Configuration

### macOS

Edit `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "activitypub": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"],
      "env": {
        "LOG_LEVEL": "info",
        "RATE_LIMIT_ENABLED": "true"
      }
    }
  }
}
```

### Windows

Edit `%APPDATA%\Claude\claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "activitypub": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"],
      "env": {
        "LOG_LEVEL": "info",
        "RATE_LIMIT_ENABLED": "true"
      }
    }
  }
}
```

## Advanced Configuration

### Custom Installation Path

If you've installed the server in a custom location:

```json
{
  "mcpServers": {
    "activitypub": {
      "command": "node",
      "args": ["/path/to/activitypub-mcp/dist/mcp-main.js"]
    }
  }
}
```

### Multiple Server Instances

You can run multiple instances with different configurations:

```json
{
  "mcpServers": {
    "activitypub-dev": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"],
      "env": {
        "LOG_LEVEL": "debug",
        "RATE_LIMIT_ENABLED": "false"
      }
    },
    "activitypub-prod": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"],
      "env": {
        "LOG_LEVEL": "warn",
        "RATE_LIMIT_ENABLED": "true"
      }
    }
  }
}
```

## Troubleshooting Configuration

### Configuration Not Loading

If your configuration isn't being applied:

1. Check that `.env` file is in the correct location
2. Verify environment variable names are correct
3. Restart the MCP server after changes
4. Check logs for configuration errors

### Rate Limiting Issues

If you're hitting rate limits:

1. Increase `RATE_LIMIT_MAX`
2. Increase `RATE_LIMIT_WINDOW`
3. Disable rate limiting for testing: `RATE_LIMIT_ENABLED=false`

### Logging Issues

If logs aren't showing:

1. Set `LOG_LEVEL=debug` for verbose output
2. Check that logging is configured correctly
3. Verify log output destination

## Next Steps

- **[Quick Start](Quick-Start)** - Get started with the server
- **[Usage Guide](Usage-Guide)** - Learn how to use the server
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

