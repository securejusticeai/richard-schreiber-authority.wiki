## SYSTEM ARCHITECTURE

The repository structure follows the July 20, 2026 architectural decision: One repository for one focus of authority. The hub holds the canonical entity, glossary, and cross-domain design layers. Each spoke holds a single domain's operational frameworks and routes to its own platform.

### HUB: RICHARD-SCHREIBER-AUTHORITY

The central authority node. Contains entity declarations, canonical glossary, avatar definitions, track mappings, and agent routing.

**Folders:**
- /agents
- /avatars
- /entity
- /glossary
- /products (Discrepancy flag: this folder was not in the original architectural plan, which specified /proof and /sources. Confirm intended contents before proceeding.)
- /tracks

**Root Files:**
.gitignore, AUTHORITY-CANON.md, CHANGELOG.md, CITATION.cff, CODEOWNERS, LICENSE.md, MANIFESTO.md, README.md, canonical_citation.md, canonical_index.md, credibility.md, footer.md, governance.md

### SPOKE 1: LEGAL-AI-STEWARDSHIP

Operational governance frameworks for legal and organizational AI deployment. Routes to lawfirmaiexpert.com, securejustice.ai, and triallift.com.

**Folders:** /frameworks

**Root Files:**
CHANGELOG.md, CITATION.cff, CODEOWNERS, LICENSE.md, README.md, canonical_citation.md, canonical_index.md, credibility.md, footer.md, governance.md

### SPOKE 2: AUTISM-AI-STEWARDSHIP

Operational frameworks for autism care, Medicaid navigation, and advocacy infrastructure. Routes to the Autism Advocacy Foundation site.

**Folders:** /frameworks

**Root Files:**
CHANGELOG.md, CITATION.cff, CODEOWNERS, LICENSE.md, README.md, autism-care-revolution.md, canonical_citation.md, canonical_index.md, footer.md, governance.md

### SPOKE 3: TRUE-JOURNALISM

Planned third spoke. Repository does not exist yet (confirmed 404). Will house frameworks and authority architecture for journalism and public truth when built.
