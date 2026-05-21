# Data Model: Document Upload and Management

## Entity: Document
- Purpose: Represents file metadata and ownership/access context for a stored file.
- Fields:
  - DocumentId (int, PK)
  - Title (string, required, max 255)
  - Description (string, optional, max 2000)
  - Category (string, required, max 100)
  - Tags (string, optional, max 1000; delimited/tag table future-ready)
  - ProjectId (int, nullable, FK -> Project.ProjectId)
  - TaskId (int, nullable, FK -> TaskItem.TaskId)
  - UploadedByUserId (int, required, FK -> User.UserId)
  - FileNameOriginal (string, required, max 255)
  - FilePath (string, required, max 1024, unique)
  - FileType (string, required, max 255)
  - FileSizeBytes (long, required)
  - IsScanned (bool, required)
  - ScanStatus (string, required, max 50) values: Pending, Clean, Infected, Failed
  - UploadedDateUtc (datetime, required)
  - UpdatedDateUtc (datetime, required)
- Validation rules:
  - Title and Category are mandatory.
  - FileSizeBytes <= 25 MB.
  - FileType and extension must be from allow-list.
  - Category must be one of configured labels.
- Relationships:
  - Many-to-one with User, optional many-to-one with Project and TaskItem.
  - One-to-many with DocumentShare and DocumentActivityEvent.

## Entity: DocumentShare
- Purpose: Grants explicit access to a user or team for a document.
- Fields:
  - DocumentShareId (int, PK)
  - DocumentId (int, required, FK -> Document.DocumentId)
  - SharedByUserId (int, required, FK -> User.UserId)
  - SharedWithUserId (int, nullable, FK -> User.UserId)
  - SharedWithDepartment (string, nullable, max 100)
  - SharedDateUtc (datetime, required)
  - IsActive (bool, required)
- Validation rules:
  - Exactly one target is required: SharedWithUserId or SharedWithDepartment.
  - Duplicate active shares for same document/target are prevented.
- Relationships:
  - Many-to-one to Document.

## Entity: DocumentActivityEvent
- Purpose: Immutable audit trail for document lifecycle and access activity.
- Fields:
  - DocumentActivityEventId (int, PK)
  - DocumentId (int, required, FK -> Document.DocumentId)
  - ActorUserId (int, required, FK -> User.UserId)
  - EventType (string, required, max 50) values: Upload, Preview, Download, UpdateMetadata, ReplaceFile, Share, Delete
  - EventDateUtc (datetime, required)
  - EventDetailsJson (string, optional, max 4000)
- Validation rules:
  - EventType must be from controlled set.
  - Records are append-only (no updates/deletes except retention policy migration).

## Entity: DocumentCategoryReference
- Purpose: Defines approved category labels shown in upload and filter UI.
- Fields:
  - CategoryCode (string, PK, max 50)
  - DisplayName (string, required, max 100)
  - IsActive (bool, required)
  - SortOrder (int, required)
- Validation rules:
  - DisplayName uniqueness.

## Supporting Rule Object: DocumentAccessPolicy (Domain Logic)
- Purpose: Encapsulates decision logic for View, Download, Preview, Edit, Replace, Share, Delete.
- Inputs:
  - Actor role and identity claims.
  - Document ownership and project/task associations.
  - Project membership and share records.
- Output:
  - Permit/deny per action with denial reason for audit and UX feedback.

## State Transitions
- Document scanning lifecycle:
  - Pending -> Clean (file available)
  - Pending -> Infected (file quarantined/rejected)
  - Pending -> Failed (operation aborted; no metadata persistence)
- Document lifecycle:
  - Active -> Deleted (hard delete after confirmation and authorization)
- Share lifecycle:
  - Active -> Inactive (manual revoke or role/membership policy change)

## Index and Query Considerations
- Document indexes:
  - (UploadedByUserId, UploadedDateUtc DESC)
  - (ProjectId, UploadedDateUtc DESC)
  - (Category, UploadedDateUtc DESC)
  - (FilePath) unique
- DocumentShare indexes:
  - (DocumentId, IsActive)
  - (SharedWithUserId, IsActive)
  - (SharedWithDepartment, IsActive)
- Activity indexes:
  - (DocumentId, EventDateUtc DESC)
  - (ActorUserId, EventDateUtc DESC)
