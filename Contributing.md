# Contributing

Thank you for your interest in contributing to the ActivityPub MCP Server!

## Ways to Contribute

### Report Bugs

Found a bug? Please report it!

1. Check [existing issues](https://github.com/cameronrye/activitypub-mcp/issues) first
2. Create a new issue with:
   - Clear description of the problem
   - Steps to reproduce
   - Expected vs actual behavior
   - System information (OS, Node.js version)
   - Error messages and logs

### Suggest Features

Have an idea for improvement?

1. Check [existing discussions](https://github.com/cameronrye/activitypub-mcp/discussions)
2. Create a new discussion or issue with:
   - Clear description of the feature
   - Use cases and benefits
   - Potential implementation approach

### Improve Documentation

Documentation improvements are always welcome!

- Fix typos and errors
- Add examples and clarifications
- Improve explanations
- Add missing documentation

### Contribute Code

Ready to write code?

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## Development Setup

### Prerequisites

- Node.js 18.0.0 or higher
- npm or yarn
- Git

### Setup Steps

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/activitypub-mcp.git
cd activitypub-mcp

# Install dependencies
npm install

# Build the project
npm run build

# Run tests
npm run test

# Start the MCP server
npm run mcp
```

### Development Workflow

```bash
# Create a feature branch
git checkout -b feature/amazing-feature

# Make your changes
# ... edit files ...

# Format code
npm run format

# Lint code
npm run lint

# Run tests
npm run test

# Build
npm run build

# Commit changes
git add .
git commit -m "Add amazing feature"

# Push to your fork
git push origin feature/amazing-feature
```

## Code Guidelines

### TypeScript Style

- Use TypeScript for all code
- Enable strict type checking
- Avoid `any` types
- Use meaningful variable names
- Add JSDoc comments for public APIs

### Code Formatting

We use Biome for formatting and linting:

```bash
# Format code
npm run format

# Check formatting
npm run format:check

# Lint code
npm run lint

# Fix linting issues
npm run lint:fix
```

### Testing

- Write tests for new features
- Ensure existing tests pass
- Aim for good code coverage

```bash
# Run all tests
npm run test:all

# Run specific test
npm run test

# Run with coverage
npm run coverage
```

### Commit Messages

Use clear, descriptive commit messages:

```
Add feature: Brief description

Longer explanation of what changed and why.
Include any relevant context or decisions.
```

Examples:
- `Add discover-instances tool`
- `Fix WebFinger discovery for Pleroma instances`
- `Update documentation for rate limiting`
- `Refactor remote client error handling`

## Pull Request Process

### Before Submitting

1. **Update documentation** if needed
2. **Add tests** for new features
3. **Run all tests** and ensure they pass
4. **Format and lint** your code
5. **Update CHANGELOG.md** if applicable

### Submitting

1. **Create a pull request** from your feature branch
2. **Fill out the PR template** completely
3. **Link related issues** if applicable
4. **Request review** from maintainers

### PR Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Refactoring

## Testing
How was this tested?

## Checklist
- [ ] Code follows project style
- [ ] Tests added/updated
- [ ] Documentation updated
- [ ] All tests pass
- [ ] CHANGELOG.md updated
```

## Code Review

### What to Expect

- Maintainers will review your PR
- Feedback may be provided
- Changes may be requested
- Be patient and responsive

### Responding to Feedback

- Address all comments
- Ask questions if unclear
- Make requested changes
- Update the PR

## Project Structure

```
activitypub-mcp/
├── src/                  # Source code
│   ├── mcp-main.ts       # Entry point
│   ├── mcp-server.ts     # MCP server
│   ├── remote-client.ts  # Remote client
│   ├── webfinger.ts      # WebFinger
│   └── validation/       # Schemas
├── tests/                # Tests
├── docs/                 # Documentation
├── scripts/              # Build scripts
└── package.json          # Dependencies
```

## Areas for Contribution

### High Priority

- Additional fediverse platform support
- Performance optimizations
- Error handling improvements
- Test coverage expansion

### Medium Priority

- Documentation improvements
- Example additions
- Tool enhancements
- Resource additions

### Low Priority

- Code refactoring
- Style improvements
- Minor bug fixes

## Getting Help

Need help contributing?

- **Discussions**: [GitHub Discussions](https://github.com/cameronrye/activitypub-mcp/discussions)
- **Issues**: [GitHub Issues](https://github.com/cameronrye/activitypub-mcp/issues)
- **Documentation**: This wiki

## Code of Conduct

### Our Standards

- Be respectful and inclusive
- Welcome newcomers
- Accept constructive criticism
- Focus on what's best for the project

### Unacceptable Behavior

- Harassment or discrimination
- Trolling or insulting comments
- Personal or political attacks
- Publishing others' private information

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

## Recognition

Contributors will be:
- Listed in the project README
- Credited in release notes
- Appreciated by the community

## Next Steps

- **[Development Setup](Development-Setup)** - Detailed setup guide
- **[Architecture](Architecture)** - Understand the codebase
- **[Testing](Testing)** - Testing guidelines

---

Made with ❤️ by [Cameron Rye](https://rye.dev/)

