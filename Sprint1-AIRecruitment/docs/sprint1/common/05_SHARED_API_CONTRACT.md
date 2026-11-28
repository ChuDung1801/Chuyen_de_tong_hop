# Shared API contract conventions (Sprint 1 draft)

This is the cross-module contract guideline. Endpoint-specific request/response fields are owned by each member's `API_CONTRACT.md`. Names below are design agreements for upcoming implementation, not a claim that all routes are complete in Sprint 1.

## Transport
- REST over HTTP; JSON for request/response, except file upload uses `multipart/form-data`.
- API base path: `/api` for ASP.NET Core; `/api/v1` for standalone AI Service.
- Frontend calls Backend; it must not connect directly to SQL Server.
- Backend is responsible for authorization, ownership checks, input validation and persistence.

## Common conventions
- Use `camelCase` in JSON payloads; C# types use PascalCase.
- IDs use the type defined by the domain entity; do not convert IDs to display names.
- Datetimes use ISO-8601 UTC, e.g. `2026-11-17T08:00:00Z`.
- List endpoints accept `page` (default 1) and `pageSize` (default 10) when pagination is needed.
- Success responses use the resource DTO or a documented list/page structure.
- Errors use HTTP status codes and a JSON object with a readable `message`; do not expose stack traces or secrets.
- Protected routes use `Authorization: Bearer <JWT>`; role/policy is enforced server-side.

## Module route map (contract ownership)
| Module | Owner | Planned/current route family | Main purpose |
|---|---|---|---|
| Authentication | TV1 | `/api/auth/*` | Register/login and JWT |
| Candidate profile/CV | TV2 | `/api/profiles/*`, `/api/cvs/*` | Profile and CV metadata/upload |
| Company/Job | TV3 | `/api/companies/*`, `/api/jobs/*` | Company and recruitment posts |
| Application/Interview | TV4 | `/api/applications/*`, `/api/jobs/{id}/applications`, `/api/applications/{id}/interviews` | Apply, status and interview |
| AI/Dashboard | TV5 | `/api/ai/*`, `/api/admin/dashboard` | Match/recommendation/summary metrics |

## Cross-module dependencies
- TV4 depends on TV2's CandidateProfile/CV and TV3's Job IDs.
- TV5 depends on the CV metadata/text and published Job description/skills, but receives data through Backend contracts.
- TV3 depends on authenticated, verified Recruiter identity from TV1.
- TV2's CV metadata is the source document reference for TV4 and TV5; the stored file itself must not be exposed as a public path.
