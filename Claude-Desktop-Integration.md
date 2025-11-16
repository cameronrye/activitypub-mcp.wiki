# Claude Desktop Integration

Learn how to integrate ActivityPub MCP Server with Claude Desktop for seamless fediverse exploration.

## Overview

Claude Desktop supports the Model Context Protocol (MCP), allowing you to extend Claude's capabilities with custom servers. This guide shows you how to integrate the ActivityPub MCP Server.

## Prerequisites

- **Claude Desktop** installed on your system
- **ActivityPub MCP Server** installed (see [Installation](Installation))
- **Node.js 18+** installed

## Quick Setup

### 1. Locate Configuration File

The Claude Desktop configuration file location depends on your platform:

**macOS:**
```
~/Library/Application Support/Claude/claude_desktop_config.json
```

**Windows:**
```
%APPDATA%\Claude\claude_desktop_config.json
```

### 2. Edit Configuration

Open the configuration file and add the ActivityPub MCP Server:

```json
{
  "mcpServers": {
    "activitypub": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"]
    }
  }
}
```

### 3. Restart Claude Desktop

Close and reopen Claude Desktop to load the new server configuration.

### 4. Verify Integration

In Claude Desktop, you should now see the ActivityPub MCP Server available. Try asking Claude:

> "Can you discover the actor Gargron@mastodon.social?"

## Configuration Options

### Basic Configuration

Minimal configuration using npx:

```json
{
  "mcpServers": {
    "activitypub": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"]
    }
  }
}
```

### Global Installation

If you've installed globally:

```json
{
  "mcpServers": {
    "activitypub": {
      "command": "activitypub-mcp"
    }
  }
}
```

### Local Installation

If you've cloned the repository:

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

### With Environment Variables

Add custom environment variables:

```json
{
  "mcpServers": {
    "activitypub": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"],
      "env": {
        "LOG_LEVEL": "info",
        "RATE_LIMIT_ENABLED": "true",
        "RATE_LIMIT_MAX": "100"
      }
    }
  }
}
```

## Usage Examples

Once integrated, you can ask Claude to interact with the fediverse:

### Discover Actors

> "Find information about the user Gargron@mastodon.social"

> "Who is @dansup@pixelfed.social?"

### Fetch Timelines

> "Show me the recent posts from Gargron@mastodon.social"

> "What has @dansup@pixelfed.social posted recently?"

### Explore Instances

> "Find technology-focused Mastodon instances"

> "What are some beginner-friendly fediverse instances?"

### Search Content

> "Search for posts about TypeScript on mastodon.social"

> "Find users interested in AI on fosstodon.org"

### Compare Instances

> "Compare mastodon.social and fosstodon.org"

> "What are the differences between Mastodon and Pleroma instances?"

## Advanced Configuration

### Multiple Servers

Run multiple instances with different configurations:

```json
{
  "mcpServers": {
    "activitypub-verbose": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"],
      "env": {
        "LOG_LEVEL": "debug"
      }
    },
    "activitypub-quiet": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"],
      "env": {
        "LOG_LEVEL": "error"
      }
    }
  }
}
```

### Custom Rate Limiting

Adjust rate limits for your usage:

```json
{
  "mcpServers": {
    "activitypub": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"],
      "env": {
        "RATE_LIMIT_ENABLED": "true",
        "RATE_LIMIT_MAX": "50",
        "RATE_LIMIT_WINDOW": "600000"
      }
    }
  }
}
```

## Troubleshooting

### Server Not Appearing

If the server doesn't appear in Claude Desktop:

1. **Check configuration syntax** - Ensure JSON is valid
2. **Verify file location** - Confirm you're editing the correct file
3. **Restart Claude Desktop** - Completely quit and reopen
4. **Check logs** - Look for errors in Claude Desktop logs

### Connection Errors

If Claude can't connect to the server:

1. **Verify Node.js** - Ensure Node.js 18+ is installed
2. **Check installation** - Verify ActivityPub MCP is installed
3. **Test manually** - Run `npx activitypub-mcp` in terminal
4. **Check permissions** - Ensure proper file permissions

### Performance Issues

If the server is slow:

1. **Disable rate limiting** - Set `RATE_LIMIT_ENABLED=false` for testing
2. **Reduce logging** - Set `LOG_LEVEL=error`
3. **Check network** - Verify internet connectivity
4. **Update package** - Ensure you have the latest version

## Platform-Specific Notes

### macOS

- Configuration file is in `~/Library/Application Support/Claude/`
- Use forward slashes in paths
- May need to grant terminal permissions

### Windows

- Configuration file is in `%APPDATA%\Claude\`
- Use forward slashes in JSON paths (not backslashes)
- PowerShell execution policy may need adjustment

## Next Steps

- **[Quick Start](Quick-Start)** - Learn basic usage
- **[Usage Guide](Usage-Guide)** - Comprehensive usage documentation
- **[Examples](Examples)** - Practical examples
- **[Troubleshooting](Troubleshooting)** - Common issues

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

