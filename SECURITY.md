# Security Policy — Fox Next Automation Control

## Reporting a Vulnerability

If you discover a security vulnerability in **Automation Control (ACFN)**, please report it responsibly through the official **Fox Next** portal at [https://foxnext.net/](https://foxnext.net/) rather than opening a public GitHub issue with exploit details.

## Security Architecture Highlights

1. **Zero-LLM Credential Isolation (`Chat-to-Config` & Pre-LLM Masking)**
   - Sensitive tokens (channel tokens, API keys, SSH secrets) pasted directly in chat are masked as `[REDACTED_SECRET]` before reaching any LLM provider.
   - Secure configuration cards submit credentials directly over HTTPS into the Fernet-encrypted local/tenant Vault without LLM visibility.
2. **Anti-SSRF Fetch Guard**
   - Agent web retrieval blocks private/loopback IP ranges (`127.0.0.1/8`, `10.0.0.0/8`, `169.254.169.254`, RFC-1918 & link-local CIDRs) and rejects unsafe redirects.
3. **Human-in-the-Loop (HITL) Boundaries**
   - Financial verification, service restarts, and public social publishing require explicit human approval cards or authenticated owner policies.
4. **Encrypted Workspace Migration (`.fnbackup`)**
   - Portable workspace exports are encrypted using Fernet symmetric authenticated encryption derived from user credentials/passphrases.
5. **Strict SSH Bridge Guard**
   - Remote infrastructure/SSH actions over the Desktop Bridge are restricted exclusively to the platform/DevOps agent role and audited before execution.
6. **Public Repository Hygiene**
   - Do not put credentials, private server identifiers, databases or workspace backups in the public repository.

## Before connecting a site or account

Registering a public site or social link does not grant access to a private area or permit replies, publishing or payment actions. Verify the exact domain before configuring a store; authorize supported social actions through the platform. Enter passwords, verification codes and API keys only in their intended account or connection screens, never in public issues.
