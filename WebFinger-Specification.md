# WebFinger Specification

Understanding WebFinger and how it's used for actor discovery.

## What is WebFinger?

WebFinger (RFC 7033) is a protocol for discovering information about people and resources on the internet using simple identifiers like email addresses.

In the Fediverse, WebFinger is used to discover actor URLs from human-readable identifiers.

## How It Works

### Discovery Flow

```
1. User identifier: user@mastodon.social
   ↓
2. WebFinger query: https://mastodon.social/.well-known/webfinger?resource=acct:user@mastodon.social
   ↓
3. WebFinger response: { "links": [{ "href": "https://mastodon.social/users/user" }] }
   ↓
4. Actor URL: https://mastodon.social/users/user
```

## WebFinger Request

### Endpoint

```
GET https://{domain}/.well-known/webfinger?resource=acct:{user}@{domain}
```

### Headers

```
Accept: application/jrd+json
```

### Example

```bash
curl -H "Accept: application/jrd+json" \
  "https://mastodon.social/.well-known/webfinger?resource=acct:Gargron@mastodon.social"
```

## WebFinger Response

### Format

```json
{
  "subject": "acct:user@domain.tld",
  "aliases": [
    "https://domain.tld/@user",
    "https://domain.tld/users/user"
  ],
  "links": [
    {
      "rel": "self",
      "type": "application/activity+json",
      "href": "https://domain.tld/users/user"
    },
    {
      "rel": "http://webfinger.net/rel/profile-page",
      "type": "text/html",
      "href": "https://domain.tld/@user"
    }
  ]
}
```

### Key Fields

**subject**
- The identifier being queried
- Format: `acct:user@domain.tld`

**aliases**
- Alternative URLs for the resource
- May include profile page URLs

**links**
- Array of related resources
- Each link has `rel`, `type`, and `href`

### Important Link Relations

**self**
- The ActivityPub actor URL
- Type: `application/activity+json`
- This is what we need for ActivityPub

**profile-page**
- The human-readable profile page
- Type: `text/html`

## How This Server Uses WebFinger

### Actor Discovery

```typescript
// Input: user@mastodon.social
// Output: https://mastodon.social/users/user

async function discoverActor(identifier: string) {
  // 1. Parse identifier
  const [username, domain] = identifier.split('@');
  
  // 2. Build WebFinger URL
  const webfingerUrl = `https://${domain}/.well-known/webfinger?resource=acct:${identifier}`;
  
  // 3. Fetch WebFinger response
  const response = await fetch(webfingerUrl, {
    headers: { 'Accept': 'application/jrd+json' }
  });
  
  // 4. Parse response
  const data = await response.json();
  
  // 5. Find ActivityPub link
  const actorLink = data.links.find(
    link => link.rel === 'self' && 
            link.type === 'application/activity+json'
  );
  
  // 6. Return actor URL
  return actorLink.href;
}
```

## Platform Differences

### Mastodon

- Standard WebFinger implementation
- Reliable and well-tested
- Includes profile page links

### Pleroma

- Compatible with Mastodon
- May include additional links
- Generally reliable

### Misskey

- Implements WebFinger
- May have different link structure
- Usually works well

## Error Handling

### Common Errors

**404 Not Found**
- Actor doesn't exist
- Instance doesn't support WebFinger
- Incorrect identifier format

**403 Forbidden**
- Instance blocks automated requests
- Rate limiting
- Access restrictions

**500 Server Error**
- Instance is having issues
- Temporary problem
- Try again later

### Handling in This Server

```typescript
try {
  const actorUrl = await discoverActor(identifier);
} catch (error) {
  if (error.status === 404) {
    throw new Error('Actor not found');
  } else if (error.status === 403) {
    throw new Error('Access denied');
  } else {
    throw new Error('Discovery failed');
  }
}
```

## Best Practices

### 1. Validate Identifiers

Ensure identifiers are in correct format: `user@domain.tld`

### 2. Use Proper Headers

Always include `Accept: application/jrd+json`

### 3. Handle Redirects

Some instances redirect WebFinger requests

### 4. Cache Results

Cache actor URLs to reduce requests

### 5. Respect Rate Limits

Don't make too many WebFinger requests

## Testing WebFinger

### Manual Testing

```bash
# Test Mastodon
curl -H "Accept: application/jrd+json" \
  "https://mastodon.social/.well-known/webfinger?resource=acct:Gargron@mastodon.social"

# Test Pleroma
curl -H "Accept: application/jrd+json" \
  "https://pleroma.site/.well-known/webfinger?resource=acct:user@pleroma.site"

# Test Misskey
curl -H "Accept: application/jrd+json" \
  "https://misskey.io/.well-known/webfinger?resource=acct:user@misskey.io"
```

### Using the Server

```json
{
  "name": "discover-actor",
  "arguments": {
    "identifier": "Gargron@mastodon.social"
  }
}
```

## Identifier Formats

### Standard Format

```
user@domain.tld
```

### URL Format (Not Supported)

```
https://domain.tld/@user
```

### Acct URI (Internal)

```
acct:user@domain.tld
```

## Security Considerations

### 1. HTTPS Only

Always use HTTPS for WebFinger requests

### 2. Validate Responses

Verify response structure and content

### 3. Sanitize Input

Validate and sanitize user identifiers

### 4. Rate Limiting

Implement rate limiting for discovery

## Resources

- **[RFC 7033](https://tools.ietf.org/html/rfc7033)** - WebFinger specification
- **[WebFinger.net](https://webfinger.net/)** - WebFinger information
- **[Mastodon WebFinger](https://docs.joinmastodon.org/spec/webfinger/)** - Mastodon-specific docs

## Next Steps

- **[ActivityPub Specification](ActivityPub-Specification)** - ActivityPub protocol
- **[Architecture](Architecture)** - How this server works
- **[API Reference](API-Reference)** - Server API documentation

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

