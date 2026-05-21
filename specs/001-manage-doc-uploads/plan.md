# Implementation Plan: Document Upload and Management

**Branch**: `001-manage-doc-uploads` | **Date**: 2026-05-20 | **Spec**: `/specs/001-manage-doc-uploads/spec.md`
**Input**: Feature specification from `/specs/001-manage-doc-uploads/spec.md`

## Summary

Add secure, offline-capable document upload and management to ContosoDashboard, including metadata capture,
search/filter, sharing, preview/download, task/project/dashboard integration, and auditable activity tracking.
The approach uses service-layer authorization, local filesystem storage outside web root, and infrastructure
abstractions (`IFileStorageService`, `IFileScanningService`) to preserve training constraints and future cloud migration paths.

## Technical Context

**Language/Version**: C# 12 on .NET 8 (ASP.NET Core 8, Blazor Server)
**Primary Dependencies**: ASP.NET Core, Entity Framework Core SQL Server, Razor Pages, Bootstrap 5, existing role-based auth stack
**Storage**: SQL Server LocalDB (metadata, sharing, audit) + local filesystem storage outside `wwwroot` for file content
**Testing**: .NET test framework for service/integration coverage + manual workflow validation in Blazor UI
**Target Platform**: Windows local training environment (offline-capable)
**Project Type**: Single web application (`ContosoDashboard/`)
**Performance Goals**: Upload <= 30s for 25 MB files; list/search <= 2s for up to 500 docs; preview <= 3s for supported formats
**Constraints**: Training-first scope, offline-first operation, service-layer authorization enforcement, explicit auditability, no major architecture rewrite
**Scale/Scope**: Organization-internal training use with hundreds of documents per user-facing query scope and role-based multi-user access

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- Training-first scope is preserved and all production-only behavior is clearly labeled.
- Offline-first constraints are met, including local execution and abstraction for infrastructure swaps.
- Security impact is addressed, including authentication/authorization and service-layer data isolation.
- Delivery slices are independently testable with measurable validation criteria.

Status before Phase 0: PASS

## Project Structure

### Documentation (this feature)

```text
specs/001-manage-doc-uploads/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output (/speckit.plan command)
├── data-model.md        # Phase 1 output (/speckit.plan command)
├── quickstart.md        # Phase 1 output (/speckit.plan command)
├── contracts/           # Phase 1 output (/speckit.plan command)
└── tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
ContosoDashboard/
├── Data/
│   └── ApplicationDbContext.cs
├── Models/
│   ├── Document.cs                  # New
│   ├── DocumentShare.cs             # New
│   ├── DocumentActivityEvent.cs     # New
│   └── (existing models)
├── Services/
│   ├── IDocumentService.cs          # New
│   ├── DocumentService.cs           # New
│   ├── IFileStorageService.cs       # New
│   ├── LocalFileStorageService.cs   # New
│   ├── IFileScanningService.cs      # New
│   └── LocalFileScanningService.cs  # New
├── Pages/
│   ├── Documents.razor              # New
│   ├── SharedDocuments.razor        # New
│   ├── Tasks.razor                  # Updated integration
│   ├── ProjectDetails.razor         # Updated integration
│   └── Index.razor                  # Updated dashboard widget/count
├── Controllers/
│   └── DocumentsController.cs       # New authenticated stream endpoints
├── Shared/
│   └── NavMenu.razor                # Updated navigation
└── wwwroot/
  └── (no direct file storage; storage path is outside web root)
```

**Structure Decision**: Single-project web application structure is retained to avoid architectural churn in the
training repository while adding document-specific models, services, pages, and authenticated content endpoints.

## Post-Design Constitution Check

- Training-first scope: PASS. Design keeps local-first implementation and labels migration abstractions explicitly.
- Offline-first architecture: PASS. Local filesystem + LocalDB baseline; cloud migration is implementation-swap only.
- Secure-by-default learning environment: PASS. File access flows through authenticated/authorized service and endpoint boundaries.
- Service-layer authorization/data isolation: PASS. All list/search/content operations require policy checks against user role and project membership.
- Testable incremental delivery: PASS. Design maps cleanly to independent user story slices and quickstart validation.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
