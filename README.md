# SkyHealthBridge
**Sky Health Bridge Interop Assistant**
AI powered tool for comparing USCDI and USCDI+ data to support federal health agency interoperability.
Overview
Federal health agencies depend on USCDI and USCDI+ datasets to support clinical, public health, research, payment, regulatory, and interoperability work across the HHS ecosystem. As USCDI evolves and USCDI+ expands through the ONC platform, agencies must understand how fields change, how domains differ, and how these updates affect downstream systems.
**Sky Health Bridge Interop Assistant** is a lightweight web application that allows users to upload synthetic USCDI and USCDI+ data files, compare their structures, highlight differences, and receive AI generated explanations and draft mapping recommendations. The goal is to help agencies accelerate data alignment, reduce manual review cycles, and improve readiness for cross system migration.
**Key Features**
Upload two synthetic datasets representing USCDI and USCDI+
Generate structural diffs showing added, removed, modified, or reordered fields
Produce plain language summaries of differences for technical and non-technical users
Flag potential interoperability risks
Generate draft mapping recommendations
Export a CSV file of proposed mappings
Modular architecture for future enhancements like domain-specific packs or ServiceNow integration
**Why This Matters for Federal Health**
Agencies such as ONC, CDC, NIH, FDA, and CMS rely on consistent, clear data structures to support interoperability, reporting, decision support, surveillance, and regulatory operations. This app helps reduce the burden of interpreting evolving datasets and supports future migration activities across USCDI and USCDI+.
**Tech Stack**
Frontend: Simple HTML and JavaScript (AI generated)
Backend: Node.js or Python (AI generated)
AI Tools: Claude Code, ChatGPT Codex, GitHub Copilot
Data: Synthetic JSON examples (no client or proprietary data)
Version Control: GitHub (regular commits required by Sky challenge rules)
Containerization: Docker (added later as optional enhancement)
