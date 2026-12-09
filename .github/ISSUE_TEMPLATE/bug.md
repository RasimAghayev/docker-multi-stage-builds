---
name: Bug Report
about: Create a report to help us improve
title: '[BUG] '
labels: bug
assignees: ''
---

## Bug Description

A clear and concise description of what the bug is.

## Affected Template

Which template is affected? (e.g., python/Dockerfile, node/Dockerfile, etc.)

## Steps to Reproduce

1. Build the image: `docker build -f templates/<template>/Dockerfile -t test .`
2. Run the container: `docker run --rm test`
3. Observe error

## Expected Behavior

A clear and concise description of what you expected to happen.

## Actual Behavior

A clear and concise description of what actually happened.

## Environment

- **Docker Version**: [e.g., 24.0.7]
- **OS**: [e.g., Ubuntu 22.04, Windows 11, macOS 14]
- **Architecture**: [e.g., amd64, arm64]
- **BuildKit**: [enabled/disabled]

## Build Output

```bash
# Paste relevant build output here
```

## Additional Context

Add any other context about the problem here.

## Possible Solution

If you have suggestions for a fix, please describe them here.