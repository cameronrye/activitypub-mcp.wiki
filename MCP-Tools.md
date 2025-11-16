# MCP Tools

Tools enable LLMs to discover and interact with the fediverse. All tools return structured responses with success/error information.

## Overview

MCP Tools are interactive operations that allow LLMs to perform actions on the fediverse. They accept parameters and return results.

## Available Tools

### discover-actor

Discover and get information about any actor in the fediverse.

**Parameters:**
- `identifier` (string, required): Fediverse handle (e.g., `user@mastodon.social`)

**Example:**
```json
{
  "name": "discover-actor",
  "arguments": {
    "identifier": "Gargron@mastodon.social"
  }
}
```

**Use Cases:**
- Find user profiles
- Verify actor existence
- Get actor metadata
- Discover actor endpoints

### fetch-timeline

Fetch recent posts from any actor's timeline.

**Parameters:**
- `identifier` (string, required): Fediverse handle
- `limit` (number, optional): Number of posts to fetch (1-50, default: 20)

**Example:**
```json
{
  "name": "fetch-timeline",
  "arguments": {
    "identifier": "Gargron@mastodon.social",
    "limit": 10
  }
}
```

**Use Cases:**
- View recent posts
- Analyze posting patterns
- Discover content
- Monitor activity

### get-instance-info

Get detailed information about any fediverse instance.

**Parameters:**
- `domain` (string, required): Instance domain

**Example:**
```json
{
  "name": "get-instance-info",
  "arguments": {
    "domain": "mastodon.social"
  }
}
```

**Use Cases:**
- Learn about instances
- Check instance software
- View instance statistics
- Verify instance availability

### search-instance

Search for content on a specific fediverse instance.

**Parameters:**
- `domain` (string, required): Instance domain to search
- `query` (string, required): Search query
- `type` (string, optional): Type of content ("accounts", "statuses", "hashtags")

**Example:**
```json
{
  "name": "search-instance",
  "arguments": {
    "domain": "mastodon.social",
    "query": "typescript",
    "type": "accounts"
  }
}
```

**Use Cases:**
- Find users by topic
- Search for posts
- Discover hashtags
- Explore content

### discover-instances

Find popular fediverse instances by category or topic.

**Parameters:**
- `category` (string, optional): Software type ("mastodon", "pleroma", "misskey", "peertube", "pixelfed", "lemmy", "all")
- `topic` (string, optional): Topic or interest to search for
- `size` (string, optional): Instance size ("small", "medium", "large")
- `region` (string, optional): Geographic region or language
- `beginnerFriendly` (boolean, optional): Show only beginner-friendly instances

**Example:**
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

**Use Cases:**
- Find instances by interest
- Discover communities
- Compare instance sizes
- Find regional instances

### recommend-instances

Get personalized instance recommendations based on interests.

**Parameters:**
- `interests` (array, required): List of your interests or topics

**Example:**
```json
{
  "name": "recommend-instances",
  "arguments": {
    "interests": ["technology", "programming", "open source"]
  }
}
```

**Use Cases:**
- Get personalized recommendations
- Find matching communities
- Discover new instances
- Choose an instance to join

### health-check

Check the health status of the MCP server.

**Parameters:** None

**Example:**
```json
{
  "name": "health-check",
  "arguments": {}
}
```

**Use Cases:**
- Verify server status
- Check connectivity
- Monitor uptime
- Troubleshoot issues

### performance-metrics

Get performance metrics for the MCP server.

**Parameters:**
- `operation` (string, optional): Specific operation to get metrics for

**Example:**
```json
{
  "name": "performance-metrics",
  "arguments": {
    "operation": "discover-actor"
  }
}
```

**Use Cases:**
- Monitor performance
- Identify bottlenecks
- Track response times
- Optimize usage

## Tool Response Format

All tools return responses in this format:

```json
{
  "content": [
    {
      "type": "text",
      "text": "Result description and data"
    }
  ]
}
```

## Error Handling

Tools may return errors for:

- **Invalid parameters**: Missing or incorrect parameters
- **Actor not found**: The specified actor doesn't exist
- **Instance unreachable**: The instance is offline or blocking requests
- **Rate limit exceeded**: Too many requests in a short time
- **Network errors**: Connection issues

## Usage in Claude Desktop

Ask Claude to use tools naturally:

> "Use the discover-actor tool to find Gargron@mastodon.social"

> "Fetch the timeline for dansup@pixelfed.social with a limit of 5 posts"

> "Search for TypeScript developers on fosstodon.org"

## Best Practices

1. **Start with discovery**: Use `discover-instances` to find relevant instances
2. **Verify actors**: Use `discover-actor` before fetching timelines
3. **Limit results**: Use reasonable limits to avoid overwhelming output
4. **Handle errors**: Check for error responses and handle gracefully
5. **Respect rate limits**: Don't make too many requests in quick succession

## Next Steps

- **[MCP Resources](MCP-Resources)** - Read-only access to data
- **[MCP Prompts](MCP-Prompts)** - Templates for exploration
- **[Examples](Examples)** - Practical usage examples

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

