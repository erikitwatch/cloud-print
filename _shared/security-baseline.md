---
description: security rules every design, ticket and client change must meet
status: draft
---
# Security baseline

1. Tenant isolation: every query, queue and storage path is scoped to one tenant id.
2. Connectors authenticate with a per-connector credential that can be revoked alone.
3. Documents in transit are encrypted; stored documents are deleted after printing or after a short retention window (set in `03_design`).
4. Operators sign in with MFA; end users sign in through their tenant's identity provider where one exists.
5. No secrets in the repo. Records name the secret in the broker, never its value.
6. Firmware and on-printer apps change only through a model card's tested procedure with a rollback.

Check: a design or ticket passes when it states how each rule above is met or why it does not apply.
