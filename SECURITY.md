# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take security vulnerabilities seriously. If you discover a security vulnerability in any of our Docker templates, please report it responsibly.

### How to Report

**Please do NOT report security vulnerabilities through public GitHub issues.**

Instead, please email us at **security@rasimaghayev.com** with:

1. Description of the vulnerability
2. Affected template(s)
3. Steps to reproduce
4. Potential impact
5. Any suggested fixes

We will acknowledge receipt within 48 hours and provide a more detailed response within 7 days.

### Disclosure Process

1. Vulnerability reported privately
2. We validate and assess the impact
3. We develop and test a fix
4. We release updated templates
5. We publicly disclose after users have time to rebuild

## Security Best Practices for Templates

- Use minimal base images (Alpine, Distroless, scratch)
- Run as non-root user
- Use read-only root filesystem
- Drop all capabilities
- Scan images with Trivy/Syft
- Generate SBOMs with Syft
- Pin base image digests
- Update base images regularly (Dependabot enabled)

## Scope

This security policy applies to all templates in the docker-multi-stage-builds repository.