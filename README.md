# docker-multi-stage-builds

A collection of optimized Docker multi-stage build templates for various languages and frameworks.

## Features

- Multi-stage builds for smaller production images
- Language-specific templates (Python, Node.js, Go, Java, .NET, Rust)
- Security hardening best practices
- Build cache optimization
- SBOM generation support

## Templates Included

| Language | Base Image | Features |
|----------|------------|----------|
| Python | python:3.11-slim | Poetry, pip, virtualenv |
| Node.js | node:20-alpine | npm, yarn, pnpm |
| Go | golang:1.21-alpine | Static linking, CGO disabled |
| Java | eclipse-temurin:21-jdk | Maven, Gradle, jlink |
| .NET | mcr.microsoft.com/dotnet/sdk:8.0 | Self-contained, AOT |
| Rust | rust:1.73-slim | Cargo, musl targets |

## Usage

```bash
# Copy a template to your project
cp templates/python/Dockerfile ./Dockerfile

# Build the image
docker build -t myapp:latest .

# Run the container
docker run --rm myapp:latest
```

## Best Practices Implemented

- ✅ Multi-stage builds (builder → runtime)
- ✅ Non-root user
- ✅ Read-only filesystem
- ✅ Minimal base images (Alpine/Distroless)
- ✅ Dependency caching
- ✅ Health checks
- ✅ Security scanning (Trivy, Syft)
- ✅ SBOM generation (Syft)

## Development

### Prerequisites

- Docker 24+
- BuildKit enabled (`DOCKER_BUILDKIT=1`)

### Testing Templates

```bash
# Test Python template
docker build -f templates/python/Dockerfile -t test-python ./templates/python

# Run security scan
trivy image test-python
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support information.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.