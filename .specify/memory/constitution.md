<!--
  Sync Impact Report:
  Version change: 2.0.0 → 2.1.0
  Modified principles: None
  Added sections: Core Principles (II. Test-Driven Development)
  Removed sections: None
  Templates requiring updates:
    ✅ tasks-template.md - Updated to reflect mandatory TDD requirement (tests no longer optional)
    ✅ plan-template.md - Constitution Check section already references constitution generically
    ✅ spec-template.md - No direct constitution references to update
    ✅ checklist-template.md - No direct constitution references to update
  Follow-up TODOs: None
-->
# Specify Constitution

## Core Principles

### I. Library-First

Every feature in Specify MUST begin its existence as a standalone library.
No feature shall be implemented directly within application code without
first being abstracted into a reusable library component.

**Rationale**: This principle ensures that all functionality is designed
for reusability, testability, and clear separation of concerns from the
outset. By mandating library abstraction before implementation, we prevent
technical debt from tightly-coupled application code and enable independent
testing, versioning, and composition of features.

### II. Test-Driven Development

All implementation MUST follow strict Test-Driven Development. No
implementation code shall be written before:
1. Unit tests are written
2. Tests are validated and approved by the user
3. Tests are confirmed to FAIL (Red phase)

**Rationale**: Test-Driven Development ensures that code is written to
meet explicit requirements, reduces defects through early validation, and
provides a safety net for future refactoring. By mandating tests-first
approach, we prevent implementation drift from requirements and ensure
all code has corresponding test coverage from the start.

## Governance

The Specify Constitution defines the non-negotiable principles that govern
all development work within this project. These principles MUST be followed
for all features and implementations.

**Amendment Procedure**: Constitution amendments require:
1. Documentation of the proposed change and rationale
2. Update to this file with version increment following semantic versioning
3. Validation that all dependent templates and documentation remain consistent
4. Update of the Sync Impact Report in this file's header comment

**Versioning Policy**: 
- **MAJOR**: Backward incompatible governance/principle removals or redefinitions
- **MINOR**: New principle/section added or materially expanded guidance
- **PATCH**: Clarifications, wording, typo fixes, non-semantic refinements

**Compliance Review**: All implementation plans and feature specifications
MUST include a Constitution Check section that verifies compliance with all
applicable principles. Any violations MUST be documented with justification
in the Complexity Tracking section of the implementation plan.

**Version**: 2.1.0 | **Ratified**: 2025-11-04 | **Last Amended**: 2025-11-05
