# Frequently Asked Questions

Common questions about the ActivityPub MCP Server.

## General Questions

### What is ActivityPub MCP Server?

A Model Context Protocol (MCP) server that enables LLMs like Claude to explore and interact with the existing Fediverse through standardized tools, resources, and prompts.

### What is the Fediverse?

The Fediverse is a collection of federated (interconnected) social networks that use open protocols like ActivityPub. It includes platforms like Mastodon, Pleroma, Misskey, PeerTube, Pixelfed, and more.

### What is MCP?

The Model Context Protocol (MCP) is a standard for connecting LLMs to external data sources and tools. It allows AI assistants to access and interact with systems beyond their training data.

### Is this a Mastodon client?

Not exactly. It's a read-only Fediverse client that works with any ActivityPub server (Mastodon, Pleroma, Misskey, etc.), designed specifically for LLM integration.

## Capabilities

### Can I post to the Fediverse?

No. This is a read-only client designed for exploration and discovery. It cannot create posts, follow users, or perform write operations.

### What can I do with this server?

You can:
- Discover actors (users) across the Fediverse
- Fetch timelines and posts
- Search for content on instances
- Get instance information
- Discover and compare instances
- Explore communities and topics

### What platforms does it support?

Any platform that implements ActivityPub:
- Mastodon
- Pleroma
- Misskey
- PeerTube
- Pixelfed
- Lemmy
- And many more

### Does it work with private accounts?

Only public data is accessible. Private accounts and posts are not available through this client.

## Installation & Setup

### Do I need a Fediverse account?

No. This is a client for exploring the Fediverse, not for posting. You don't need an account to use it.

### What are the system requirements?

- Node.js 18.0.0 or higher
- npm or yarn package manager
- Internet connectivity
- Works on Windows, macOS, and Linux

### How do I install it?

```bash
# Quick install
npx activitypub-mcp install

# Or install globally
npm install -g activitypub-mcp
```

See the [Installation Guide](Installation) for details.

### How do I use it with Claude Desktop?

Add this to your Claude Desktop config:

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

See [Claude Desktop Integration](Claude-Desktop-Integration) for details.

## Usage

### How do I discover an actor?

Use the `discover-actor` tool:

```json
{
  "name": "discover-actor",
  "arguments": {
    "identifier": "user@mastodon.social"
  }
}
```

### How do I fetch a timeline?

Use the `fetch-timeline` tool:

```json
{
  "name": "fetch-timeline",
  "arguments": {
    "identifier": "user@mastodon.social",
    "limit": 20
  }
}
```

### How do I find instances about a topic?

Use the `discover-instances` tool:

```json
{
  "name": "discover-instances",
  "arguments": {
    "topic": "technology"
  }
}
```

### What's the difference between tools and resources?

- **Tools**: Interactive operations that accept parameters and perform actions
- **Resources**: URI-based read-only access to data

## Technical Questions

### What protocols does it use?

- **MCP**: Model Context Protocol for LLM communication
- **ActivityPub**: W3C standard for federated social networking
- **WebFinger**: RFC 7033 for actor discovery
- **HTTPS**: Secure communication with instances

### Is it secure?

Yes:
- All external requests use HTTPS
- Input validation with Zod schemas
- Rate limiting to prevent abuse
- Read-only operations only
- No authentication credentials stored

### Does it cache data?

Currently, no. Each request fetches fresh data from the Fediverse. Caching may be added in future versions.

### How does rate limiting work?

Rate limiting prevents overwhelming remote servers:
- Configurable maximum requests per time window
- Per-identifier tracking
- Can be disabled for testing

### What data does it collect?

None. The server doesn't collect, store, or transmit any user data. It only fetches public data from the Fediverse on demand.

## Troubleshooting

### Why can't I find an actor?

Possible reasons:
- Incorrect identifier format (should be `user@domain.tld`)
- Actor doesn't exist
- Instance is offline or blocking requests
- Instance doesn't support WebFinger

### Why is it slow?

Possible reasons:
- Remote instance is slow or overloaded
- Network connectivity issues
- Rate limiting delays
- Verbose logging enabled

See [Troubleshooting](Troubleshooting) for solutions.

### Why am I getting rate limit errors?

You're making too many requests too quickly. Either:
- Wait before making more requests
- Increase rate limits in configuration
- Disable rate limiting for testing

## Development

### Can I contribute?

Yes! Contributions are welcome. See [Contributing](Contributing) for guidelines.

### How do I report bugs?

Create an issue on [GitHub Issues](https://github.com/cameronrye/activitypub-mcp/issues) with:
- Description of the problem
- Steps to reproduce
- Expected vs actual behavior
- System information

### How do I request features?

Create a feature request on [GitHub Issues](https://github.com/cameronrye/activitypub-mcp/issues) or start a discussion on [GitHub Discussions](https://github.com/cameronrye/activitypub-mcp/discussions).

### Is there a roadmap?

Check the [GitHub Issues](https://github.com/cameronrye/activitypub-mcp/issues) and [Discussions](https://github.com/cameronrye/activitypub-mcp/discussions) for planned features and improvements.

## Comparison

### How is this different from a regular Mastodon client?

- Designed for LLM integration, not human use
- Read-only (no posting or interactions)
- Works with any ActivityPub server
- Provides MCP interface for AI assistants

### How is this different from the Mastodon API?

- Simpler, LLM-friendly interface
- Works across all ActivityPub platforms
- No authentication required
- Focused on discovery and exploration

## Next Steps

- **[Quick Start](Quick-Start)** - Get started quickly
- **[Usage Guide](Usage-Guide)** - Comprehensive usage documentation
- **[Examples](Examples)** - Practical examples
- **[Troubleshooting](Troubleshooting)** - Common issues

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

