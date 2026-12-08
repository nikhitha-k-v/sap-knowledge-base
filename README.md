# Centralized SAP Knowledge Base

Curated, license-verified SAP documentation, tutorials, technical references, and ABAP/RAP/CDS code examples consolidated from official SAP GitHub repositories for AI knowledge retrieval.

## Repository Structure

```text
sap-knowledge-base/
├── ABAP/
│   ├── ABAP-Cheat-Sheets/              # SAP-samples/abap-cheat-sheets
│   ├── ABAP-Core-Development/          # sap-tutorials/abap-core-development
│   ├── ABAP-Examples/                  # abap-oo-basics, abap-platform-code-samples-cloud
│   └── ABAP-RAP/                       # abap-platform-rap-opensap, cloud-abap-rap, abap-partner-reference-application
├── Artificial-Intelligence/
│   └── sap-artificial-intelligence/    # SAP-docs/sap-artificial-intelligence
├── BTP/
│   ├── Best-Practices/                 # SAP-docs/btp-best-practices-guide
│   ├── Business-Application-Studio/    # SAP-docs/btp-business-application-studio
│   ├── Cloud-Identity-Services/        # SAP-docs/btp-cloud-identity-services
│   ├── Cloud-Identity-Services-System-Integration-Guide/
│   ├── Cloud-Platform/                 # SAP-docs/btp-cloud-platform
│   ├── Dev-Guidance/                   # sap-tutorials/btp-dev-guidance
│   ├── Developer-Guide/                # SAP-docs/btp-developer-guide
│   └── Fiori-Tools/                    # SAP-docs/btp-fiori-tools
├── Integration/
│   ├── Connectivity/                   # SAP-docs/btp-connectivity
│   └── Integration-Suite/              # SAP-docs/btp-integration-suite
├── S4HANA/
│   └── Reference-Scenarios/            # SAP-samples/abap-platform-refscen-flight
├── SAP-Build/
│   └── Process-Automation/             # sap-tutorials/sap-build-process-automation
├── SAP-Tutorials/                      # sap-tutorials/Tutorials
├── SAPUI5/                             # SAP-docs/sapui5
├── attribution/
│   ├── licenses/                       # Preserved per-repo LICENSE, REUSE.toml, LICENSES/*
│   ├── notices/                        # Preserved NOTICE / API-CALLS-NOTICE files
│   └── source-attributions.md          # Human-readable source & license summary
└── manifests/
    ├── sources.json                    # Per-repository metadata, SHAs, and curation counts
    └── files.json                      # Per-file provenance, license, and review-required manifest
```

## Curation & Licensing Summary

- **Source repositories inspected:** 24 (22 included, 2 excluded/held for license review)
- **Curated knowledge files copied:** 11,454
- **Excluded non-knowledge / boilerplate / asset files:** 26,190
- **Files requiring license review / excluded for restrictive terms:** 51 (`joule-studio`: 13; `sap-build-apps`: 38)

All upstream license files, `REUSE.toml` manifests, `NOTICE` files, and External Product API Call disclaimers are preserved in [`attribution/`](attribution/source-attributions.md). Full file-level provenance is recorded in [`manifests/files.json`](manifests/files.json) and [`manifests/sources.json`](manifests/sources.json).

## Raw Files Readiness

Additional user-supplied SAP PDFs, presentations, and reference documents can be placed in a top-level `raw files/` directory in a subsequent integration step. No placeholder documents have been created.
