# Installation Guide

This guide will help you install and set up the ActivityPub MCP Server on your system.

## Prerequisites

Before installing, ensure you have:

- **Node.js 18.0.0 or higher** (LTS recommended)
- **npm** or **yarn** package manager
- **Git** (for cloning the repository)
- Internet connectivity for federation

## Installation Methods

### Method 1: NPX (Recommended for Quick Start)

The fastest way to get started:

```bash
# Install and run directly with npx
npx activitypub-mcp install
```

This will:
- Download the latest version
- Set up the configuration
- Guide you through Claude Desktop integration

### Method 2: Global Installation

Install globally to use from anywhere:

```bash
# Install globally via npm
npm install -g activitypub-mcp

# Verify installation
activitypub-mcp --version

# Run the MCP server
activitypub-mcp
```

### Method 3: Local Installation

Install as a project dependency:

```bash
# Install locally
npm install activitypub-mcp

# Run via npx
npx activitypub-mcp

# Or add to package.json scripts
```

### Method 4: Clone from Source

For development or customization:

```bash
# Clone the repository
git clone https://github.com/cameronrye/activitypub-mcp.git
cd activitypub-mcp

# Install dependencies
npm install

# Build the project
npm run build

# Run the MCP server
npm run mcp
```

## Platform-Specific Installation

### Windows

**PowerShell:**
```powershell
# Clone and setup
git clone https://github.com/cameronrye/activitypub-mcp.git
cd activitypub-mcp
npm run setup:windows

# Or run PowerShell script directly
.\scripts\setup.ps1
```

**Command Prompt:**
```cmd
git clone https://github.com/cameronrye/activitypub-mcp.git
cd activitypub-mcp
npm run setup
```

**Git Bash:**
```bash
git clone https://github.com/cameronrye/activitypub-mcp.git
cd activitypub-mcp
npm run setup:unix
```

### macOS

```bash
# Clone and setup
git clone https://github.com/cameronrye/activitypub-mcp.git
cd activitypub-mcp
npm run setup:unix

# Or run bash script directly
bash scripts/setup.sh
```

### Linux

```bash
# Clone and setup
git clone https://github.com/cameronrye/activitypub-mcp.git
cd activitypub-mcp
npm run setup:unix

# Or run bash script directly
bash scripts/setup.sh
```

## Automated Setup Scripts

The project includes automated setup scripts that handle:
- Dependency installation
- Environment configuration
- Build process
- Initial testing

**Universal (All Platforms):**
```bash
npm run setup
```

**Platform-Specific:**
```bash
# Windows
npm run setup:windows

# macOS/Linux
npm run setup:unix
```

## Verifying Installation

After installation, verify everything is working:

```bash
# Check version
activitypub-mcp --version

# Run health check
npm run test

# Start MCP server
npm run mcp
```

## Next Steps

- **[Configuration](Configuration)** - Configure the server
- **[Quick Start](Quick-Start)** - Get started with basic usage
- **[Claude Desktop Integration](Claude-Desktop-Integration)** - Integrate with Claude Desktop
- **[Troubleshooting](Troubleshooting)** - Common installation issues

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

