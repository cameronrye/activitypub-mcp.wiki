# MCP Resources

Resources provide read-only access to fediverse data from any ActivityPub server. All resources return JSON data.

## Overview

MCP Resources are URI-based endpoints that allow LLMs to access data from the fediverse. They follow the pattern:

```
activitypub://{resource-type}/{parameters}
```

## Available Resources

### Server Info Resource

Get information about the ActivityPub MCP server itself.

**URI Pattern:**
```
activitypub://server-info
```

**Parameters:** None

**Example Response:**
```json
{
  "name": "activitypub-mcp",
  "version": "1.0.3",
  "description": "A Model Context Protocol server for exploring and interacting with the existing Fediverse",
  "capabilities": {
    "resources": [
      "remote-actor",
      "remote-timeline",
      "instance-info",
      "remote-followers",
      "remote-following"
    ],
    "tools": [
      "discover-actor",
      "fetch-timeline",
      "search-instance",
      "get-instance-info",
      "discover-instances",
      "recommend-instances",
      "health-check",
      "performance-metrics"
    ],
    "prompts": [
      "explore-fediverse",
      "compare-instances",
      "discover-content"
    ]
  }
}
```

### Remote Actor Resource

Get information about any actor in the fediverse.

**URI Pattern:**
```
activitypub://remote-actor/{identifier}
```

**Parameters:**
- `identifier` (string): The actor's fediverse handle (e.g., `user@mastodon.social`)

**Example:**
```
activitypub://remote-actor/Gargron@mastodon.social
```

**Example Response:**
```json
{
  "@context": ["https://www.w3.org/ns/activitystreams"],
  "id": "https://mastodon.social/users/Gargron",
  "type": "Person",
  "preferredUsername": "Gargron",
  "name": "Eugen Rochko",
  "summary": "Founder and CEO of Mastodon",
  "inbox": "https://mastodon.social/users/Gargron/inbox",
  "outbox": "https://mastodon.social/users/Gargron/outbox",
  "followers": "https://mastodon.social/users/Gargron/followers",
  "following": "https://mastodon.social/users/Gargron/following"
}
```

### Remote Timeline Resource

Access any actor's timeline/outbox from across the fediverse.

**URI Pattern:**
```
activitypub://remote-timeline/{identifier}
```

**Parameters:**
- `identifier` (string): The actor's fediverse handle (e.g., `user@mastodon.social`)

**Example:**
```
activitypub://remote-timeline/Gargron@mastodon.social
```

**Example Response:**
```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "type": "OrderedCollection",
  "id": "https://mastodon.social/users/Gargron/outbox",
  "totalItems": 1234,
  "orderedItems": [
    {
      "type": "Create",
      "actor": "https://mastodon.social/users/Gargron",
      "object": {
        "type": "Note",
        "content": "Hello, Fediverse!",
        "published": "2024-01-15T12:00:00Z"
      }
    }
  ]
}
```

### Instance Info Resource

Get information about any fediverse instance.

**URI Pattern:**
```
activitypub://instance-info/{domain}
```

**Parameters:**
- `domain` (string): The instance domain (e.g., `mastodon.social`)

**Example:**
```
activitypub://instance-info/mastodon.social
```

**Example Response:**
```json
{
  "domain": "mastodon.social",
  "software": "mastodon",
  "version": "4.2.1",
  "description": "The original server operated by the Mastodon gGmbH non-profit",
  "registrations": true,
  "stats": {
    "user_count": 900000,
    "status_count": 50000000,
    "domain_count": 25000
  }
}
```

### Remote Followers Resource

Get the followers list of any actor.

**URI Pattern:**
```
activitypub://remote-followers/{identifier}
```

**Parameters:**
- `identifier` (string): The actor's fediverse handle

**Example:**
```
activitypub://remote-followers/Gargron@mastodon.social
```

### Remote Following Resource

Get the following list of any actor.

**URI Pattern:**
```
activitypub://remote-following/{identifier}
```

**Parameters:**
- `identifier` (string): The actor's fediverse handle

**Example:**
```
activitypub://remote-following/Gargron@mastodon.social
```

## Usage in Claude Desktop

When using Claude Desktop, you can reference resources directly:

> "Show me the actor information from activitypub://remote-actor/Gargron@mastodon.social"

> "What's in the timeline at activitypub://remote-timeline/dansup@pixelfed.social?"

## Error Handling

Resources may return errors in the following cases:

- **Actor not found**: The specified actor doesn't exist
- **Instance unreachable**: The instance is offline or blocking requests
- **Invalid identifier**: The identifier format is incorrect
- **Rate limit exceeded**: Too many requests in a short time

## Next Steps

- **[MCP Tools](MCP-Tools)** - Interactive tools for discovery
- **[MCP Prompts](MCP-Prompts)** - Templates for exploration
- **[API Reference](API-Reference)** - Complete API documentation

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

