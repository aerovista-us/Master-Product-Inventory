# AeroVista Master Product Inventory

AeroVista-wide product intelligence, GitHub repository audit, NXCore Compose inspection and Vercel/Firebase hosting evidence.

**Portfolio review (2026-12-23): 90 canonical product records in 8 families / 30 collections.** Historical infrastructure census retained separately: 76 NXCore mini.shops folders (2026-10-11), 176 GitHub repositories in the October 12 baseline; 13 incremental verified additions through December 23 (not a fresh full census), 63 Compose projects / 109 running containers (2026-10-11), 10 Vercel projects and 2 Firebase Hosting source-configured targets (not release enumeration).

This repository contains a **self-contained HTML report** generated from the latest accessible AeroVista GitHub repository listing, the Notion canonical Projects product records, and curated GitHub evidence. The dashboard is intended for internal portfolio decisions, not proof that any unverified product is customer-ready.

## Report

- Open `index.html` locally in a browser (no server, API keys, or build required).
- Or serve the repository as static content through approved internal hosting.
- Product, repository, and NXCore local-source CSV exports are available from the report interface.
- Use **Families & Collections** to explore EchoVerse → EchoStories and related product tools; **NXCore mini.shops** lists the scanned local source directories.

## Source of truth

- **Notion**: AeroVista Command Center → Projects (filter Type = Product) is the portfolio tracking authority.
- **GitHub**: Canonical product repositories own code and implementation history.
- **Runtime**: Production deployment, login, payments, physical devices, customer acceptance and release security require separate proof.
- **This repository**: A dated snapshot and review tool, not a replacement authority.

## Files

- `index.html`: Interactive standalone audit/report.
- `assets/report.css`: Presentation and print styles.
- `assets/report.js`: Families and collections, nested EchoStories experiences, product filters, repository audit, runtime tables and CSV exports.
- `data/catalog.js`: Portable inline-loadable snapshot (works with `file://`).
- `data/catalog.json`: Machine-readable snapshot and audit inputs, with products grouped by family and collection.
- `data/app-library-crosswalk.json`: Prepared product-to-AVCC-App-Library mapping manifest; AVCC app IDs remain null until a live read-only export.
- `docs/AVCC-APP-LIBRARY-RECONCILIATION.md`: Safe read-only export, classification, dry-run and approval procedure.
- `data/local-sources.json` and `data/local-sources.js`: Read-only local folder/edition source audit, built for offline use.
- `docs/AUDIT.md`: GitHub source audit, source relationships and product acceptance gates.
- `docs/DEPLOYMENTS.md`: NXCore Compose, Vercel and Firebase evidence at the prior 61-product checkpoint.
- `docs/COLLECTIONS.md`: Eight families, 30 collections, 33 EchoStories folders, six newly cataloged applications and source caveats.
- `scripts/build-data.py`: Validates JSON and refreshes the portable JavaScript dataset.

> Important: an accessible GitHub repository, healthy NXCore container or Vercel READY deployment does not establish end-user workflow acceptance, live protected content, successful payment, recoverability, or commercial readiness. Firebase source-configured Hosting targets are not verified release inventory. Classifications in the repository inventory are evidence-based and may be provisional.

Portfolio review: 2026-12-23. The 90-day review window is 2026-09-24 through 2026-12-23, followed by a second-pass straggler reconciliation. Product records were reconciled against dated Notion records, available GitHub repository metadata/README evidence, and recent project work records. The historical repository/runtime/hosting census was not re-run; the 176-repository October baseline is retained with 13 subsequently verified repository additions, not a full current organization count. Do not infer production acceptance from source commits, local demos, container health or preview deployments.


## Canonical identity and registry crosswalk — 2026-12-23

Every product now has a stable lowercase `id` in `data/catalog.json` and `data/catalog.js`. Existing Notion Projects rows were reconciled by exact title and explicit aliases; 20 missing product rows were created in the canonical Projects data source. The WorkBarter display-title variation is an alias, not a duplicate. AeroVista Messenger V6 was added as an existing Notion product absent from the catalog. Relationships now distinguish shared components, sibling products, derived candidates and platform consumers.

**Important boundary:** Notion Projects is the canonical portfolio/product record source, not proof that AVCC's live Application Library registry is synchronized. The live AVCC registry remains NOT VERIFIED because NXCore and NXCore-Mini were offline during this pass. No production grants, activations or deployments were changed.
