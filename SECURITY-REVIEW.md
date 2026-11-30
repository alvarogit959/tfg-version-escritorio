# Basic Security Review and Remediation

## Scope

This quick review focused on administrator/moderator authorization, account-owned actions, and credentials embedded in the backend. It was not a full application security audit.

## Tools and checks used

| Tool | Purpose | Result |
|---|---|---|
| Security-review agent | Read-only static review of role checks, account actions, and backend endpoints | Identified the caller-controlled identity checks documented below |
| `rg` | Locate role checks, user-ID parameters, MongoDB connection configuration, and relevant API handlers | Found the affected handlers and the source-embedded connection string |
| `view` | Inspect backend handlers and frontend call sites in context | Confirmed request identity values were trusted by several operations and traced the affected client calls |
| PowerShell | Start the updated backend on a separate local port with a dummy localhost MongoDB URI; send requests without credentials | All five tested protected requests returned `401` |
| `npm run lint -- --no-fix ...` | Lint the changed backend and frontend files | Passed |
| `npm run build` | Verify the frontend compiles with the session-token changes | Passed; webpack reported bundle-size warnings |
| `git diff --check` | Check patch whitespace | Passed |

No authenticated requests, destructive tests, or connections to the configured cloud database were made.

## Findings and changes

| # | Severity | Affected code | Error found | Change made | Confidence |
|---|---|---|---|---|---|
| 1 | 🔴 CRITICAL | [serverCarmeet.js](./serverCarmeet.js#L137) | The MongoDB connection string, including a credential, was embedded in source. | Removed the value from source. The backend now reads `MONGODB_URI` from the environment and fails clearly if it is missing. Rotate the credential because it may remain in Git history. | 10/10 |
| 2 | 🟠 HIGH | [serverCarmeet.js](./serverCarmeet.js#L999) | Admin and moderator handlers trusted `adminId`/`moderatorId` supplied by the request. | Added expiring, revocable bearer sessions. Admin-only handlers now check the authenticated database user's role; event-management handlers check that user's admin role or event moderator membership. | 10/10 |
| 3 | 🟠 HIGH | [serverCarmeet.js](./serverCarmeet.js#L1062) | Profile and profile-image updates could target another account by changing the user ID in the URL. | Both handlers now require authentication and compare the target ID with the authenticated user's ID before updating or accepting an upload. | 10/10 |
| 4 | 🟠 HIGH | [serverCarmeet.js](./serverCarmeet.js#L1145) | Friend, event-chat, and event-participation handlers trusted user IDs supplied by callers. | The affected handlers now derive the acting user from the session, enforce self-ownership, and check event-chat participant/attendee eligibility. | 9/10 |
| 5 | 🟠 HIGH | [serverCarmeet.js](./serverCarmeet.js#L615) | Route, forum-post, and reply deletion used a request-supplied user ID to decide ownership or admin rights. | Deletion now uses the authenticated user's ID and role for ownership/admin checks. | 9/10 |

## Session and client changes

- Login issues a random bearer token and stores only its SHA-256 hash in MongoDB with a seven-day expiry.
- `requireAuth` validates the bearer token against an unexpired session; logout deletes that session.
- The frontend stores the token, sends it through `apiFetch`/`apiJson`, and verifies restored sessions with `/auth/me`.
- Admin, profile, friend/chat, event participation, and deletion client calls no longer use caller-supplied identity as proof of authorization.
- `.env.example` documents `MONGODB_URI`. The previous database URI was removed from the ignored local `.env.local` rather than reused.

## Smoke-test results and limitations

With the updated source running locally on a separate port and using a dummy localhost MongoDB URI, requests without an `Authorization` header returned:

| Request | Expected | Result |
|---|---:|---:|
| `GET /users` | 401 | 401 |
| `PATCH /users/{synthetic-id}` | 401 | 401 |
| `POST /users/{synthetic-id}/friend-requests` | 401 | 401 |
| `DELETE /routes/{synthetic-id}` | 401 | 401 |
| `DELETE /forum/{synthetic-id}` | 401 | 401 |

These checks verify the unauthenticated boundary only. They do not verify successful login, valid session behavior, ownership rejection for a different authenticated account, or admin/moderator role behavior.

## Required follow-up

1. Rotate the exposed MongoDB credential with the database provider. Removing it from the current source does not remove it from repository history.
2. Put the **new** connection string in the ignored `.env.local` as `MONGODB_URI=...`; do not commit that file or share the value in chat.
3. Restart the backend and test normal login, profile editing, and admin/moderator actions with valid accounts.
