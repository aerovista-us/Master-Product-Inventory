# AeroVista Master Product Inventory — Audit Findings

**Snapshot:** October 11–12 infrastructure baseline with December 23, 2026 product identity and registry reconciliation  
**Scope:** AeroVista-wide, not limited to Opt. Declassified  
**Canonical tracker:** [Notion — Master Product Inventory](https://app.notion.com/p/3f62a204d0c481e39d7ecec55dd67b48)  
**Source owner:** [aerovista-us on GitHub](https://github.com/aerovista-us)

## 1. Executive summary

This audit inventoried **176 accessible GitHub repositories** under the linked AeroVista owner, including `Master-Product-Inventory`. The canonical Notion Projects database contains **89 Type=Product records as of December 23, 2026**, plus the existing Ascension Awaits Type=Project crosswalk. The October 12 baseline had 67 Type=Product records (the preceding October 11 checkpoint had 61): 48 Active, 9 Planning, 3 On Hold, and 1 Completed. Six additions are three Active and three Planning, resulting in an expected count of 51 Active, 12 Planning, 3 On Hold, and 1 Completed; final provider query verification was blocked by the Notion usage limit. The GitHub-only checkpoint was 41; 20 additional independently named tools were located through NXCore Docker and Vercel. See [Runtime and Hosting Audit](DEPLOYMENTS.md) for the deployment snapshot.

**Do not interpret a portfolio Active label as production-ready.** Active means portfolio activity; deployment, paid checkout, private data access, user acceptance, device safety, print quality and operating evidence are independently gated. The source role of a repository is not a release status.

An older human-classified GitHub repo catalog contained **111 entries**, generated **2026-07-09**. We preserved those notes as historical provenance. The old `ACOS`/AeroCore and storefront canonical-source conclusions may have been superseded, so source migrations or archiving must rely on current owner evidence.

## 1a. Deployment-backed portfolio expansion

Read-only examination of NXCore found **63 Compose projects** and **109 running containers**. Connected Vercel returned **10 configured projects**; GitHub Firebase Hosting config documents **two targets** but does not prove deployed release state. Added 20 product records to Notion after confirming distinct app/UI intent. Refer to [DEPLOYMENTS.md](DEPLOYMENTS.md) and the report's Runtime & Hosting view for names, status, limits and source categories.

## 1b. NXCore local source and family audit — October 12

A direct read-only inspection of `/srv/Collab/mini.shops` found **76 top-level source folders**. The `_EchoStory` collection holds **33 visible child folders**, including themed listening experiences, reusable player templates and Time Circuit-related source. Six distinct product/prototype entries were added: EchoValentines, Split-Stems, CDA Public Camera Hub, Moth Emporium, Cupid HUD, and Cindy Santi Apparel Storefront. The portfolio is now grouped into **8 Product Families** and **25 Product Collections**; each product is still one canonical Notion Projects record. A separate EchoStories Program catalogs editions without inflating product counts. See [Families & Collections](COLLECTIONS.md), [source ledger](../data/local-sources.json) and the HTML Families / mini.shops sections.

## 2. Repository disposition

| Current classification | Count | What it means |
|---|---:|---|
| Product source | 39 | Primary mapping to a product record |
| Product related | 11 | Additional/secondary source, consumer or legacy variant linked to a product |
| Content or campaign | 62 | Music, artwork, release pages, branded media, microsites |
| Platform or tooling | 20 | Identity, runtime, shared infrastructure, developer tools, this audit |
| Scaffold or experiment | 22 | Starter code, proofs, experiments, some empty repos |
| Backup or recovery | 8 | Named recovery, exported/backup source |
| Legacy or reference | 5 | Historical product versions or preserved reference work |
| Client project | 3 | Property/customer-specific delivery work |
| Needs review | 6 | Insufficient dependable classification evidence |
| **Total** | **176** | Not 176 products |

See the interactive Repository Audit page for all exact repository names, dispositions, review-depth labels, current product crosslinks and historical classifications.

## 3. Product families

- **Investigations & Field:** BlackIndex, Nightglass, Request Lens, ByteCoreLite, ByteCoreLite-Connect, FieldWatch.
- **Commerce & Marketplaces:** AeroVista Apparel, Art Localized, AV Portrait, Horizon Storefront, Store Console, Profit Compass and AeroVista Social Engine (starter).
- **Local & Community:** CDA Tonight, CDA Fair Day, FireWatch North Idaho, CDA Reading Adventure and Lake Day.
- **Media & Creative:** EchoVerse platform, Phase workstation, EchoStory, Northline Experience, Vault Music Catalog, Style Atlas, Lumina Image Studio, Prism, Cuts, Guitar Studio, Narrator Studio, Branding Kit Organizer, Horizon Tour Builder, Horizon Media Gallery and ByteTag.
- **Publishing & Learning:** Vespera, The Rack, Signal, ByteCast Employee Home, Summit Learning, Time Circuit, Love Is Hard Learning Module, Vespera Publishing Studio and Shift Happens.
- **Operations & Productivity:** AeroVista Operates, BytePad, Daily Brief Builder, AutoBench, LotScope/Pondy Flats, Frontier PTT, RydeSync, App Studio, AeroDeck, Memory Mapping v2, NXCal, Business Suite, Order Timer, Work Orders Mission Control, Pitch Studio and Cyber-Deck.
- **Entertainment:** Ascension Awaits.

Families describe navigation and customer intent, not separate legal entities, separate production hosts, or double-counted products.

## 4. Material findings and priority gates

### P0 — Status accuracy

- Notion Lifecycle remains useful for portfolio activity and staffing but must never imply paid-user readiness.
- Source implementation, unit tests/CI, deployed runtime, authenticated browser test, paid transaction, recovery, and field-device proof are separate statuses.
- The HTML viewer displays lifecycle and a concise evidence tier rather than making fabricated completion percentages.

### P1 — Commerce

- Store Console holds durable AeroVista catalog identity; Square variation/price/payment authority must remain intact.
- Apparel image 404/503, shoe variants, My AeroVista saved pieces, signed My Orders and positive Square checkout are separate gates.
- Horizon checkout is fail-closed until print-provider and product/variation payment verification.

### P1 — Identity and publications

- Vespera and The Rack cannot claim content protection until entitlement grants, revocation, logout and direct-static-file negative tests pass.
- A login redirect does not itself protect independently accessible published files.

### P1 — Runtime and field acceptance

- BlackIndex: repository CI and a local healthy dashboard response were previously observed; persistent deployment provenance and Ollama/browser acceptance need closure.
- Nightglass: source pipeline exists, but the local default service port was not running in the prior direct check; provider integrations and PULSE/dossier production proof remain open.
- Phase: Master Assembly source merge and homepage response are not complete feature/PWA acceptance.
- RydeSync: accepted earlier member/guest browser flows do not close current physical-device and cross-network acceptance.
- LotScope/Pondy: dimensioning, visible/hidden roof edges, print QA and professional/AHJ validation must remain distinct.

### P2 — Repository overlap resolution

| Preferred authority | Related repositories | Decision |
|---|---|---|
| `the-rack` | `therack`, `comic_rack` | v3 reader is the canonical direction; preserve content and routing dependencies |
| `aerovista-catalog-console` | `store`, `av-store` | Catalog console owns IDs; Shop/Commerce/legacy code remain distinct boundaries |
| `bytepad` | `bytepad-web`, `bytepad_studio` | Functional comparison, source lineage, then choose any migrations |
| `lot-assessment` | `PondyFlats` | Workbench solver versus customer drawing packages, not generic duplicates |
| `signal` | `bytecast` | Independent products: publishing reports versus employee learning |
| `lumina-image-studio` | `prism` | Both independently maintained, under one Lumina production-workspace program |
| Platform | `ACOS`, `AeroCore`, `aerovista-core`, `identity-gateway` | Must use current contract authority before claiming repo supersession |

**Do not archive/delete anything solely from this table.** Check deployed dependencies and read-only/provenance consumers first.

## 5. Product candidates not automatically added to Notion

The pass found source artifacts that are not yet independently evidenced as maintained or commercial products:

- `LegendballZ` — playable Bar Skills Challenge prototype with accompanying media.
- `collector_cards` — interactive 3D/holographic card experience.
- `Starchild` — *When Stars Collide* comics content and reader source.
- `field_guide` and `lostbook` — modular/static knowledge and creative field books.
- `billys_big_adventure` — a bespoke trip-planning artifact, not automatically a reusable product.
- `github-repo-catalog` — functioning repository-governance tooling, not automatically a sold software product.

These should be evaluated for distinct brand, customer, owner, billing model, versioning, live service, or strategic internal product status **before** adding records. Creative works and songs may be cataloged as IP/content, not software products.

## 6. Directly inspected evidence versus inferred roles

Audit sources combine:
1. GitHub list of accessible repos (current enumeration).
2. Selected GitHub READMEs, root file trees and known merged/source documentation.
3. Existing Notion Projects records and their most recent reviewed handoffs.
4. July 2026 repository catalog, labeled historical.

Every repo row records a **review depth**:
- `README/source checked`: source or README inspected in recent review.
- `Source structure reviewed`: directory/root inspected in this pass.
- `Historical review only`: July 2026 human classifications carried forward with date.
- `Listing only`: no current human/source confirmation.

Where source is limited, we retained `Needs review` rather than inventing role, launch dates, revenue or deployment status.

### No live acceptance performed by the report builder

This source-audit session did **not** execute production payment, Square webhook, SSO, cloud edge, mobile field device, customer purchase or regulatory/professional approval tests. A repository README saying `production` is a claim requiring separate current acceptance proof.

## 7. Data policy and privacy

The report is designed to be opened locally without network calls. The included product catalog is a curated snapshot of internal Notion metadata, so keep the repo and any hosted copy access-controlled. Do **not** automatically publish a public GitHub Pages deployment with private product notes without a disclosure/security review.

- Runtime configuration, private LAN/Tailscale addresses, tokens and secret files are not required by this static report.
- The linked Notion product record is the change authority for lifecycle, priority, owner and next action.
- The linked GitHub product code is the technical source of truth.
- The on-disk report remains a dated historical snapshot, not a watcher or auto-sync service.

## 8. Maintenance and validation

After updating `data/catalog.json`:

```sh
python3 scripts/build-data.py
python3 scripts/build-data.py --check
node --check assets/report.js
```

Open `index.html` in a modern browser and check Overview, Product Inventory, GitHub Audit, Source Crosswalk, Next Actions, Methodology, Search, filters, detail drawer, CSV export and print/PDF styles.

To reconcile again: query Notion Products, enumerate GitHub owner repositories, inspect new/changed sources, reconcile IDs and canonical repos, update release evidence, then rebuild this static report. Avoid creating a second canonical tracker or erasing unknown review work.

## 9. Requested next improvements

1. Add fields for verified deployed commit, live endpoint, authentication proof, commercial entitlement, version, maintenance owner and recovery path; do not default missing fields to pass.
2. Keep product readiness a separate, auditable state from lifecycle.
3. Add internal-only refresh tooling with governed GitHub/Notion access; no browser-embedded credentials.
4. Run a second review of the six ambiguous repositories, and verify candidate products before expansion beyond the current 41.
5. After formal approval, host an access-controlled read-only report; a private source repo does not mean GitHub Pages is configured.

---

**Audit owner:** AeroVista / Master Product Inventory  
**Prepared:** 2026-10-11  
**Reference:** `data/catalog.json` supplies all machine-readable rows and detailed product notes.

## 90-day portfolio review — 2026-12-23

Review window: **2026-09-24 through 2026-12-23**.

The portable product catalog now contains 77 records. Ten current workstreams were added: AeroVista Command Center, WorkBarter V2, DemandShift CO-001, AeroCoreOS Continuum, AeroVista Help Center, Nexus BrowserWorks, Seraphina Vale, EchoVerse Recovery Toolkit, AeroForge and AeroTrust. Existing Ascension Awaits, RydeSync/Messenger and Summit Learning records were refreshed with later project evidence.

### Material status distinctions

- **WorkBarter V2:** staging candidate; production participant isolation and ledger reconciliation remain P0.
- **DemandShift CO-001:** isolated private demo accepted on NXCore Mini; no public route, customer data, payments or collaborator access authorized.
- **AeroCoreOS Continuum:** FreeBSD 15.1 lab baseline and ZFS snapshots recorded; Native Agent/Go Runtime Manager and product acceptance remain open.
- **AeroVista Help Center:** V1.2 source has 30 guides and reported syntax/catalog/browser preview checks; mobile device, Notion role-denial and deployment acceptance remain open.
- **AeroVista Command Center:** founder sign-in verified and Welcome/release work advanced; final deployed SHA, lifecycle transitions and release evidence remain separate gates.
- **EchoVerse Recovery Toolkit:** V0.6 operational standby; reboot and known-track listening/checksum acceptance remain open.
- **AeroForge:** development validation reported green; permanent worker and release gates remain open.
- **AeroTrust:** step-ca/step-cli installed; custody, encrypted backup/restore, unattended service and reboot proof remain open.
- **Nexus BrowserWorks / Seraphina Vale:** source and candidate development are in progress; do not infer production release from branch work or partial browser smoke tests.
- **Ascension Awaits:** tracked as a project; creative/specification work does not establish a released game.

### Review limits

The repository count (176), local-source folder count (76), Compose project count (63), running-container count (109), Vercel project count (10), Firebase source-configured targets (2), and runtime audit date remain the October 11/12 baseline. They were not re-enumerated during this review. The 90-day review is a portfolio-record reconciliation, not a comprehensive fresh audit of every product's live runtime, customer workflow, authorization, billing, physical-device behavior or production release.

The full product records remain in `data/catalog.js` and `data/catalog.json`. This report remains a dated decision-support snapshot; Notion Projects and canonical product repositories remain the authorities.

## Second-pass app straggler reconciliation — 2026-12-23

The follow-up pass reviewed the November 24 comprehensive systems audit, December 5 portfolio update, Notion product/project records and accessible GitHub repositories/README files. It identified **eight additional app/product records** omitted from the first 90-day update:

| Product | Classification | Evidence boundary |
|---|---|---|
| MyDesk Founder Workspace | Active · P1 | Founder admission and PR merges reported; V1.1 dashboard/document workflows remain open. |
| AV-Setup | Planning · P1 | Read-only preflight and deny-default role foundation; physical enrollment not implemented. |
| SPIN V2 — Division Arcade | Active · P2 | Local play-money app source; V2 identity and release gates open. No real-money wagering or purchases. |
| PhotoReview | Active · P1 | V3.2 deployment reported; public main README still describes V0.1 foundation. Resolve source/version drift. |
| EchoVerse Radio | Active · P1 | Public V1 reported live; physical-device, DNS, account sync and CRM acceptance open. |
| Lumina Card Studio | Active · P2 | V3.2 Signature source/install package reported delivered; clean install and print proof open. |
| VCliq / Lenora Voss Agent Team | Active · P1 | Five-agent V1.1 reported merged; public default README describes a separate fictional character portfolio. Branch/source authority must be reconciled. |
| AeroCoreOS Web Workspace Shell | Active · P0 | Live shell baseline reported; iframe/mobile and exact deployed SHA acceptance remain open. |

**Additional candidate, not promoted to a confirmed standalone product:** Jumper is recorded as a P3 planning candidate because November 18 context identifies it as BytePad-derived, but no dedicated repository, independent workflow or canonical product record was found. Determine whether it is a separate app, a plugin/variant, or a prototype before promoting it.

### Deliberate exclusions / deduplication

- Founder Desk and MyDesk are one product record, not two.
- Commerce API, Catalog Console and Work Orders are platform/service or product-support components already represented by canonical commerce, Store Console and AVCC Work Orders records.
- aerocoreos-web is recorded as the Web Workspace Shell, separate from AeroCoreOS Continuum's FreeBSD runtime.
- The Lenora Voss agent team is kept distinct from the fictional character portfolio described by the public default-branch README; source authority is not yet resolved.
- No standalone EchoVerse Radio repository surfaced; the existing EchoVerse repository is a related platform source, not proof of a separate radio source repository.

The product catalog now contains **86 records**. The historical October repository/runtime census remains unchanged; this straggler review did not re-run a full organization or live-host inventory.

## Additional source-level stragglers — 2026-12-23

A deeper pass through the December 4 status register, December 16 development summary, private ItemVista README and EchoVerse engineering records found three more entries:

| Product | Classification | Evidence boundary |
|---|---|---|
| ItemVista — Visual Inventory Intelligence | Planning · P1 | Private repo V0.5 worker-development checkpoint; isolated fixture tests passed; production admission and case migration not performed. Shares a reusable PhotoReview UI but is a separate inventory app. |
| EchoVerse Android Player & Android Auto | Active · P1 | Native Kotlin/Media3 app and backend test/build evidence recorded; physical Samsung/DHU and vehicle acceptance remain open. |
| Token Vault | Planning candidate · P3 | Local token-management demo reported; source, secure-storage design and security acceptance not verified. |

### Other items deliberately not counted as separate products

- Guided Ascent is treated as a Summit Learning onboarding experience, not a separate application until it has independent product ownership and release boundaries.
- StageDeck/Visualizer and Mini-Shop Player remain historical or component-level audio tooling references; no current canonical source or separate accepted workflow was established.
- The ItemVista repository contains a synthetic-fixture PhotoReview UI package. It does not replace the private operational PhotoReview project or establish that the reported V3.2 deployed system can be reproduced from public source.

The catalog now contains **90 records** including explicit candidate records. Counts include products and bounded app candidates; they do not represent 89 production-ready applications.

## Canonical product identity and registry crosswalk — 2026-12-23

- Stable product IDs are the immutable `products[].id` slugs in the inventory. IDs are not recycled; historical display-name variants are kept as aliases.
- Reconciled the canonical Notion Projects data source (`collection://794b7873-7d2d-41ca-9896-0432cd83e785`) against the inventory. Created 20 missing Type=Product records, matched existing product rows, and retained Ascension Awaits as its existing Type=Project row rather than duplicating it.
- WorkBarter's `&` versus `and` title difference is an alias to the same canonical ID.
- Added AeroVista Messenger V6 as an inventory product because an existing Notion Type=Product row had no matching inventory entry.
- Added explicit relationship edges for PhotoReview/ItemVista shared UI, AeroCoreOS shell/Continuum sibling products, Jumper/BytePad candidate lineage, EchoVerse Radio/Android platform consumption, AeroForge/AeroTrust planned signing integration, and the Lenora Voss source-authority discrepancy.
- The Notion Projects database is the canonical portfolio registry. The live AVCC Application Library runtime is a separate operational registry and remains **NOT VERIFIED**. NXCore and NXCore-Mini were offline in Desktop Commander at the time of this audit. No live registry read/write, access grant, app activation, deployment, or production change was performed.
- Expected result after Notion writes: 89 Type=Product records plus the existing Ascension Awaits Type=Project crosswalk; the catalog contains 90 product records including Messenger V6.


## Incremental repository crosswalk correction — 2026-12-23

CI identified that several newly referenced product repositories were not represented in the October 176-repository baseline. Added 13 verified repository metadata records to the repository catalog after checking GitHub repository metadata and, where available, default-branch README content. The repository catalog now contains 189 entries (176 historical baseline + 13 incremental additions); this is not a full current organization census. `AeroVista Command Center (AVCC)` maps to canonical source repository `ACOS`; the nonexistent `aerovista-command-center` repository reference was removed. Repositories without a root README are marked listing-only. Lenora Voss default-branch README remains a fictional character portfolio and does not prove the agent-team branch source authority.
