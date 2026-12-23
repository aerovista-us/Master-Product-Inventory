# AVCC Application Library Reconciliation — Prepared Crosswalk

**Prepared:** 2026-12-23  
**Status:** PREPARED / NOT APPLIED  
**Input:** `data/app-library-crosswalk.json`

## Important identity boundary

The Master Product Inventory's `product_id` is the canonical portfolio identity. AVCC's operational Application Library may have a separate `app_id`, registration ID, launch URL, release ID, or capability contract. **Do not assume those identifiers are equal.** The manifest deliberately leaves `avcc_app_id` null until a live registry export is obtained.

## Current evidence

- 90 canonical product records, 8 families, 30 collections.
- 89 Notion Projects rows are Type=Product; Ascension Awaits remains its existing Type=Project crosswalk.
- Stable `Canonical Product ID` values are mirrored into the Notion Projects database.
- Product-to-repository crosswalk validates against 189 repository catalog entries (176 October baseline + 13 incrementally verified repositories; not a full current organization census).
- Live AVCC Application Library status remains NOT VERIFIED. NXCore and NXCore-Mini were offline during this pass.

## Read-only collection procedure

When NXCore/AVCC access is restored, export only the current registry metadata. Do not write or mutate it during discovery. Capture, where present:

- AVCC `app_id` / registration ID and display name
- canonical source repository, branch, release SHA or immutable artifact digest
- application lifecycle, visibility, launch URL and enabled/disabled state
- account/identity client ID, admission state, owner and allowed roles/capabilities
- related service IDs, dependencies, health/readiness evidence and last verified timestamp

Exclude credentials, tokens, private client data, user session material and secrets.

## Crosswalk classification

Classify each record as exactly one of:

1. **Exact match** — app ID and source/release provenance identify the same maintained application.
2. **Missing in AVCC** — a product record has no live operational registry entry.
3. **Stale/duplicate** — multiple registry entries point to the same canonical source/product; retain all evidence and propose one canonical mapping.
4. **Orphaned registry entry** — live app entry has no product identity or approved component/service classification.
5. **Source/identity conflict** — same display name but different repositories, release SHAs, owners or app identities.

Display-name similarity alone is never sufficient for automatic matching.

## Dry-run and approval gates

- Produce a diff only; do not import or update the live registry automatically.
- Preserve existing AVCC app IDs and launch identities.
- Do not grant roles, enable visibility, publish routes, or change app lifecycle as a side effect of matching.
- Resolve source conflicts and aliases with the product owner.
- After explicit approval, apply metadata-only corrections in a bounded change set.
- Read back the registry and run positive/negative authorization tests using at least two identities.
- Verify app launch, logout/revocation, and rollback. Record the deployed SHA and evidence.

## Relationship hints

The manifest includes reviewed relationships for shared PhotoReview UI/ItemVista, AeroCoreOS Web/Continuum sibling products, BytePad/Jumper candidate lineage, EchoVerse platform consumers, AeroForge/AeroTrust planned signing integration, and the unresolved Lenora Voss source branch. Treat these as crosswalk hints, not live registry facts.
