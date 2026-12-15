<!-- Sync Impact Report
Version change: N/A → 1.0.0
Modified principles: none (initial creation)
Added sections: Core Principles (5), Additional Constraints, Development Workflow, Governance
Removed sections: none
TODOs: none
-->

# gestor-prestecs-aula Constitution

## Core Principles

### I. Strict Technology Stack
The project MUST use only HTML5 semantic markup, modern CSS3 (no external frameworks), and vanilla JavaScript (ES6+). No third-party libraries or frameworks are permitted.

### II. Browser-Only Persistence
All data persistence MUST be handled entirely in the browser using localStorage. No backend services or external databases are allowed.

### III. Code Quality & Clarity
Code MUST be modular with descriptive variable and function names. A strict separation between structure (HTML), styles (CSS), and logic/data (JavaScript) MUST be maintained.

### IV. User Experience
The interface MUST be clean, accessible, responsive, and include clear error validation before any data is saved.

### V. Scope Restriction
Installation of third-party libraries (including React, Bootstrap, jQuery, or any other) is strictly prohibited.

## Additional Constraints
No additional constraints defined.

## Development Workflow
No specific workflow defined.

## Governance
This constitution supersedes all other practices. Amendments require:
- Documentation of the proposed change
- Approval by project maintainers
- A migration plan for existing code
All pull requests and reviews MUST verify compliance with these principles. Complexity MUST be justified. Versioning follows Semantic Versioning (MAJOR.MINOR.PATCH):
- MAJOR: backward-incompatible governance or principle changes
- MINOR: new principles or materially expanded guidance
- PATCH: clarifications, wording, typo fixes

**Version**: 1.0.0 | **Ratified**: 2026-12-15 | **Last Amended**: 2026-12-15