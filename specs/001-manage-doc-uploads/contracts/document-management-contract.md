# Contract: Document Management Interfaces

## Scope
This contract defines the application-facing interfaces for document upload, retrieval, sharing, and lifecycle operations.

## Authorization Model
- Authentication required for all operations.
- Role and membership-based authorization is enforced at service boundaries.
- Actions use policy outcomes: Allowed or Denied with reason.

## HTTP Endpoint Contract

### POST /documents/upload
- Purpose: Upload one or more files with metadata.
- Request:
  - Content-Type: multipart/form-data
  - Parts:
    - files[] (required, 1..n)
    - title (required)
    - description (optional)
    - category (required)
    - projectId (optional)
    - taskId (optional)
    - tags (optional, comma-delimited)
- Responses:
  - 201 Created with uploaded document summaries.
  - 400 BadRequest for validation failures.
  - 403 Forbidden for authorization failures.
  - 413 PayloadTooLarge for file size violations.
  - 415 UnsupportedMediaType for disallowed file types.

### GET /documents
- Purpose: List accessible documents.
- Query params:
  - sortBy: title | uploadedDate | category | fileSize
  - sortDirection: asc | desc
  - category (optional)
  - projectId (optional)
  - fromDateUtc (optional)
  - toDateUtc (optional)
  - page (optional)
  - pageSize (optional)
- Response:
  - 200 OK with paged list and total count.

### GET /documents/search
- Purpose: Search accessible documents by metadata.
- Query params:
  - q (required)
  - category/project/date filters (optional)
- Response:
  - 200 OK with matching accessible documents.

### GET /documents/{documentId}
- Purpose: Retrieve metadata for a single document.
- Response:
  - 200 OK if authorized.
  - 403 Forbidden if access denied.
  - 404 NotFound if missing.

### GET /documents/{documentId}/content
- Purpose: Stream document for preview or download.
- Query params:
  - disposition: inline | attachment (default attachment)
- Response:
  - 200 OK streamed file with content type and filename.
  - 403 Forbidden if access denied.
  - 404 NotFound if missing.

### PATCH /documents/{documentId}/metadata
- Purpose: Update editable metadata fields.
- Allowed fields:
  - title, description, category, tags
- Response:
  - 200 OK with updated summary.
  - 400/403/404 as applicable.

### POST /documents/{documentId}/replace
- Purpose: Replace stored file while preserving document identity.
- Request:
  - multipart/form-data with replacement file.
- Response:
  - 200 OK with updated metadata.
  - 400/403/404/413/415 as applicable.

### DELETE /documents/{documentId}
- Purpose: Permanently delete an authorized document.
- Response:
  - 204 NoContent on success.
  - 403 Forbidden if access denied.
  - 404 NotFound if missing.

### POST /documents/{documentId}/share
- Purpose: Share a document to users/teams.
- Request body:
  - sharedWithUserIds (optional list)
  - sharedWithDepartments (optional list)
- Validation:
  - At least one target required.
- Response:
  - 200 OK with resulting share entries.
  - 400/403/404 as applicable.

### GET /documents/shared-with-me
- Purpose: List documents shared with current user.
- Response:
  - 200 OK with accessible shared document summaries.

## Service Interface Contract

### IDocumentService
- UploadAsync(actorUserId, uploadRequest, files) -> UploadResult
- ListAsync(actorUserId, listQuery) -> Paged<DocumentSummary>
- SearchAsync(actorUserId, searchQuery) -> Paged<DocumentSummary>
- GetAsync(actorUserId, documentId) -> DocumentDetails
- StreamAsync(actorUserId, documentId, disposition) -> FileStreamResult
- UpdateMetadataAsync(actorUserId, documentId, updateRequest) -> DocumentSummary
- ReplaceFileAsync(actorUserId, documentId, replacementFile) -> DocumentSummary
- DeleteAsync(actorUserId, documentId) -> void
- ShareAsync(actorUserId, documentId, shareRequest) -> IReadOnlyList<DocumentShareResult>
- ListSharedWithMeAsync(actorUserId, listQuery) -> Paged<DocumentSummary>

### IFileStorageService
- UploadAsync(fileStream, storagePath, contentType) -> storedPath
- DownloadAsync(storagePath) -> Stream
- DeleteAsync(storagePath) -> void
- GetUrlAsync(storagePath, expiration) -> string

### IFileScanningService
- ScanAsync(fileStream, fileName, contentType) -> ScanResult

## Event and Notification Contract
- ShareCreated -> notify recipients in-app.
- ProjectDocumentAdded -> notify relevant project members (respect user notification settings).
- DocumentActivityEvent emitted for Upload, Preview, Download, UpdateMetadata, ReplaceFile, Share, Delete.

## Non-Functional Contract Notes
- Search/list endpoints should satisfy <= 2s target for up to 500 accessible documents.
- Upload endpoint should satisfy <= 30s for files up to 25 MB under typical network conditions.
- Preview for supported types should satisfy <= 3s for first render under normal load.
