# MCP Prompts

Prompts provide templates for guided fediverse exploration and discovery. They help structure common workflows and tasks.

## Overview

MCP Prompts are pre-defined templates that guide LLMs through common fediverse exploration tasks. They combine multiple tools and resources to accomplish specific goals.

## Available Prompts

### explore-fediverse

Get guidance on exploring and discovering content in the fediverse.

**Parameters:**
- `interests` (string, required): Your interests or topics you want to explore
- `instanceType` (string, optional): Preferred type of fediverse instance ("mastodon", "pleroma", "misskey", "pixelfed", "peertube", "any")

**Example:**
```json
{
  "name": "explore-fediverse",
  "arguments": {
    "interests": "technology and programming",
    "instanceType": "mastodon"
  }
}
```

**What it does:**
1. Discovers instances matching your interests
2. Recommends specific instances to explore
3. Suggests users to follow
4. Provides tips for getting started

**Use Cases:**
- New to the fediverse
- Looking for communities
- Exploring new topics
- Finding interesting content

### compare-instances

Get help comparing different fediverse instances.

**Parameters:**
- `instances` (string, required): Comma-separated list of instance domains to compare
- `criteria` (string, optional): Specific criteria for comparison (e.g., "size, rules, features")

**Example:**
```json
{
  "name": "compare-instances",
  "arguments": {
    "instances": "mastodon.social, fosstodon.org, hachyderm.io",
    "criteria": "community size and focus"
  }
}
```

**What it does:**
1. Fetches information about each instance
2. Compares key metrics and features
3. Highlights differences and similarities
4. Provides recommendations

**Use Cases:**
- Choosing an instance to join
- Understanding instance differences
- Evaluating communities
- Making informed decisions

### discover-content

Get recommendations for discovering interesting content and people.

**Parameters:**
- `topics` (string, required): Comma-separated topics or subjects you want to explore
- `contentType` (string, optional): Type of content to discover ("people", "hashtags", "instances", "all")

**Example:**
```json
{
  "name": "discover-content",
  "arguments": {
    "topic": "artificial intelligence",
    "contentType": "people"
  }
}
```

**What it does:**
1. Searches for relevant content across instances
2. Identifies interesting users to follow
3. Suggests hashtags to explore
4. Recommends instances focused on the topic

**Use Cases:**
- Finding experts in a field
- Discovering trending topics
- Building a follow list
- Exploring new subjects

## Prompt Workflows

### Workflow 1: New User Onboarding

1. **Use `explore-fediverse`** to find instances matching your interests
2. **Use `compare-instances`** to evaluate top choices
3. **Use `discover-content`** to find people to follow

Example conversation:
> "I'm interested in technology and open source. Help me explore the fediverse."

### Workflow 2: Topic Exploration

1. **Use `discover-content`** to find content about a topic
2. **Use `discover-instances`** tool to find specialized instances
3. **Use `fetch-timeline`** tool to preview content from interesting users

Example conversation:
> "I want to learn about AI and machine learning on the fediverse."

### Workflow 3: Instance Selection

1. **Use `discover-instances`** tool to find candidates
2. **Use `compare-instances`** to evaluate options
3. **Use `get-instance-info`** tool for detailed information

Example conversation:
> "Help me choose between mastodon.social, fosstodon.org, and hachyderm.io."

## Using Prompts in Claude Desktop

Prompts can be invoked naturally in conversation:

> "Use the explore-fediverse prompt to help me find technology communities"

> "Compare mastodon.social and fosstodon.org using the compare-instances prompt"

> "Help me discover AI researchers using the discover-content prompt"

## Prompt Best Practices

1. **Be specific with interests**: Provide detailed interests for better recommendations
2. **Use criteria for comparisons**: Specify what matters to you when comparing
3. **Combine with tools**: Use prompts to guide, then tools for details
4. **Iterate**: Refine your search based on initial results
5. **Explore multiple paths**: Try different prompts for different perspectives

## Custom Workflows

You can create custom workflows by combining prompts and tools:

### Finding a Niche Community

```
1. explore-fediverse (interests: "your niche topic")
2. discover-instances (topic: "your niche topic", size: "small")
3. get-instance-info (for each recommended instance)
4. discover-content (topic: "your niche topic", contentType: "people")
```

### Building a Follow List

```
1. discover-content (topic: "your interest", contentType: "people")
2. discover-actor (for each recommended user)
3. fetch-timeline (for each interesting user)
4. Evaluate and decide who to follow
```

### Evaluating Instance Health

```
1. get-instance-info (domain: "instance.domain")
2. search-instance (domain: "instance.domain", query: "recent activity")
3. health-check (to verify MCP server status)
4. performance-metrics (to check response times)
```

## Prompt Response Format

Prompts return structured guidance in this format:

```json
{
  "messages": [
    {
      "role": "user",
      "content": {
        "type": "text",
        "text": "Prompt-specific guidance and recommendations"
      }
    }
  ]
}
```

## Next Steps

- **[MCP Tools](MCP-Tools)** - Interactive tools for discovery
- **[MCP Resources](MCP-Resources)** - Read-only access to data
- **[Examples](Examples)** - Practical usage examples
- **[Usage Guide](Usage-Guide)** - Comprehensive usage documentation

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

