# API Reference

Complete API reference for the ActivityPub MCP Server.

## MCP Resources

Resources provide read-only access to fediverse data. See [MCP Resources](MCP-Resources) for detailed documentation.

### server-info

```
activitypub://server-info
```

Get information about the MCP server.

### remote-actor

```
activitypub://remote-actor/{identifier}
```

Get information about any actor in the fediverse.

**Parameters:**
- `identifier`: Actor's fediverse handle (e.g., `user@mastodon.social`)

### remote-timeline

```
activitypub://remote-timeline/{identifier}
```

Access any actor's timeline/outbox.

**Parameters:**
- `identifier`: Actor's fediverse handle

### instance-info

```
activitypub://instance-info/{domain}
```

Get information about any fediverse instance.

**Parameters:**
- `domain`: Instance domain (e.g., `mastodon.social`)

### remote-followers

```
activitypub://remote-followers/{identifier}
```

Get the followers list of any actor.

**Parameters:**
- `identifier`: Actor's fediverse handle

### remote-following

```
activitypub://remote-following/{identifier}
```

Get the following list of any actor.

**Parameters:**
- `identifier`: Actor's fediverse handle

## MCP Tools

Tools enable interactive operations. See [MCP Tools](MCP-Tools) for detailed documentation.

### discover-actor

Discover and get information about any actor.

**Input Schema:**
```typescript
{
  identifier: string  // Actor's fediverse handle
}
```

**Example:**
```json
{
  "name": "discover-actor",
  "arguments": {
    "identifier": "Gargron@mastodon.social"
  }
}
```

### fetch-timeline

Fetch recent posts from any actor's timeline.

**Input Schema:**
```typescript
{
  identifier: string  // Actor's fediverse handle
  limit?: number      // Number of posts (1-50, default: 20)
}
```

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

### get-instance-info

Get detailed information about any fediverse instance.

**Input Schema:**
```typescript
{
  domain: string  // Instance domain
}
```

**Example:**
```json
{
  "name": "get-instance-info",
  "arguments": {
    "domain": "mastodon.social"
  }
}
```

### search-instance

Search for content on a specific instance.

**Input Schema:**
```typescript
{
  domain: string       // Instance domain
  query: string        // Search query
  type?: string        // "accounts" | "statuses" | "hashtags"
}
```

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

### discover-instances

Find popular fediverse instances.

**Input Schema:**
```typescript
{
  category?: string          // "mastodon" | "pleroma" | "misskey" | etc.
  topic?: string             // Topic or interest
  size?: string              // "small" | "medium" | "large"
  region?: string            // Geographic region or language
  beginnerFriendly?: boolean // Show only beginner-friendly
}
```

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

### recommend-instances

Get personalized instance recommendations.

**Input Schema:**
```typescript
{
  interests: string[]  // List of interests or topics
}
```

**Example:**
```json
{
  "name": "recommend-instances",
  "arguments": {
    "interests": ["technology", "programming", "open source"]
  }
}
```

### health-check

Check the health status of the MCP server.

**Input Schema:**
```typescript
{}  // No parameters
```

**Example:**
```json
{
  "name": "health-check",
  "arguments": {}
}
```

### performance-metrics

Get performance metrics for the MCP server.

**Input Schema:**
```typescript
{
  operation?: string  // Specific operation to get metrics for
}
```

**Example:**
```json
{
  "name": "performance-metrics",
  "arguments": {
    "operation": "discover-actor"
  }
}
```

## MCP Prompts

Prompts provide templates for guided workflows. See [MCP Prompts](MCP-Prompts) for detailed documentation.

### explore-fediverse

Get guidance on exploring the fediverse.

**Arguments Schema:**
```typescript
{
  interests: string      // Your interests or topics
  instanceType?: string  // "mastodon" | "pleroma" | "misskey" | etc.
}
```

### compare-instances

Get help comparing different instances.

**Arguments Schema:**
```typescript
{
  instances: string   // Comma-separated list of domains
  criteria?: string   // Specific criteria for comparison
}
```

### discover-content

Get recommendations for discovering content.

**Arguments Schema:**
```typescript
{
  topics: string        // Comma-separated topics
  contentType?: string  // "people" | "hashtags" | "instances" | "all"
}
```

## Response Formats

### Tool Response

```typescript
{
  content: [
    {
      type: "text",
      text: string  // Result description and data
    }
  ]
}
```

### Resource Response

```typescript
{
  contents: [
    {
      uri: string,
      mimeType: string,
      text: string  // JSON data
    }
  ]
}
```

### Error Response

```typescript
{
  error: {
    code: number,
    message: string
  }
}
```

## Error Codes

- `400` - Invalid request parameters
- `404` - Resource not found
- `429` - Rate limit exceeded
- `500` - Internal server error
- `503` - Service unavailable

## Rate Limiting

Default rate limits:
- **Max requests**: 100 per window
- **Window duration**: 15 minutes (900000ms)
- **Per identifier**: Tracked separately

Configure via environment variables:
```env
RATE_LIMIT_ENABLED=true
RATE_LIMIT_MAX=100
RATE_LIMIT_WINDOW=900000
```

## Validation Schemas

### Actor Identifier

Format: `user@domain.tld`

Example: `Gargron@mastodon.social`

### Domain

Format: Valid domain name

Example: `mastodon.social`

### Query

Format: Non-empty string

Max length: 500 characters

## Next Steps

- **[MCP Resources](MCP-Resources)** - Detailed resource documentation
- **[MCP Tools](MCP-Tools)** - Detailed tool documentation
- **[MCP Prompts](MCP-Prompts)** - Detailed prompt documentation
- **[Examples](Examples)** - Practical usage examples

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

