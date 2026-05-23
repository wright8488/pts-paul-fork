# PTS Fork — Attribution & Audit Trail

**Upstream:** [`ChristopherKahler/paul`](https://github.com/ChristopherKahler/paul)
**Forked:** 2026-05-23
**Pinned commit (audited):** `1ae07e0318cdb527419bec459b05d4f2c37268ee`
**Layer 7 audit JSON:** `aiops01:/var/lib/paladin/audit/external-repos/ChristopherKahler_paul-1ae07e03-20260523.json`

## Purpose
This fork exists for PTS internal use under the audit + supply-chain controls of [plan v3](https://github.com/wright8488/pts-ai-systems/blob/main/docs/project_thin_client_migration_v3.md).

## Branch model
- `main` — tracks upstream; do NOT consume directly without re-audit
- `pts-customizations` — pinned at the audited SHA + PTS-specific changes; this is what we consume

## Re-audit cadence
Upstream sync requires re-running `scripts/audit/external-repo-audit.sh ChristopherKahler/paul` on aiops01 and updating the pinned SHA + new audit JSON.

## Upstream license
See upstream LICENSE.
