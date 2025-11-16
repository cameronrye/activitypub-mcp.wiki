# Troubleshooting

Common issues and solutions for the ActivityPub MCP Server.

## Installation Issues

### Node.js Version Error

**Problem:** Error about Node.js version being too old.

**Solution:**
```bash
# Check your Node.js version
node --version

# Should be 18.0.0 or higher
# Install latest LTS from https://nodejs.org/
```

### NPM Installation Fails

**Problem:** `npm install` fails with errors.

**Solution:**
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

### Permission Errors (macOS/Linux)

**Problem:** Permission denied errors during installation.

**Solution:**
```bash
# Don't use sudo with npm
# Instead, fix npm permissions:
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### PowerShell Execution Policy (Windows)

**Problem:** Scripts cannot be executed in PowerShell.

**Solution:**
```powershell
# Set execution policy for current user
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

## Connection Issues

### MCP Server Not Starting

**Problem:** Server fails to start or crashes immediately.

**Solution:**
1. Check Node.js version: `node --version`
2. Verify installation: `npm list activitypub-mcp`
3. Check for errors: `npm run mcp`
4. Review logs for specific errors

### Claude Desktop Can't Connect

**Problem:** Claude Desktop doesn't see the MCP server.

**Solution:**
1. Verify configuration file location:
   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Windows: `%APPDATA%\Claude\claude_desktop_config.json`
2. Check JSON syntax is valid
3. Restart Claude Desktop completely
4. Check Claude Desktop logs for errors

### WebFinger Discovery Fails

**Problem:** Cannot discover actors or instances.

**Solution:**
1. Check internet connectivity
2. Verify the actor identifier format: `user@domain.tld`
3. Ensure the instance is online and accessible
4. Try a different actor to isolate the issue
5. Check if the instance blocks automated requests

## Runtime Issues

### Rate Limit Exceeded

**Problem:** "Rate limit exceeded" errors.

**Solution:**
```env
# Disable rate limiting for testing
RATE_LIMIT_ENABLED=false

# Or increase limits
RATE_LIMIT_MAX=200
RATE_LIMIT_WINDOW=900000
```

### Slow Response Times

**Problem:** Server responds slowly to requests.

**Solution:**
1. Check network connectivity
2. Try different instances (some may be slow)
3. Reduce request frequency
4. Check performance metrics: `performance-metrics` tool
5. Disable verbose logging: `LOG_LEVEL=error`

### Memory Issues

**Problem:** Server uses too much memory.

**Solution:**
1. Restart the server periodically
2. Reduce concurrent requests
3. Check for memory leaks in logs
4. Update to latest version

## Data Issues

### Actor Not Found

**Problem:** "Actor not found" errors for valid actors.

**Solution:**
1. Verify the identifier format: `user@domain.tld`
2. Check if the actor exists by visiting their profile
3. Try the instance's WebFinger endpoint manually
4. Some instances may block automated discovery

### Empty Timeline

**Problem:** Timeline returns no posts.

**Solution:**
1. Verify the actor has public posts
2. Check if the actor's outbox is accessible
3. Some instances may restrict timeline access
4. Try a different actor to isolate the issue

### Invalid Response Format

**Problem:** Unexpected response format or errors.

**Solution:**
1. Update to latest version: `npm update activitypub-mcp`
2. Check if the instance uses standard ActivityPub
3. Review logs for parsing errors
4. Report issue with instance details

## Configuration Issues

### Environment Variables Not Loading

**Problem:** Configuration changes don't take effect.

**Solution:**
1. Verify `.env` file is in the correct location
2. Check environment variable names are correct
3. Restart the server after changes
4. Use absolute paths if needed

### Logging Not Working

**Problem:** No logs appearing or wrong log level.

**Solution:**
```env
# Set log level explicitly
LOG_LEVEL=debug

# Check logging configuration
# Logs go to stderr by default
```

## Platform-Specific Issues

### Windows Path Issues

**Problem:** Path-related errors on Windows.

**Solution:**
- Use forward slashes in JSON config: `/path/to/file`
- Use absolute paths when possible
- Escape backslashes if needed: `C:\\path\\to\\file`

### macOS Permission Issues

**Problem:** Permission errors on macOS.

**Solution:**
```bash
# Grant terminal full disk access in System Preferences
# Security & Privacy > Privacy > Full Disk Access

# Or fix file permissions
chmod +x scripts/*.sh
```

### Linux Compatibility

**Problem:** Issues on specific Linux distributions.

**Solution:**
1. Ensure Node.js 18+ is installed
2. Install build tools: `sudo apt install build-essential`
3. Check for distribution-specific Node.js packages

## Debugging

### Enable Debug Logging

```env
LOG_LEVEL=debug
```

### Check Server Health

```json
{
  "name": "health-check",
  "arguments": {}
}
```

### View Performance Metrics

```json
{
  "name": "performance-metrics",
  "arguments": {}
}
```

### Test WebFinger Manually

```bash
curl -H "Accept: application/jrd+json" \
  https://mastodon.social/.well-known/webfinger?resource=acct:Gargron@mastodon.social
```

## Getting Help

If you're still experiencing issues:

1. **Check existing issues**: [GitHub Issues](https://github.com/cameronrye/activitypub-mcp/issues)
2. **Search discussions**: [GitHub Discussions](https://github.com/cameronrye/activitypub-mcp/discussions)
3. **Create new issue**: Include:
   - Node.js version
   - Operating system
   - Error messages
   - Steps to reproduce
   - Configuration (without sensitive data)

## Common Error Messages

### "Invalid identifier format"

The actor identifier must be in format: `user@domain.tld`

### "Instance unreachable"

The instance is offline, blocking requests, or doesn't exist.

### "Failed to fetch actor"

The actor doesn't exist or the instance doesn't support WebFinger.

### "Rate limit exceeded"

Too many requests in a short time. Wait or adjust rate limits.

## Next Steps

- **[Configuration](Configuration)** - Configure the server
- **[FAQ](FAQ)** - Frequently asked questions
- **[GitHub Issues](https://github.com/cameronrye/activitypub-mcp/issues)** - Report bugs

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

