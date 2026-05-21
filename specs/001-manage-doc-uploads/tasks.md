# Tasks: Document Upload and Management

**Input**: Design documents from `/specs/001-manage-doc-uploads/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/document-management-contract.md, quickstart.md

**Tests**: Automated test tasks are not mandated by the specification. This plan emphasizes implementation plus scenario validation tasks from quickstart.

**Organization**: Tasks are grouped by user story so each story can be implemented and validated independently.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on incomplete tasks)
- **[Story]**: User story label (US1, US2, US3, US4)
- Every task includes a concrete file path

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Create baseline project structure and document feature scaffolding.

- [ ] T001 Create document feature task log section in specs/001-manage-doc-uploads/tasks.md
- [ ] T002 Create document contracts index note in specs/001-manage-doc-uploads/contracts/document-management-contract.md
- [ ] T003 [P] Create storage root configuration entries in ContosoDashboard/appsettings.json
- [ ] T004 [P] Create development storage root overrides in ContosoDashboard/appsettings.Development.json
- [ ] T005 Add document feature service registration placeholders in ContosoDashboard/Program.cs

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Implement shared domain, infrastructure abstractions, persistence, and authorization foundations required by all user stories.

**⚠️ CRITICAL**: User story implementation begins only after this phase is complete.

- [ ] T006 Create Document entity model in ContosoDashboard/Models/Document.cs
- [ ] T007 Create DocumentShare entity model in ContosoDashboard/Models/DocumentShare.cs
- [ ] T008 Create DocumentActivityEvent entity model in ContosoDashboard/Models/DocumentActivityEvent.cs
- [ ] T009 Update DbContext sets, relationships, and indexes in ContosoDashboard/Data/ApplicationDbContext.cs
- [ ] T010 Create EF Core migration for document entities in ContosoDashboard/Data/Migrations/*_AddDocumentManagement.cs
- [ ] T011 Define storage abstraction contract in ContosoDashboard/Services/IFileStorageService.cs
- [ ] T012 Define file scanning abstraction contract in ContosoDashboard/Services/IFileScanningService.cs
- [ ] T013 Implement local file storage service in ContosoDashboard/Services/LocalFileStorageService.cs
- [ ] T014 Implement local file scanning service stub for training mode in ContosoDashboard/Services/LocalFileScanningService.cs
- [ ] T015 Create document authorization policy helper in ContosoDashboard/Services/DocumentAccessPolicy.cs
- [ ] T016 Register document services and options in ContosoDashboard/Program.cs

**Checkpoint**: Foundation complete, user story phases can proceed.

---

## Phase 3: User Story 1 - Upload and Organize Documents (Priority: P1) 🎯 MVP

**Goal**: Users can upload supported files with required metadata and receive secure persisted document records.

**Independent Test**: Upload valid/invalid files, verify metadata persistence, verify category/project mapping, and observe clear success/error feedback.

### Implementation for User Story 1

- [ ] T017 [P] [US1] Create upload request/response DTOs in ContosoDashboard/Models/DocumentUploadModels.cs
- [ ] T018 [US1] Define document service contract methods for upload and retrieval basics in ContosoDashboard/Services/IDocumentService.cs
- [ ] T019 [US1] Implement upload workflow (validate -> authorize -> path -> save -> scan -> metadata) in ContosoDashboard/Services/DocumentService.cs
- [ ] T020 [US1] Implement authenticated upload endpoint in ContosoDashboard/Controllers/DocumentsController.cs
- [ ] T021 [US1] Create document upload and my-documents page with progress/status UX in ContosoDashboard/Pages/Documents.razor
- [ ] T022 [US1] Add document upload navigation entry in ContosoDashboard/Shared/NavMenu.razor
- [ ] T023 [US1] Add upload activity event recording for audit trail in ContosoDashboard/Services/DocumentService.cs
- [ ] T024 [US1] Validate Scenario A from quickstart in specs/001-manage-doc-uploads/quickstart.md

**Checkpoint**: User Story 1 is independently functional and demonstrable.

---

## Phase 4: User Story 2 - Browse, Filter, and Search Accessible Documents (Priority: P1)

**Goal**: Users can list, sort, filter, and search only the documents they are authorized to access.

**Independent Test**: With mixed document data, verify sorting/filtering/search and ensure unauthorized documents are excluded.

### Implementation for User Story 2

- [ ] T025 [P] [US2] Create list/search query DTOs in ContosoDashboard/Models/DocumentQueryModels.cs
- [ ] T026 [US2] Implement list and search methods with indexed filters in ContosoDashboard/Services/DocumentService.cs
- [ ] T027 [US2] Implement list and search endpoints in ContosoDashboard/Controllers/DocumentsController.cs
- [ ] T028 [US2] Implement browse/sort/filter/search UI interactions in ContosoDashboard/Pages/Documents.razor
- [ ] T029 [US2] Add service-layer access filtering for all query paths in ContosoDashboard/Services/DocumentAccessPolicy.cs
- [ ] T030 [US2] Add list/search audit events in ContosoDashboard/Services/DocumentService.cs
- [ ] T031 [US2] Validate Scenario B and Scenario C from quickstart in specs/001-manage-doc-uploads/quickstart.md

**Checkpoint**: User Stories 1 and 2 are independently testable and can be demonstrated together.

---

## Phase 5: User Story 3 - Manage Sharing, Access, and Lifecycle (Priority: P2)

**Goal**: Authorized users can share, preview/download, update metadata, replace files, and delete documents with auditability.

**Independent Test**: Share to recipient, verify notifications/shared view, replace metadata/file, and perform authorized delete with hard removal.

### Implementation for User Story 3

- [ ] T032 [P] [US3] Create share/update/replace request models in ContosoDashboard/Models/DocumentManagementModels.cs
- [ ] T033 [US3] Implement share, metadata update, replace, and delete service methods in ContosoDashboard/Services/DocumentService.cs
- [ ] T034 [US3] Implement content streaming (inline/attachment) and lifecycle endpoints in ContosoDashboard/Controllers/DocumentsController.cs
- [ ] T035 [US3] Create shared-with-me page in ContosoDashboard/Pages/SharedDocuments.razor
- [ ] T036 [US3] Add shared documents navigation entry in ContosoDashboard/Shared/NavMenu.razor
- [ ] T037 [US3] Trigger in-app notifications for share and project-document events in ContosoDashboard/Services/NotificationService.cs
- [ ] T038 [US3] Enforce owner/manager/admin delete and replace rules in ContosoDashboard/Services/DocumentAccessPolicy.cs
- [ ] T039 [US3] Record preview/download/share/update/replace/delete audit events in ContosoDashboard/Services/DocumentService.cs
- [ ] T040 [US3] Validate Scenario D and Scenario E from quickstart in specs/001-manage-doc-uploads/quickstart.md

**Checkpoint**: User Story 3 lifecycle and sharing capabilities are independently functional.

---

## Phase 6: User Story 4 - Work in Existing Dashboard Context (Priority: P3)

**Goal**: Document features appear naturally in task, project, and dashboard workflows.

**Independent Test**: Upload/attach from task/project context and verify recent-documents + count indicators on dashboard.

### Implementation for User Story 4

- [ ] T041 [US4] Integrate task-level document attachment/upload entry points in ContosoDashboard/Pages/Tasks.razor
- [ ] T042 [US4] Integrate project documents panel and upload action in ContosoDashboard/Pages/ProjectDetails.razor
- [ ] T043 [US4] Add recent documents widget and document count card in ContosoDashboard/Pages/Index.razor
- [ ] T044 [US4] Extend dashboard aggregate retrieval for recent docs and counts in ContosoDashboard/Services/DashboardService.cs
- [ ] T045 [US4] Add project-context document retrieval helper methods in ContosoDashboard/Services/ProjectService.cs
- [ ] T046 [US4] Validate Scenario F from quickstart in specs/001-manage-doc-uploads/quickstart.md

**Checkpoint**: All user stories are independently functional and integrated into existing workflows.

---

## Phase 7: Polish & Cross-Cutting Concerns

**Purpose**: Finalize operational quality, reporting, documentation, and constitution alignment.

- [ ] T047 [P] Add admin reporting page for upload type/activity/access trends in ContosoDashboard/Pages/DocumentReports.razor
- [ ] T048 Implement reporting queries and projections in ContosoDashboard/Services/DocumentService.cs
- [ ] T049 [P] Update feature usage and constraints documentation in README.md
- [ ] T050 Run full quickstart validation and capture outcomes in specs/001-manage-doc-uploads/quickstart.md
- [ ] T051 Verify constitution compliance checklist for training scope, offline-first behavior, security, and independent testability in specs/001-manage-doc-uploads/plan.md

---

## Dependencies & Execution Order

### Phase Dependencies

- **Phase 1 (Setup)**: No dependencies.
- **Phase 2 (Foundational)**: Depends on Phase 1 and blocks all user story phases.
- **Phase 3 (US1)**: Starts after Phase 2; defines MVP baseline.
- **Phase 4 (US2)**: Starts after Phase 2; depends on foundational models/services and can run after or alongside late US1 UI work.
- **Phase 5 (US3)**: Starts after Phase 2 and after US1 core document service is in place.
- **Phase 6 (US4)**: Starts after US1 and US2 core retrieval/upload flows are available.
- **Phase 7 (Polish)**: Starts after selected user stories are complete.

### User Story Dependencies

- **US1**: No dependency on other user stories.
- **US2**: Depends on foundational document persistence and authorization; independent from US3/US4.
- **US3**: Depends on US1 upload/document lifecycle primitives.
- **US4**: Depends on US1 and US2 capability availability for integrated views.

### Within Each User Story

- Models/DTOs before services.
- Services before endpoints/pages.
- Authorization updates before final validation.
- Validation scenario task completes the story checkpoint.

### Parallel Opportunities

- Setup configuration tasks T003 and T004 can run in parallel.
- Foundational interface tasks T011 and T012 can run in parallel with model tasks T006-T008 after directory setup.
- US1 DTO task T017 can run in parallel with navigation task T022.
- US2 DTO task T025 can run in parallel with policy hardening task T029.
- US3 model task T032 and shared page task T035 can run in parallel.
- Polish documentation/reporting tasks T047 and T049 can run in parallel.

---

## Parallel Example: User Story 3

```bash
Task: "T032 [US3] Create share/update/replace request models in ContosoDashboard/Models/DocumentManagementModels.cs"
Task: "T035 [US3] Create shared-with-me page in ContosoDashboard/Pages/SharedDocuments.razor"
Task: "T036 [US3] Add shared documents navigation entry in ContosoDashboard/Shared/NavMenu.razor"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1 and Phase 2.
2. Complete Phase 3 (US1).
3. Validate Scenario A and ship MVP for core upload/organization.

### Incremental Delivery

1. Add US2 for retrieval/search performance and authorization visibility.
2. Add US3 for sharing and lifecycle management.
3. Add US4 for dashboard/task/project integration.
4. Finish with Phase 7 polish and reporting.

### Parallel Team Strategy

1. Team A: Foundational models/migrations/services.
2. Team B: UI pages and integration points once foundational contracts stabilize.
3. Team C: Authorization/audit/reporting cross-cutting tasks.

---

## Notes

- All checklist tasks use strict format: checkbox, task ID, optional [P], optional [USx], and file path.
- This plan intentionally includes validation tasks mapped to quickstart scenarios instead of mandatory automated test tasks.
- If TDD is later required, add explicit per-story contract/integration test tasks before implementation tasks.
