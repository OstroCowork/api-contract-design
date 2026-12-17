# Typed API & DTO Contract Specification (`api-contract-design`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-prompts-7c3aed.svg)](https://marketplace.ostrojs.com/prompts/api-contract-design)
[![Category](https://img.shields.io/badge/Category-engineering-f59e0b.svg)](https://marketplace.ostrojs.com/prompts/api-contract-design)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/prompts/api-contract-design)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fprompts-1f2937.svg)](https://github.com/OstroCowork/api-contract-design)

Designs strict TypeScript DTO interfaces, validation schemas, error codes, and idempotent handler contracts.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`prompt.json`](./prompt.json) | Canonical prompt manifest, variables schema, governance fields, and repository metadata |
| [`PROMPT.md`](./PROMPT.md) | Prompt template instructing typed DTO, validation, and contract design |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Variables & Governance

- **Extension Type:** `prompts` (`engineering`)
- **Publisher Tier:** `official_optional` · **Audience:** `system_only` · **Removable:** `true`
- **Invocation:** `@prompts:api-contract-design`

| Variable | Required | Purpose |
| :--- | :--- | :--- |
| `feature` | Declared in `variables` | Target API feature, IPC channel, or service contract to design and implement |

---

## Structured Prompt Blueprint & Review Criteria (`PROMPT.md`)

1. **Shared TypeScript DTOs**
   - Define shared TypeScript DTOs using `readonly` fields, discriminated unions, and explicit error codes.
2. **Runtime Boundary Validation**
   - Add runtime input validation at the controller / IPC boundary before business logic executes.
3. **Idempotency & Compatibility**
   - Ensure idempotent execution, backward compatibility with existing callers, and clear status responses.

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/prompts/api-contract-design](https://marketplace.ostrojs.com/prompts/api-contract-design)
- **Repository:** [https://github.com/OstroCowork/api-contract-design](https://github.com/OstroCowork/api-contract-design)
- **Issues:** [https://github.com/OstroCowork/api-contract-design/issues](https://github.com/OstroCowork/api-contract-design/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
