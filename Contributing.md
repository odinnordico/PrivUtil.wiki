# Contributing

Thank you for your interest in contributing to PrivUtil!

## Getting Started

1. **Fork** the repository on GitHub
2. **Clone** your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/privutil.git
   cd privutil
   ```
3. **Install dependencies**:
   ```bash
   make build
   ```

## Development Workflow

### Create a Branch

```bash
git checkout -b feature/my-awesome-feature
```

### Make Changes

Edit code, add tests, update docs as needed.

### Run Linters

```bash
make lint
```

### Run Tests

```bash
make test
```

### Build

```bash
make build
```

### Manual Testing

```bash
./privutil
# Open http://localhost:8080
```

## Commit Guidelines

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>: <description>

[optional body]
```

**Types:**

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation only
- `style:` Formatting, no code change
- `refactor:` Code change without feature/fix
- `test:` Adding/updating tests
- `chore:` Build, tooling, dependencies

**Examples:**

```bash
git commit -m "feat: Add markdown preview tool"
git commit -m "fix: Handle empty input in JSON formatter"
git commit -m "docs: Update installation guide"
```

## Pull Request Process

1. **Push** your branch:

   ```bash
   git push origin feature/my-awesome-feature
   ```

2. **Open PR** against `main` branch

3. **Fill in** the PR template:
   - Description of changes
   - Related issues
   - Screenshots (for UI changes)

4. **Wait for review** - maintainers will provide feedback

5. **Address feedback** and push updates

6. **Merge** - once approved, your PR will be merged

## Code Style

### Go

- Follow [Effective Go](https://golang.org/doc/effective_go)
- Run `go fmt` and `go vet`
- Add comments for exported functions

### TypeScript/React

- Use functional components with hooks
- Follow existing patterns in codebase
- Add prop types where applicable

### Tests

- Aim for 80%+ coverage
- Use table-driven tests (Go)
- Test edge cases

## Adding New Tools

See [Adding New Features](Adding-New-Features) for a complete guide.

## Reporting Issues

- Use GitHub Issues
- Search for existing issues first
- Include steps to reproduce
- Include environment details

## Questions?

- Check existing issues
- Open a new issue with your question
- Be descriptive and provide context
