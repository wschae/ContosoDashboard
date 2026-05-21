# Research: Document Upload and Management

## Decision 1: Storage and Path Strategy
- Decision: Store uploaded files outside web root in a local training path (for example, AppData/uploads) using GUID-based relative paths `{userId}/{projectId-or-personal}/{guid}.{ext}` generated before metadata persistence.
- Rationale: This preserves offline operation, prevents path traversal and filename collisions, and supports authorization checks through controlled download endpoints.
- Alternatives considered:
  - Store files under wwwroot with direct URLs: rejected due to authorization bypass risk.
  - Persist original filename as storage key: rejected due to collision/path risks.

## Decision 2: Abstraction Boundaries for Cloud Migration
- Decision: Introduce explicit abstractions for storage and scanning with dependency injection: `IFileStorageService` and `IFileScanningService`.
- Rationale: Keeps business logic independent from infrastructure so local implementations can be swapped for cloud or enterprise scanning providers later.
- Alternatives considered:
  - Inline `System.IO` and scanner calls in page handlers/services: rejected due to tight coupling.
  - Defer scanning abstraction until later: rejected because malware checks are a baseline requirement.

## Decision 3: Upload Workflow Ordering
- Decision: Use workflow `validate -> authorize -> generate path -> save file -> scan -> save metadata -> notify` with cleanup rollback for any failure after physical write.
- Rationale: Prevents orphaned DB rows, supports strict error handling, and limits exposure window for unscanned files.
- Alternatives considered:
  - Save metadata before file write: rejected due to orphan records on storage failure.
  - Notify before persistence completion: rejected due to false-positive user notifications.

## Decision 4: Authorization Model
- Decision: Enforce access rules in service layer for all document operations using role and membership checks tied to user identity and project membership.
- Rationale: Matches existing defense-in-depth model and mitigates IDOR risks independent of UI behavior.
- Alternatives considered:
  - UI-only guards: rejected because bypass is possible through direct endpoint/service invocation.
  - Admin-only document access: rejected because it conflicts with collaboration requirements.

## Decision 5: Search and List Performance
- Decision: Persist searchable metadata in relational tables and add indexes for high-frequency filters and sort keys (uploader, project, category, upload date).
- Rationale: Supports sub-2-second list/search targets for typical scope without introducing external search systems.
- Alternatives considered:
  - Full-text engine integration now: rejected as over-scoped for training timeline.
  - Unindexed metadata scans: rejected due to predictable scaling issues.

## Decision 6: Preview and Download Delivery
- Decision: Serve file content through authenticated endpoints with content-disposition mode selected by file type (inline for previews, attachment for downloads).
- Rationale: Centralizes authorization and auditing while enabling browser preview for supported formats.
- Alternatives considered:
  - Signed static URLs from public folder: rejected due to weak local control and mismatch with offline policy.
  - Download-only approach: rejected due to poorer user experience for PDF/image use cases.

## Decision 7: Audit and Notification Events
- Decision: Record immutable activity events for upload, preview, download, metadata update, replace, share, and delete; dispatch in-app notifications for share and project document events.
- Rationale: Satisfies reporting requirements and provides traceability for document lifecycle and access patterns.
- Alternatives considered:
  - Aggregate counters only: rejected because it cannot satisfy audit traceability.
  - Manual reporting from app logs: rejected due to inconsistent queryability.

## Decision 8: Testing Strategy
- Decision: Combine service-layer unit tests for authorization and validation with integration tests for upload/download/search/share flows and manual UX verification for Blazor interaction states.
- Rationale: Balances speed and coverage while validating security-critical behavior and user-facing workflows.
- Alternatives considered:
  - Manual testing only: rejected due to high regression risk.
  - End-to-end-only automation: rejected because root-cause diagnosis is slower for auth/data rules.
