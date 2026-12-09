# Contributing to docker-multi-stage-builds

Thank you for your interest in contributing to docker-multi-stage-builds! We welcome contributions from everyone.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/docker-multi-stage-builds.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes
6. Commit your changes: `git commit -m "feat: add your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

## Development Setup

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/docker-multi-stage-builds.git
cd docker-multi-stage-builds

# Enable BuildKit
export DOCKER_BUILDKIT=1
```

## Code Standards

### Dockerfile Style Guide

- Follow [Dockerfile best practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- Use multi-stage builds
- Use specific version tags (not `latest`)
- Use `.dockerignore`
- Minimize layers
- Use non-root user
- Set appropriate permissions

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New template or feature
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Code style changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Example: `feat: add Rust musl template`

### Testing

- Test each template builds successfully
- Run security scans (Trivy)
- Verify image sizes are reasonable
- Test runtime functionality

### Documentation

- Update README.md for new templates
- Add template-specific documentation
- Include usage examples

## Pull Request Process

1. Ensure your PR passes all CI checks
2. Update documentation as needed
3. Add tests for new templates
4. Request review from maintainers
5. Address review comments
6. Maintainers will merge after approval

## Reporting Issues

- Use the issue templates provided
- Provide clear reproduction steps
- Include Docker version and OS details
- Check for existing issues before creating new ones

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Feel free to open a discussion or reach out to the maintainers.