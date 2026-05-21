# Quickstart: Document Upload and Management

## Goal
Validate the feature end-to-end in local training mode with offline-compatible dependencies.

## Prerequisites
- .NET 8 SDK installed.
- SQL Server LocalDB available.
- Repository checked out on branch 001-manage-doc-uploads.

## Setup
1. From repository root, move to application folder.
2. Restore and build.
3. Run the app.

```powershell
cd ContosoDashboard
dotnet restore
dotnet build
dotnet run
```

## Login Context
1. Open the application URL.
2. Sign in using a seeded mock user.
3. Use at least two roles during validation:
   - Employee for owner-level operations.
   - Project Manager or Administrator for broader management operations.

## Validation Scenarios

### Scenario A: Upload and metadata
1. Navigate to document upload page/entry point.
2. Upload one supported file with required metadata.
3. Confirm success message and list entry.
4. Upload one invalid file type and verify rejection.
5. Upload one file larger than 25 MB and verify rejection.

Expected:
- Successful uploads are visible with title, category, upload date, file size, and project association.
- Invalid files are blocked with clear error details.

### Scenario B: Browse, filter, search
1. Add multiple documents with mixed categories and project associations.
2. Sort by title/date/category/size.
3. Filter by category and project.
4. Search by title/tag/project/uploader.

Expected:
- Results include only accessible documents.
- Typical response behavior meets <= 2s target for list/search at moderate volume.

### Scenario C: Authorization and isolation
1. Login as user A and upload project-linked and personal docs.
2. Login as user B without matching access.
3. Attempt to list/search/open user A documents.

Expected:
- Unauthorized documents are not visible.
- Direct access attempts are denied.

### Scenario D: Share, notify, and shared-with-me
1. Share a document from owner account to another user.
2. Login as recipient and confirm:
   - In-app notification appears.
   - Shared with Me shows the document.

Expected:
- Sharing creates access for intended recipients only.

### Scenario E: Replace and delete lifecycle
1. Replace an existing document file.
2. Confirm metadata continuity and new file availability.
3. Delete the document with explicit confirmation.
4. Verify file and metadata are no longer retrievable.

Expected:
- Replace keeps document identity but updates file content metadata.
- Delete is permanent and auditable.

### Scenario F: Task/project/dashboard integration
1. Attach/upload from task context.
2. Verify project association is inherited/linked appropriately.
3. Confirm recent documents and document count indicators on dashboard.

Expected:
- Integrated views display correct document data for the current user.

## Audit and Reporting Checks
1. Perform upload/download/share/delete actions.
2. Validate activity events are recorded for each action type.
3. Validate admin report queries can produce:
   - Most uploaded file types.
   - Most active uploaders.
   - Access pattern summaries.

## Performance Smoke Targets
- Upload <= 30s for 25 MB file (typical network).
- List/search <= 2s with up to 500 accessible documents.
- Preview <= 3s for supported formats.

## Troubleshooting
- If database state appears inconsistent during early development, recreate local DB and rerun app seeding.
- If upload succeeds but metadata fails, verify rollback cleanup logic and uniqueness of generated storage paths.
- If authorization fails unexpectedly, verify required identity claims (including department) are present in login flow.
