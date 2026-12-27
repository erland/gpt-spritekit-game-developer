# Migration: GPT Byggaren 1.7.1

Base revision: a3933332a859ea3b78f1f723c8ec25abab128af7 (latest release tag v1.2.1). Candidate version: 1.3.0, a minor bump for the new Claude Plugin distribution; project ID unchanged and no gpt- prefix in artifacts.

| Step | Evidence |
|---|---|
| Inventory | One modular skill; 16 knowledge files; existing native reference project |
| Project model | Six peer runtimes, target contract 2; Custom GPT disabled; canonical skill owns all resources |
| Engine | Original 1.7.1 engine self-test passed source, materialization, SHA-256 integrity, installer and smoke build. Existing Python files are packaging/validation tools, not runtime tools; no project Engine ZIP. |
| Distributions | Original engine builds project plus six peer distributions; Claude Plugin manifest and single skill, no router |
| Hygiene | README, PROJECT, STATUS, plan, status YAML, architecture and CI/release updated; removed stale OpenCode skill definition, isolated actual starters; disabled unnecessary Chat engine bundling |
| Delivery | Local package validation, delivery validator and SHA-256 checks; host installation, real GitHub Actions, Xcode and physical playtests pending |

## Source preservation

Canonical core and skill behavior, original instructions, all knowledge files and reference project are byte-for-byte unchanged. Historical GPT Byggaren 1.5 contract, registry, scripts and configuration remain deliberately retained as archival validation evidence; they are not called in active CI/release. The duplicate historical instructions and preserved starter copy are intentional lint warnings. No domain-specific source or native tests removed.

The engine files installed by the canonical installer are unchanged from the installed 1.7.1 engine; CI uses those pinned files, not a floating main/latest dependency. Build tools are not shipped as assistant-required script resources.

## Host limits

Text-first assistance remains available on hosts lacking shell and filesystem. File delivery and native tests need compatible tools. No claim of functional parity or release approval follows solely from structural package validation.
