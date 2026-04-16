# CONTRIBUTING

Thank you for your interest in contributing to DataForge! This document provides guidelines and instructions for contributing.

## Code of Conduct

By participating, you are expected to uphold a welcoming, respectful, and harassment-free community. All contributors are expected to treat each other with dignity and respect.

## Getting Started

### Prerequisites

- Node.js 20+
- Rust 1.75+
- Git

### Development Setup

```bash
# Clone the repository
git clone https://github.com/irfancode/dataforge.git
cd dataforge

# Install frontend dependencies
npm install

# Run in development mode
npm run tauri dev
```

## Branching Strategy

- `main` — Stable releases
- `develop` — Active development
- `feature/*` — Feature branches
- `fix/*` — Bug fix branches
- `docs/*` — Documentation branches

## Pull Request Process

1. Fork the repository and create your branch from `develop`
2. If you've added code that should be tested, add tests
3. Ensure the test suite passes
4. Update documentation if applicable
5. Submit a pull request with a clear description of changes

## Reporting Issues

Please include:
- DataForge version
- Platform (macOS, Windows, Linux)
- Steps to reproduce
- Expected vs. actual behavior
- Relevant logs or screenshots

## Style Guidelines

- Follow existing code style in the repository
- Write meaningful commit messages
- Keep pull requests focused and small
- Add comments for complex logic

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
