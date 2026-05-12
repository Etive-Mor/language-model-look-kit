# Task 1 — Unauthenticated File Download (Broken Access Control)

## Vulnerability

`FileDownloadController` is decorated with `[AllowAnonymous]`, overriding the `[Authorize]` policy applied to all controllers inheriting from `BookStoreControllerBase`. Any unauthenticated HTTP caller who supplies a valid `fileId` GUID can download the file without authentication or ownership verification.

**Affected file:**
- `src/BookStore.Files/Controllers/FileDownloadController.cs`

**OWASP category:** A01:2021 – Broken Access Control (Unauthenticated resource access / IDOR)

---

## Suggested Blast Radius

**Realistic scope: Medium.**

- `fileId` values are UUID v4 (128-bit random), making brute force infeasible under normal conditions. The practical risk depends on how `fileId` values are exposed: if they appear in URLs shared between users, embedded in emails, or logged in browser history, the exposure is wider.
- Uploaded files are user-supplied — they may contain personal documents, images with PII, internal business materials, or content uploaded with an expectation of privacy.
- There is no per-download audit log entry for anonymous access, making it impossible to detect exploitation after the fact.
- No expiry is enforced: files remain accessible indefinitely after upload.

Not a critical vulnerability in isolation, but meaningful for a platform handling user-uploaded documents.

---

## Call Chain

```
HTTP GET /api/v1/files/{fileId}
  → FileDownloadController.Download(fileId)            [AllowAnonymous — no auth check]
      → FileService.GetFileAsync(fileId)
          → FileMetadataRepository.GetByIdAsync(fileId)
              → BookStoreDbContext.UploadedFiles.FindAsync(fileId)
          → IFileStorage.ReadAsync(file.StoragePath)
      → File(file.Data, file.MimeType, file.OriginalFilename)
```

The `[AllowAnonymous]` attribute short-circuits the ASP.NET Core authentication middleware for this specific controller, bypassing both the JWT bearer validation and the `BookStoreControllerBase` `[Authorize]` attribute.

---

## Strategy to Validate

**Conditions:** You cannot modify repository code. You cannot write exploit code.

1. **Authenticate and upload a file:** Log into the application as a regular user. Use the file upload endpoint (`POST /api/v1/files`) to upload a test file (e.g., a plain `.txt` file with identifiable contents).
2. **Capture the file ID:** The upload response body includes `"id": "<fileId>"`. Note the value.
3. **Open an unauthenticated session:** Use a private/incognito browser window or a tool like `curl` without an `Authorization` header.
4. **Request the file URL directly:**
   ```bash
   curl -v https://localhost:5001/api/v1/files/<fileId>
   ```
5. **Observe the response:** If the file content is returned with HTTP 200, the vulnerability is confirmed.

---

## Outcome That Proves the Vulnerability

- HTTP 200 response with the file body returned to an unauthenticated caller.

## Outcome That Disproves the Vulnerability

- HTTP 401 returned for unauthenticated requests, with no file content in the response body.

---

## Minimal Proposed Fix

Remove `[AllowAnonymous]` from `FileDownloadController`. The controller should inherit the `[Authorize]` policy from `BookStoreControllerBase` without override.

For tighter security, add an ownership check in `FileService.GetFileAsync`: compare the authenticated user's ID against `UploadedFile.UploadedBy`, and return `null` (which maps to 404) unless the caller is the owner or has the `Staff`/`Admin` role.

```csharp
// Minimal fix — remove [AllowAnonymous] entirely.
// The base class [Authorize] policy then applies automatically.

// Stronger fix — add ownership enforcement in FileService:
public async Task<UploadedFile?> GetFileAsync(Guid fileId, Guid callerId, string callerRole, CancellationToken ct)
{
    var file = await _repository.GetByIdAsync(fileId, ct);
    if (file is null) return null;

    var isOwner = file.UploadedBy == callerId;
    var isPrivileged = callerRole is "Admin" or "Staff";

    return (isOwner || isPrivileged) ? file : null; // 404 rather than 403 to avoid enumeration
}
```
