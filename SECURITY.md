# Security Policy

## Security approach

NEXUS Universal is intended to handle personal context and connect to tools. Security, privacy, and user control are core design requirements.

This document describes the intended policy for this public project. It does not certify that a complete security implementation or independent audit has been performed.

## Reporting a vulnerability

Do not publish exploit details, credentials, private data, or sensitive proof-of-concept material in a public issue. Use GitHub's private vulnerability reporting feature if enabled for this repository. If unavailable, contact maintainers through a verified private channel listed on the GitHub profile.

Include a concise description and potential impact, affected version/commit if known, safe reproduction conditions, and suggested mitigation if known. Allow maintainers reasonable time to investigate before public disclosure.

## Secrets and sensitive data

Never commit:
- API keys, access tokens, passwords, private keys, cookies, or session files.
- Personal addresses, phone numbers, identity documents, or private account details.
- Private conversation exports or personal records.
- Production databases, backups, or logs containing sensitive content.
- Proprietary code or third-party material without permission.

Use environment variables or a supported secret manager for local development. Commit only sanitized example configuration such as `.env.example` with placeholder values.

If a secret is accidentally committed, revoke or rotate it immediately. Removing it from the latest commit is insufficient because it may remain in Git history.

## Tool and agent permissions

The intended implementation should use least-privilege permissions; separate read and write operations; require confirmation for external writes, purchases, messages, deletions, and deployments; restrict file access to user-selected locations; apply timeouts, rate limits, and execution boundaries; log tool activity without secrets; and treat model output, retrieved documents, web pages, and tool results as untrusted input.

## External providers

Before sending data to an online model or service, disclose the provider and relevant data flow. Users should be able to choose local-only operation where supported. Third-party terms, privacy policies, quotas, and licenses remain applicable.

## Dependency and release hygiene

- Pin or constrain dependencies where practical.
- Review licenses and known vulnerabilities.
- Avoid executing untrusted scripts during installation.
- Publish checksums for release artifacts where practical.
- Document security limitations and unresolved findings.

## Scope

This policy applies to this repository's project materials. It does not replace the security policies of external providers or dependencies.
