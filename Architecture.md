# Architecture Overview

Learn about the architecture and design of the ActivityPub MCP Server.

## System Architecture

The ActivityPub MCP Server acts as a bridge between LLMs and the Fediverse:

```
┌─────────────┐
│  LLM Client │ (Claude Desktop, MCP Inspector, etc.)
│  (Claude)   │
└──────┬──────┘
       │ MCP Protocol (stdio)
       │
┌──────▼──────────────────────────────────────┐
│     ActivityPub MCP Server                  │
│  ┌────────────────────────────────────────┐ │
│  │  MCP Server Layer                      │ │
│  │  - Resources (read-only data access)   │ │
│  │  - Tools (interactive operations)      │ │
│  │  - Prompts (guided workflows)          │ │
│  └────────────┬───────────────────────────┘ │
│               │                              │
│  ┌────────────▼───────────────────────────┐ │
│  │  Fediverse Client Layer                │ │
│  │  - WebFinger Discovery                 │ │
│  │  - Remote Actor Fetching               │ │
│  │  - Timeline Retrieval                  │ │
│  │  - Instance Discovery                  │ │
│  └────────────┬───────────────────────────┘ │
│               │                              │
│  ┌────────────▼───────────────────────────┐ │
│  │  Support Services                      │ │
│  │  - Health Monitoring                   │ │
│  │  - Performance Tracking                │ │
│  │  - Rate Limiting                       │ │
│  │  - Logging                             │ │
│  └────────────────────────────────────────┘ │
└──────┬───────────────────────────────────────┘
       │ HTTPS
       │
┌──────▼──────────────────────────────────────┐
│     Fediverse (ActivityPub Network)         │
│  - Mastodon instances                       │
│  - Pleroma instances                        │
│  - Misskey instances                        │
│  - Other ActivityPub servers                │
└─────────────────────────────────────────────┘
```

## Core Components

### 1. MCP Server Layer

**File:** `src/mcp-server.ts`

The MCP Server Layer implements the Model Context Protocol specification:

- **Resources**: URI-based read-only data access
- **Tools**: Interactive operations with parameters
- **Prompts**: Template-based guided workflows

**Key Features:**
- Request validation using Zod schemas
- Error handling and reporting
- Rate limiting
- Logging and monitoring

### 2. Fediverse Client Layer

**Files:**
- `src/remote-client.ts` - Remote ActivityPub client
- `src/webfinger.ts` - WebFinger discovery
- `src/instance-discovery.ts` - Instance discovery service

**Responsibilities:**
- Discover actors via WebFinger
- Fetch remote actor data
- Retrieve timelines and posts
- Search instance content
- Discover and recommend instances

### 3. Support Services

**Files:**
- `src/health-check.ts` - Health monitoring
- `src/performance-monitor.ts` - Performance tracking
- `src/logging.ts` - Logging configuration
- `src/config.ts` - Configuration management

**Features:**
- Health status monitoring
- Performance metrics collection
- Structured logging with LogTape
- Environment-based configuration

## Data Flow

### Actor Discovery Flow

```
1. LLM requests actor info via MCP tool
   ↓
2. MCP Server validates request
   ↓
3. WebFinger resolves actor identifier
   ↓
4. Remote client fetches actor data
   ↓
5. Response formatted and returned
   ↓
6. LLM receives actor information
```

### Timeline Fetching Flow

```
1. LLM requests timeline via MCP tool
   ↓
2. MCP Server validates request
   ↓
3. WebFinger resolves actor identifier
   ↓
4. Remote client fetches actor's outbox
   ↓
5. Timeline data retrieved and parsed
   ↓
6. Response formatted and returned
   ↓
7. LLM receives timeline posts
```

## Technology Stack

### Core Technologies

- **TypeScript**: Type-safe development
- **Node.js**: Runtime environment (18+)
- **ESM**: Modern module system

### Key Dependencies

- **@modelcontextprotocol/sdk**: MCP protocol implementation
- **@logtape/logtape**: Structured logging
- **zod**: Schema validation
- **tsx**: TypeScript execution

### Development Tools

- **Biome**: Linting and formatting
- **c8**: Code coverage
- **Astro**: Documentation site
- **Pagefind**: Documentation search

## Project Structure

```
activitypub-mcp/
├── src/                          # Source code
│   ├── mcp-main.ts               # Entry point
│   ├── mcp-server.ts             # MCP server implementation
│   ├── remote-client.ts          # Remote ActivityPub client
│   ├── webfinger.ts              # WebFinger discovery
│   ├── instance-discovery.ts    # Instance discovery
│   ├── health-check.ts           # Health monitoring
│   ├── performance-monitor.ts   # Performance tracking
│   ├── logging.ts                # Logging configuration
│   ├── config.ts                 # Configuration
│   └── validation/               # Validation schemas
│       └── schemas.ts
├── tests/                        # Test files
├── docs/                         # Documentation
├── scripts/                      # Build and setup scripts
├── dist/                         # Compiled JavaScript
└── package.json                  # Dependencies and scripts
```

## Communication Protocols

### MCP Protocol

The server communicates with LLMs using the Model Context Protocol over stdio:

- **Transport**: Standard input/output (stdio)
- **Format**: JSON-RPC 2.0
- **Messages**: Requests, responses, notifications

### ActivityPub Protocol

The server communicates with fediverse instances using ActivityPub:

- **Transport**: HTTPS
- **Format**: JSON-LD (ActivityStreams)
- **Discovery**: WebFinger (RFC 7033)

## Security Features

1. **Input Validation**: All inputs validated with Zod schemas
2. **Rate Limiting**: Configurable rate limits per identifier
3. **Error Handling**: Comprehensive error handling and reporting
4. **Read-Only**: No write operations to prevent abuse
5. **HTTPS Only**: All external requests use HTTPS

## Performance Optimizations

1. **Efficient Fetching**: Minimal data fetching
2. **Response Caching**: Future enhancement for caching
3. **Rate Limiting**: Prevents overwhelming remote servers
4. **Performance Monitoring**: Tracks operation performance
5. **Structured Logging**: Efficient log processing

## Scalability Considerations

The server is designed for single-user LLM integration:

- **Stateless**: No persistent state between requests
- **Lightweight**: Minimal resource usage
- **Configurable**: Adjustable rate limits and logging
- **Extensible**: Easy to add new tools and resources

## Next Steps

- **[Development Setup](Development-Setup)** - Set up development environment
- **[Contributing](Contributing)** - Contribute to the project
- **[API Reference](API-Reference)** - Complete API documentation

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

