# ActivityPub Specification

Understanding the ActivityPub protocol and how it's used in this server.

## What is ActivityPub?

ActivityPub is a W3C standard protocol for decentralized social networking. It enables different social media platforms to communicate and share content with each other.

## Key Concepts

### Actors

Actors are entities that can perform activities. In social networks, actors are typically users.

**Actor Types:**
- `Person` - Individual users
- `Group` - Groups or communities
- `Organization` - Organizations
- `Service` - Automated services
- `Application` - Applications

**Actor Properties:**
- `id` - Unique identifier (URL)
- `type` - Actor type
- `preferredUsername` - Username
- `name` - Display name
- `summary` - Bio/description
- `inbox` - Inbox URL
- `outbox` - Outbox URL
- `followers` - Followers collection URL
- `following` - Following collection URL

### Activities

Activities represent actions performed by actors.

**Common Activity Types:**
- `Create` - Creating new content
- `Update` - Updating existing content
- `Delete` - Deleting content
- `Follow` - Following another actor
- `Like` - Liking content
- `Announce` - Sharing/boosting content

### Objects

Objects are things that activities are performed on.

**Common Object Types:**
- `Note` - Short text post (like a tweet)
- `Article` - Long-form content
- `Image` - Image content
- `Video` - Video content
- `Audio` - Audio content

### Collections

Collections are ordered or unordered sets of objects.

**Collection Types:**
- `Collection` - Unordered collection
- `OrderedCollection` - Ordered collection
- `CollectionPage` - Page of a collection
- `OrderedCollectionPage` - Page of an ordered collection

## How This Server Uses ActivityPub

### Read-Only Client

This server is a **read-only client** that:
- Fetches public actor data
- Retrieves public timelines
- Accesses public collections
- Does NOT create, update, or delete content

### Discovery Process

1. **WebFinger Discovery**
   - Resolve actor identifier to actor URL
   - Use WebFinger protocol (RFC 7033)

2. **Actor Fetching**
   - Fetch actor data from actor URL
   - Parse ActivityPub JSON-LD

3. **Timeline Retrieval**
   - Access actor's outbox URL
   - Fetch ordered collection of activities

### Supported Platforms

The server works with any ActivityPub-compliant platform:

- **Mastodon** - Microblogging
- **Pleroma** - Lightweight microblogging
- **Misskey** - Feature-rich microblogging
- **PeerTube** - Video sharing
- **Pixelfed** - Photo sharing
- **Lemmy** - Link aggregation
- **WriteFreely** - Blogging
- **And many more**

## ActivityPub Endpoints

### Actor Endpoint

```
GET https://instance.domain/users/{username}
Accept: application/activity+json
```

**Response:**
```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "id": "https://instance.domain/users/username",
  "type": "Person",
  "preferredUsername": "username",
  "name": "Display Name",
  "summary": "Bio text",
  "inbox": "https://instance.domain/users/username/inbox",
  "outbox": "https://instance.domain/users/username/outbox"
}
```

### Outbox Endpoint

```
GET https://instance.domain/users/{username}/outbox
Accept: application/activity+json
```

**Response:**
```json
{
  "@context": "https://www.w3.org/ns/activitystreams",
  "id": "https://instance.domain/users/username/outbox",
  "type": "OrderedCollection",
  "totalItems": 100,
  "first": "https://instance.domain/users/username/outbox?page=1"
}
```

### Followers/Following Endpoints

```
GET https://instance.domain/users/{username}/followers
GET https://instance.domain/users/{username}/following
Accept: application/activity+json
```

## JSON-LD Context

ActivityPub uses JSON-LD for semantic data:

```json
{
  "@context": [
    "https://www.w3.org/ns/activitystreams",
    "https://w3id.org/security/v1"
  ]
}
```

## Content Types

### Request Headers

```
Accept: application/activity+json
Accept: application/ld+json; profile="https://www.w3.org/ns/activitystreams"
```

### Response Headers

```
Content-Type: application/activity+json
Content-Type: application/ld+json; profile="https://www.w3.org/ns/activitystreams"
```

## Platform Differences

### Mastodon

- Uses standard ActivityPub
- Adds custom properties for features
- Well-documented API

### Pleroma

- Lightweight implementation
- Compatible with Mastodon API
- Some custom extensions

### Misskey

- Feature-rich implementation
- Custom object types
- Unique federation approach

## Best Practices

### 1. Use Proper Headers

Always include `Accept: application/activity+json` header.

### 2. Follow Redirects

Some instances redirect to canonical URLs.

### 3. Handle Errors

Not all instances implement ActivityPub identically.

### 4. Respect Rate Limits

Don't overwhelm instances with requests.

### 5. Cache Appropriately

Cache actor data to reduce requests.

## Resources

- **[ActivityPub Specification](https://www.w3.org/TR/activitypub/)** - Official W3C spec
- **[ActivityStreams Vocabulary](https://www.w3.org/TR/activitystreams-vocabulary/)** - Object types
- **[Mastodon API Docs](https://docs.joinmastodon.org/)** - Mastodon-specific docs
- **[Fediverse.info](https://fediverse.info/)** - General fediverse information

## Next Steps

- **[WebFinger Specification](WebFinger-Specification)** - Actor discovery
- **[Architecture](Architecture)** - How this server works
- **[API Reference](API-Reference)** - Server API documentation

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

