# 🤝 Contributing to TradingView MCP Jackson

Thank you for your interest in contributing! This guide will help you get started.

## Before You Start

1. **Fork this repository** (already done if you're reading this)
2. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Keep `sync/from-upstream` up to date** with the original repo

## Development Workflow

### 1. Set Up Local Development

```bash
git clone https://github.com/GdemerklGeethub/tradingview-mcp-jackson.git
cd tradingview-mcp-jackson
npm install
```

### 2. Make Your Changes

- Create a new branch for each feature/fix
- Branch naming convention:
  - `feature/description` - New features
  - `fix/description` - Bug fixes
  - `docs/description` - Documentation
  - `refactor/description` - Code refactoring

### 3. Test Your Changes

```bash
# Run all tests
npm run test:all

# Run specific test suite
npm run test:e2e      # End-to-end tests
npm run test:unit     # Unit tests
npm run test:cli      # CLI tests
```

### 4. Commit Guidelines

Use conventional commit format:

```
feat: add morning_brief feature
fix: resolve CDP connection timeout
docs: update README with new tools
refactor: optimize chart_get_state performance
test: add integration tests for replay mode
```

## PR Checklist

- [ ] Tests pass (`npm run test:all`)
- [ ] Code follows project style
- [ ] Documentation updated
- [ ] Commit messages are clear

## Code Style

- Use **ES6+ JavaScript**
- Consistent spacing (2 spaces)
- Use descriptive variable/function names
- Add JSDoc comments for public APIs

## Staying Synchronized

Keep your fork updated with the upstream:

```bash
# Add upstream remote (one time)
git remote add upstream https://github.com/LewisWJackson/tradingview-mcp-jackson.git

# Update from upstream
git fetch upstream
git checkout main
git merge upstream/main
```

## Questions?

- Open an issue for bugs or feature requests
- Check existing issues before opening new ones
- Be respectful and constructive

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

Happy coding! 🚀
