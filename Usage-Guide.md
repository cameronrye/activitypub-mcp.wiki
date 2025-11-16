# Usage Guide

Comprehensive guide to using the ActivityPub MCP Server.

## Overview

The ActivityPub MCP Server enables LLMs to explore and interact with the Fediverse through three main interfaces:

- **Resources**: Read-only access to fediverse data
- **Tools**: Interactive operations for discovery
- **Prompts**: Guided workflows for common tasks

## Getting Started

### 1. Start the Server

```bash
# If installed globally
activitypub-mcp

# If installed locally
npx activitypub-mcp

# If cloned from source
npm run mcp
```

### 2. Connect a Client

**Option A: Claude Desktop**

Add to your Claude Desktop config and restart:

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

**Option B: MCP Inspector**

```bash
npm install -g @modelcontextprotocol/inspector
mcp-inspector
```

## Using Resources

Resources provide URI-based access to fediverse data.

### Accessing Actor Information

```
activitypub://remote-actor/Gargron@mastodon.social
```

**In Claude Desktop:**
> "Show me the actor information from activitypub://remote-actor/Gargron@mastodon.social"

### Accessing Timelines

```
activitypub://remote-timeline/Gargron@mastodon.social
```

**In Claude Desktop:**
> "What's in the timeline at activitypub://remote-timeline/Gargron@mastodon.social?"

### Accessing Instance Information

```
activitypub://instance-info/mastodon.social
```

**In Claude Desktop:**
> "Get the instance info from activitypub://instance-info/mastodon.social"

## Using Tools

Tools enable interactive operations with parameters.

### Discovering Actors

**In Claude Desktop:**
> "Discover the actor Gargron@mastodon.social"

**In MCP Inspector:**
```json
{
  "name": "discover-actor",
  "arguments": {
    "identifier": "Gargron@mastodon.social"
  }
}
```

### Fetching Timelines

**In Claude Desktop:**
> "Fetch the timeline for Gargron@mastodon.social, limit 10 posts"

**In MCP Inspector:**
```json
{
  "name": "fetch-timeline",
  "arguments": {
    "identifier": "Gargron@mastodon.social",
    "limit": 10
  }
}
```

### Searching Instances

**In Claude Desktop:**
> "Search for TypeScript developers on fosstodon.org"

**In MCP Inspector:**
```json
{
  "name": "search-instance",
  "arguments": {
    "domain": "fosstodon.org",
    "query": "TypeScript",
    "type": "accounts"
  }
}
```

### Discovering Instances

**In Claude Desktop:**
> "Find medium-sized technology-focused Mastodon instances"

**In MCP Inspector:**
```json
{
  "name": "discover-instances",
  "arguments": {
    "category": "mastodon",
    "topic": "technology",
    "size": "medium"
  }
}
```

### Getting Recommendations

**In Claude Desktop:**
> "Recommend instances for someone interested in technology, programming, and open source"

**In MCP Inspector:**
```json
{
  "name": "recommend-instances",
  "arguments": {
    "interests": ["technology", "programming", "open source"]
  }
}
```

## Using Prompts

Prompts provide guided workflows for common tasks.

### Exploring the Fediverse

**In Claude Desktop:**
> "Use the explore-fediverse prompt to help me find technology communities"

**In MCP Inspector:**
```json
{
  "name": "explore-fediverse",
  "arguments": {
    "interests": "technology and programming",
    "instanceType": "mastodon"
  }
}
```

### Comparing Instances

**In Claude Desktop:**
> "Compare mastodon.social, fosstodon.org, and hachyderm.io"

**In MCP Inspector:**
```json
{
  "name": "compare-instances",
  "arguments": {
    "instances": "mastodon.social, fosstodon.org, hachyderm.io",
    "criteria": "community size and focus"
  }
}
```

### Discovering Content

**In Claude Desktop:**
> "Help me discover AI researchers on the Fediverse"

**In MCP Inspector:**
```json
{
  "name": "discover-content",
  "arguments": {
    "topic": "artificial intelligence",
    "contentType": "people"
  }
}
```

## Common Workflows

### Workflow 1: Finding Interesting People

1. **Discover instances** about your interests
2. **Search instances** for relevant users
3. **Discover actors** to get detailed info
4. **Fetch timelines** to preview content

### Workflow 2: Choosing an Instance

1. **Discover instances** by topic or category
2. **Get instance info** for each candidate
3. **Compare instances** using the prompt
4. **Search instances** to preview content

### Workflow 3: Exploring a Topic

1. **Discover instances** focused on the topic
2. **Search instances** for relevant content
3. **Discover actors** who post about it
4. **Fetch timelines** to see discussions

## Best Practices

### 1. Start Broad, Then Narrow

- Use `discover-instances` to find candidates
- Use `get-instance-info` to learn about them
- Use `search-instance` to find specific content

### 2. Verify Before Fetching

- Use `discover-actor` before `fetch-timeline`
- Check instance info before searching
- Validate identifiers are correct

### 3. Use Reasonable Limits

- Don't fetch entire timelines
- Limit search results to manageable numbers
- Use pagination when available

### 4. Handle Errors Gracefully

- Check for error responses
- Verify actor/instance exists
- Handle rate limits appropriately

### 5. Respect Rate Limits

- Don't make too many requests quickly
- Wait between requests if needed
- Configure rate limits appropriately

## Advanced Usage

### Custom Configuration

Create a `.env` file:

```env
MCP_SERVER_NAME=activitypub-mcp
LOG_LEVEL=info
RATE_LIMIT_ENABLED=true
RATE_LIMIT_MAX=100
RATE_LIMIT_WINDOW=900000
```

### Multiple Server Instances

Run different configurations:

```json
{
  "mcpServers": {
    "activitypub-verbose": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"],
      "env": { "LOG_LEVEL": "debug" }
    },
    "activitypub-quiet": {
      "command": "npx",
      "args": ["-y", "activitypub-mcp"],
      "env": { "LOG_LEVEL": "error" }
    }
  }
}
```

## Monitoring

### Health Checks

```json
{
  "name": "health-check",
  "arguments": {}
}
```

### Performance Metrics

```json
{
  "name": "performance-metrics",
  "arguments": {
    "operation": "discover-actor"
  }
}
```

## Next Steps

- **[Examples](Examples)** - Practical examples
- **[MCP Tools](MCP-Tools)** - Detailed tool documentation
- **[MCP Resources](MCP-Resources)** - Resource documentation
- **[Troubleshooting](Troubleshooting)** - Common issues

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

