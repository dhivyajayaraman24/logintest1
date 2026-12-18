# Architecture Requirements Document (ARD)

## Document Metadata

- **Product/Application:** Internal test sign-in for the existing application
- **Version:** 1.0

---

## 1. Architecture Summary

Integrate a React sign-in form and protected confirmation page into the existing application. FastAPI validates the fixed test credential pair from server-only configuration and issues an opaque browser-session cookie backed by process-local memory. This lets developers and QA verify sign-in, refresh, and sign-out without introducing a database or a production authentication system.

Reuse the existing local and restricted QA deployments. The browser uses one origin for the React pages and FastAPI APIs. The same application artifact can run in all environments, but only explicitly enabled local and QA deployments expose the test routes. Production and unrecognized environments deny them even if the enable flag is set.

## 2. Architecture Drivers

- PRD-FR-001 — Verify sign-in end to end with the fixed test account.
- PRD-FR-002 — Report missing fields individually and return the same error for incorrect credential pairs.
- PRD-FR-003 — Protect confirmation content and preserve access across refresh within a valid browser session.
- PRD-FR-004 — Revoke access on sign-out, including direct reopening and browser history navigation.
- PRD-NFR-001 — Expose test authentication only locally and behind the existing restricted QA network; keep it unavailable in production.
- PRD-NFR-002 — Support keyboard navigation, visible focus, labeled fields, and screen-reader error announcements.
- CON-001 — Integrate into the existing application, not a standalone app.
- CON-002 — Never accept the fixed credentials in production.
- CON-003 — No fixed deadline or separate budget. Release only after the agreed checks pass and production isolation is evidenced.

## 3. Architecture Principles

1. Deny access by default. Enforce environment eligibility and session validity on the server, not in the browser alone.
2. Keep test authentication isolated from other application routes and avoid persistent identity infrastructure for a single internal test account.
3. Reuse established repository and platform patterns where appropriate.
4. Keep presentation, orchestration, domain, integration, and persistence concerns separated.

## 4. System Context

### 4.1 Actors

- **Internal developers and QA testers** — Use the test login on developer machines or from the approved internal network or VPN.
- **Application team** — Owns the React and FastAPI integration and verifies the QA restriction and production isolation before rollout.
- **Platform or network team** — Operates the existing QA network or VPN restriction.

### 4.2 External Systems

| ID | System | Purpose | Interface | Owner |
|---|---|---|---|---|
| EXT-001 | Existing internal network or VPN restriction | Restrict access before requests reach the QA application | Network ingress policy in front of the application origin | Platform or network team |
| EXT-002 | Existing QA secret mechanism | Deliver the fixed credential pair to FastAPI without exposing it to React | Server-only runtime configuration injection; exact binding TBD (ARC-OQ-002) | Application team to confirm the service owner (assumption; ARC-OQ-002) |
| EXT-003 | Existing QA observability services | Collect structured auth events and reuse existing metrics, tracing, and alerts where available | Existing application telemetry pipeline; exact integration TBD (ARC-OQ-002) | Application team to confirm the service owner (assumption; ARC-OQ-002) |

## 5. Technology Stack

| Layer | Technology | Version/Constraint | Rationale |
|---|---|---|---|
| Frontend | React | Use the repository-supported React stack | Standard frontend technology stack for generated applications. |
| Backend | FastAPI | Use the repository-supported FastAPI stack | Standard backend API technology stack for generated applications. |
| Data | Process-local FastAPI session registry | In memory locally and in QA; one QA backend process; no durable session database | Supports server-side access checks and immediate revocation without adding infrastructure. |
| Hosting | Existing application deployments | Reuse local development and restricted internal QA hosting; one browser origin; same artifact across environments | Preserves the existing deployment and QA network boundary. |

## 6. Logical Architecture

### 6.1 Components

#### COMP-001 — React test sign-in and confirmation views

- **Responsibility:** Render the form, field-level and generic errors, and the confirmation view; support accessible interactions and sign-out.
- **Inputs:** Browser navigation, credential input, and authentication API responses.
- **Outputs:** Same-origin API requests, view transitions, focus changes, and accessible error announcements.
- **Dependencies:** COMP-002 and COMP-004.
- **Repository Area:** `TBD` (ARC-OQ-001).

#### COMP-002 — FastAPI test authentication router

- **Responsibility:** Validate submissions against server-only configuration, issue and clear the cookie, and check session validity before returning confirmation state.
- **Inputs:** Credential submissions, browser session cookies, and server-only credential configuration.
- **Outputs:** Authentication and session responses, cookie headers, and sanitized structured events.
- **Dependencies:** COMP-003, COMP-004, EXT-002, and EXT-003 where available.
- **Repository Area:** `TBD` (ARC-OQ-001).

#### COMP-003 — In-memory session registry

- **Responsibility:** Create, validate, expire, and revoke process-local sessions.
- **Inputs:** Session creation, lookup, and revocation requests from COMP-002; server time for expiry checks.
- **Outputs:** Opaque session identifiers and session validity results.
- **Dependencies:** FastAPI process lifecycle, server time, and a cryptographically secure random source.
- **Repository Area:** `TBD` (ARC-OQ-001).

#### COMP-004 — Same-origin routing and environment gate

- **Responsibility:** Expose the test page entry points and APIs only in explicitly enabled local or QA deployments. Prevent disabled test paths from falling through to the React application shell.
- **Inputs:** Trusted server-side environment and feature configuration, and browser requests for test paths.
- **Outputs:** Approved page and API routing, or a not-found response when the feature is unavailable.
- **Dependencies:** Existing deployment routing or local development proxy, server-side configuration, and EXT-001 in QA.
- **Repository Area:** `TBD` (ARC-OQ-001).

### 6.2 Data Flow

1. A tester opens the sign-in page through COMP-004. In QA, the request first passes EXT-001. When the feature is disabled, neither the page nor its APIs are served.
2. COMP-001 submits email and password to COMP-002. FastAPI returns field errors for empty values and one generic error for incorrect credentials. Failed attempts do not create a session.
3. On success, COMP-002 creates a session in COMP-003 and sets the browser-session cookie. The React view uses the successful response to open the confirmation page without another authentication request.
4. On direct entry or refresh, React does not display confirmation content until a session check succeeds. FastAPI checks the cookie against the registry and returns signed-in state only for a live session.
5. On sign-out, FastAPI revokes the server-side record and clears the cookie. React clears signed-in state and returns to sign-in. History restoration does not reuse previously rendered confirmation as proof of access; the view stays hidden until the server confirms the session again.

## 7. Architecture Decisions

### ARD-DEC-001 — Integrate on one browser origin

- **Status:** Accepted
- **Related Requirements:** PRD-FR-001, PRD-FR-003, PRD-NFR-001

**Decision**

Use React and FastAPI in the existing application, with existing QA routing and a local proxy where needed to put pages and APIs on one browser origin.

**Rationale**

Reuse the current deployment and avoid credentialed cross-origin requests.

**Consequences**

- Local and QA routing must agree on which component serves the page and API paths.

**Alternatives Considered**

- Separate browser and API origins were not selected because they add credentialed cross-origin configuration.

### ARD-DEC-002 — Use opaque, revocable browser sessions

- **Status:** Accepted
- **Related Requirements:** PRD-FR-003, PRD-FR-004

**Decision**

Use an opaque browser-session cookie backed by FastAPI process memory in local and QA. Set a fixed eight-hour server-side expiry from sign-in, reject expired records immediately, and reclaim abandoned records. A browser-restored session continues only if it restores the cookie and FastAPI still recognizes a live record. A fresh browser session without the cookie, expiry, sign-out, or a backend restart requires a new sign-in.

**Rationale**

Server-side state makes sign-out revocable and is sufficient for the agreed single-process QA deployment.

**Consequences**

- QA must run one backend process for this flow. Sessions do not survive restarts or work across independent workers.
- The browser cookie has no persistent lifetime or remember-me setting; the eight-hour lifetime is enforced on the server.

**Alternatives Considered**

- An existing shared store or a dedicated session store was not selected because cross-process session continuity is not needed for this release.

### ARD-DEC-003 — Gate test authentication outside the browser

- **Status:** Accepted
- **Related Requirements:** PRD-FR-001, PRD-NFR-001

**Decision**

Reuse the same application artifact. Expose test page entry points and register test API routes only when a trusted deployment environment is explicitly local or QA and the feature is enabled. Always deny production, missing, and unrecognized environment values. Read the fixed pair from local environment variables or the existing QA secret mechanism; neither React nor the production runtime needs the credential values.

**Rationale**

A server-side gate keeps the shared artifact from turning known test credentials into a production login path.

**Consequences**

- Enabled deployments require server-side credential configuration. Missing credential configuration must not enable working test authentication.
- Verify that the page server or proxy cannot bypass the gate through a single-page-app fallback.

**Alternatives Considered**

- Separate environment-specific artifacts were not selected; the agreed approach uses the same artifact and explicit environment gating.
- Credentials embedded in backend code were not selected; server-only runtime configuration keeps them out of source and client assets.

### ARD-DEC-004 — Keep QA telemetry in existing services

- **Status:** Accepted
- **Related Requirements:** PRD-FR-001, PRD-FR-002, PRD-FR-004, PRD-NFR-001

**Decision**

Record sign-in success, sign-in failure, and sign-out in existing structured QA application logs. Reuse existing dashboards, tracing, alerts, and retention where available. Add no dedicated telemetry service, dashboard, or alert.

**Rationale**

The existing operational tooling is sufficient for an internal test flow if authentication inputs and tokens are excluded.

**Consequences**

- Operations depend on existing QA log access and retention; exact policy references remain to be confirmed.

**Alternatives Considered**

- Dedicated monitoring and aggregate-only logging were not selected: the former adds operational scope and the latter omits agreed event-level evidence.

### ARD-DEC-005 — Use small, test-only authentication contracts

- **Status:** Proposed
- **Related Requirements:** PRD-FR-001, PRD-FR-002, PRD-FR-003, PRD-FR-004, PRD-NFR-002

**Decision**

Use separate same-origin operations for sign-in, session validation, and sign-out. Use the successful sign-in response for initial navigation, and validate the session on direct entry, refresh, and history restoration before showing confirmation. Return stable field and generic error codes that React can present accessibly.

**Rationale**

Separating these operations makes authorization and revocation independently verifiable while meeting the one-authentication-request target for each normal action.

**Consequences**

- Keep page paths, API paths, and error shapes aligned with repository conventions before implementation (ARC-OQ-001).

**Alternatives Considered**

- A client-only signed-in flag was not selected because it cannot enforce access control or server-side revocation.

## 8. API and Integration Architecture

The following paths and payloads are proposed contracts under ARD-DEC-005. The proposed page entry points are `GET /test-auth/sign-in` and `GET /test-auth/confirmation`; disabled test page and API paths return `404` rather than the application shell. The enabled confirmation route may serve an empty React shell, but cannot deliver confirmation content or signed-in state until FastAPI validates the session.

### ARD-API-001 — Test sign-in

- **Type:** REST
- **Operation/Topic:** `POST /api/test-auth/sign-in`
- **Provider:** COMP-002
- **Consumers:** COMP-001
- **Authentication:** No prior session; validate the submitted fixed credential pair in an approved environment.
- **Versioning:** Internal contract released with the React client; no independent API version.

**Request/Input Contract**

JSON object with string fields `email` and `password`. A missing or empty value is treated as a required-field error; password values are not echoed or persisted.

**Response/Output Contract**

`200` with `{ "signedIn": true }` and an opaque session cookie. A successful sign-in creates a fresh session and replaces any recognized prior test session presented with the request.

**Error Handling**

`400` with field-level `required` codes for missing or empty fields; malformed requests return `400` without echoing submitted values. `401` with a single `invalid_credentials` code for non-empty incorrect pairs. Errors do not create a session. No automatic retry; the tester can correct and resubmit. Successful sign-in is not idempotent.

### ARD-API-002 — Validate test session

- **Type:** REST
- **Operation/Topic:** `GET /api/test-auth/session`
- **Provider:** COMP-002
- **Consumers:** COMP-001
- **Authentication:** Opaque browser-session cookie matched against a live record in COMP-003.
- **Versioning:** Internal contract released with the React client; no independent API version.

**Request/Input Contract**

Cookie only; no request body, credential fields, or token in the URL.

**Response/Output Contract**

`200` with `{ "signedIn": true }` only for a valid session. Authentication responses are not stored in browser or intermediary caches.

**Error Handling**

`401` for an absent, unknown, revoked, or expired session. On denial or transport failure, do not show confirmation content. The check is read-only with respect to sign-in state and does not extend expiry. No automatic retry on the normal refresh path.

### ARD-API-003 — Test sign-out

- **Type:** REST
- **Operation/Topic:** `POST /api/test-auth/sign-out`
- **Provider:** COMP-002
- **Consumers:** COMP-001
- **Authentication:** The cookie identifies the record to revoke; an absent or invalid cookie grants no access.
- **Versioning:** Internal contract released with the React client; no independent API version.

**Request/Input Contract**

Cookie when present; no request body required.

**Response/Output Contract**

`204` after deleting the matching record if present and instructing the browser to clear the cookie with the same name and scope.

**Error Handling**

Repeated requests are idempotent, including after expiry or restart. A transport or server failure does not confirm revocation; hide confirmation content, surface the failure accessibly, and allow the tester to retry explicitly.

## 9. Data Architecture

### DATA-001 — Fixed test credential pair

- **Purpose:** Validate the approved `xyz@gmail.com` / `xyz` test fixture in enabled deployments only.
- **System of Record:** Local server environment variables and the existing QA secret mechanism.
- **Classification:** Restricted for handling (assumption; confirm policy labels under ARC-OQ-002).
- **Retention:** Runtime availability while the feature is enabled; QA secret retention follows the existing mechanism. Exact policy reference TBD (ARC-OQ-002). Do not retain submitted credential values as application data.
- **Key Relationships:** A successful match creates DATA-002. No real user or account records are created.

### DATA-002 — Browser-session record and opaque identifier

- **Purpose:** Authorize confirmation access until the session is revoked or expires.
- **System of Record:** COMP-003 in FastAPI process memory; the browser cookie holds only the opaque lookup identifier.
- **Classification:** Restricted for handling (assumption; ARC-OQ-002).
- **Retention:** The server record is removed at sign-out, expires eight hours after sign-in and is reclaimed, or is lost at backend restart. The browser cookie has no persistent lifetime and may be restored by the browser; restoration does not extend server expiry.
- **Key Relationships:** Created by successful validation against DATA-001; used by ARD-API-002 and revoked by ARD-API-003.

### DATA-003 — QA authentication events

- **Purpose:** Provide operational evidence of sign-in success, sign-in failure, and sign-out.
- **System of Record:** Existing structured QA application logs.
- **Classification:** Internal (assumption; ARC-OQ-002).
- **Retention:** Existing QA log retention; exact policy reference TBD (ARC-OQ-002).
- **Key Relationships:** Records event type and outcome without storing credentials, session tokens, or raw credential-bearing requests.

### Data Migration

- **Required:** No
- **Approach:** Not applicable. There are no existing login sessions or test account records to migrate.

## 10. Security Architecture

### ARD-SEC-001 — Restrict exposure to approved environments

- **Related Requirements:** PRD-NFR-001

The implementation must:

- Enforce ARD-DEC-003 for page entry points and all test authentication endpoints, independent of React route visibility.
- Keep QA behind the existing internal network or VPN and use HTTPS on the QA browser origin. Allow local HTTP only on loopback.

The implementation must not:

- Expose test pages or test auth endpoints in production or unrecognized environments, or accept the fixed credentials there.
- Use a client flag or the mere presence of credential configuration as permission to enable the feature.

### ARD-SEC-002 — Protect session state and credentials

- **Related Requirements:** PRD-FR-001, PRD-FR-002, PRD-FR-003, PRD-FR-004, PRD-NFR-001

The implementation must:

- Generate opaque identifiers with a cryptographically secure random source. Use an `HttpOnly`, host-only browser-session cookie with `SameSite=Lax` and `Secure` over HTTPS, mandatory in QA. Omit persistent expiry attributes.
- As part of the proposed API design, validate the request origin for browser POSTs against the configured application origin. Check server-side session validity before returning confirmation state, and revoke the record on sign-out.
- Prevent caching of auth responses and ensure restored page state does not show protected content without a current authorization check.

The implementation must not:

- Embed the credential pair in client code or persist credentials, cookies, or tokens in logs, telemetry, URLs, or browser storage outside the designated session cookie.
- Reveal which credential was incorrect or use the React view state as the authorization decision.

### Security Controls

- **Authentication:** Server-side validation against the configured fixed pair; opaque cookie for subsequent requests.
- **Authorization:** Server-side environment allowlist and live session lookup; applies to the test confirmation only, not application-wide access.
- **Secrets Management:** Server-only local environment variables and the existing QA secret mechanism. Exclude credential values from client assets and from request and error capture.
- **Encryption:** HTTPS in QA; local HTTP is permitted only on loopback. No persistent application session store. QA secrets, ingress-to-app transport, and QA logs use existing platform protections; exact encryption policy references TBD (ARC-OQ-002).
- **Audit Logging:** Record the three agreed QA event types in structured application logs with no credential or token values.
- **Dependency/CVE Scanning:** Enforced by BuildIQ's build checks
- **SBOM:** Not in scope for now

## 11. Reliability, Performance, and Scalability

### ARD-OPS-001 — One authentication request per normal action

- **Target:** Successful sign-in, protected-page refresh, and successful sign-out each use exactly one authentication API request. No separate latency or uptime target applies to this feature.
- **Validation Method:** Capture browser requests for each action locally and in restricted QA. Count auth API operations separately from page and static asset requests. Verify that sign-in navigation does not make a second session request.

### ARD-OPS-002 — Predictable session loss

- **Target:** The same signed-in browser session survives refresh until sign-out, eight-hour expiry, or backend restart. A fresh browser with no cookie has no access. Every backend restart requires a new sign-in. Browser restoration preserves access only when both the cookie and the live server record are available.
- **Validation Method:** Use a controlled server clock to check access immediately before and at expiry. Verify refresh, sign-out, fresh-browser denial, restart denial, and restoration behavior in the agreed browser configurations. Confirm that QA has one FastAPI backend process.

### ARD-OPS-003 — Environment isolation and release evidence

- **Target:** All agreed acceptance checks pass locally and in restricted QA. Requests from outside the approved network without VPN cannot reach QA sign-in. Neither test page nor any test auth endpoint is served in production; the fixed pair cannot create a production session.
- **Validation Method:** Record pass/fail by environment. Perform an approved outside-network reachability check and direct page and API checks in the production configuration, including sign-in with the fixed pair. Verify that the production environment remains disabled even if the feature flag is set.

## 12. Observability

- **Logging:** ARD-DEC-004 — Emit structured QA events for sign-in success, sign-in failure, and sign-out; use existing retention and log access controls.
- **Metrics:** Reuse existing QA metrics and dashboards where available. Verify the request-count target from browser request evidence rather than adding feature-specific instrumentation.
- **Tracing:** Reuse existing QA tracing where available. Do not capture credential-bearing payloads or auth cookie headers.
- **Alerting:** Reuse existing QA alerts where available; no dedicated feature alert.
- **Sensitive Data Restrictions:** Exclude submitted email and password, cookies, session identifiers, and raw auth payloads from logs, traces, metrics, and error reports.

## 13. Deployment Architecture

- **Environments:** Developer machines and existing restricted QA are eligible when explicitly enabled. Production, missing, and unknown environment values are ineligible.
- **Deployment Model:** Same artifact across environments. Expose React and FastAPI on one browser origin, using existing routing or a local proxy. QA runs one FastAPI process behind the existing internal network or VPN and serves HTTPS; local HTTP is loopback-only.
- **Configuration Management:** Use trusted server-side environment identity and an explicit enable flag. Provide the fixed pair through local environment variables or the QA secret mechanism only. Exact environment names and configuration bindings are TBD (ARC-OQ-001 and ARC-OQ-002).
- **Rollback:** Not in scope for now
- **Infrastructure as Code:** Not in scope for now

## 14. Testing Architecture

Required test levels:

- **Unit tests:** Required-field handling, incorrect credential equivalence, environment allowlist, expiry boundaries, session reclamation, and revocation.
- **Integration tests:** Route gating, cookie issuance and clearing, approved origin checks, caching behavior, expiry, backend restart, and sanitized QA log events.
- **Contract tests:** Validate request shapes, response codes and error formats, and disabled-route behavior for ARD-API-001 through ARD-API-003.
- **End-to-end tests:** Verify the two approved user journeys locally and in restricted QA. Check valid and invalid input, direct access, refresh, sign-out, history restoration, a fresh browser session, and a browser-restored session. Verify keyboard-only use, visible focus, field labels, and screen-reader announcements for field and generic errors on the agreed combinations.
- **Security tests:** Record results for QA reachability from outside the approved network, production page and API denial, fixed-credential rejection in the production configuration, and the exclusion of credentials and tokens from client assets and telemetry.
- **Performance tests, where applicable:** Verify the one-authentication-request target for sign-in, refresh, and sign-out. No separate feature load, latency, or uptime target is specified.

Minimum quality expectations:

- **Coverage Threshold:** Enforced by BuildIQ's build checks
- **Blocking Security Severity:** Enforced by BuildIQ's build checks
- **Required Build/Lint Checks:** Enforced by BuildIQ's build checks

## 15. Architecture Constraints

- ARC-CON-001 — The implementation must follow the mandated technology stack in Section 5: React for the frontend and FastAPI for the backend.
- ARC-CON-002 — Build into the existing application and reuse existing local and restricted QA deployments (CON-001).
- ARC-CON-003 — Accept the fixed pair only in explicitly enabled local or restricted QA. Production does not expose the test pages or APIs (CON-002, PRD-NFR-001).
- ARC-CON-004 — Release only after agreed local and QA checks pass and production isolation is evidenced. There is no fixed deadline or separate budget (CON-003).
- ARC-CON-005 — Use one browser origin in each eligible environment, HTTPS and Secure cookies in QA, and local HTTP only on loopback.
- ARC-CON-006 — Run one backend process in QA while sessions remain in memory. Backend restarts end active sessions. Do not add durable session storage or remember-me functionality.
- ARC-CON-007 — Real accounts, production authentication, registration, password reset, and external access are out of scope.

## 16. Risks and Trade-offs

| ID | Risk/Trade-off | Impact | Mitigation |
|---|---|---|---|
| ARC-RISK-001 | Environment gating or frontend fallback is misconfigured | A shared artifact exposes test routes in production | Deny production independently of the feature flag; verify direct page and API requests in the production configuration. |
| ARC-RISK-002 | Existing QA ingress restriction is missing or ineffective | Known test credentials could be used outside the intended audience | Platform or network team operates the gate; application team verifies reachability from inside and outside the approved boundary before rollout. |
| ARC-RISK-003 | Browser restoration preserves the session cookie | A tester may expect closing the browser to sign them out | Document that sign-out revokes access, that restored cookies may continue a live session, and that server expiry is eight hours. Verify the behavior on agreed browsers. |
| ARC-RISK-004 | QA restarts or runs multiple backend processes | Sessions are lost on restart or fail across workers | Keep QA single-process and document restart behavior. Revisit ARD-DEC-002 before introducing additional workers or replicas. |
| ARC-RISK-005 | Browser history restores cached view state after sign-out | Previously rendered confirmation could appear without a live session | Prevent cached authorization responses; hide confirmation on history restoration until a fresh server check succeeds, and verify supported browser behavior. |
| ARC-RISK-006 | Existing diagnostics capture request bodies or cookie headers | Credentials or session tokens are retained outside approved storage | Exclude sensitive inputs from logs, traces, and error capture; inspect emitted telemetry during QA verification. |

## 17. Open Architecture Questions

| ID | Question | Owner | Status | Decision/Due Date |
|---|---|---|---|---|
| ARC-OQ-001 | What repository areas, environment names, configuration keys, and route conventions apply to the existing React app, FastAPI app, and ingress or local proxy? The paths in Section 8 are proposed until aligned with those conventions. | Application Engineering | Open | Before implementation |
| ARC-OQ-002 | What exact QA secret and telemetry bindings, service owners, retention and encryption policy references, and data classification labels apply? Section 9 uses handling classifications as assumptions pending confirmation. | Application Engineering to coordinate with platform, secrets, and observability owners | Open | Before QA rollout verification |
| ARC-OQ-003 | Which browser and screen-reader combinations will be used for keyboard, error-announcement, history, and session-restoration verification? The session-restoration rule itself is settled in ARD-DEC-002. | Engineering and QA | Open | Before release verification |

## 18. Feature Mapping

**FEAT-001 — Internal test login:** The approved sign-in, error handling, protected confirmation, session, sign-out, accessibility, and environment isolation flow.

| Feature | Relevant Components | Decision IDs | Interface IDs | Security IDs |
|---|---|---|---|---|
| FEAT-001 | COMP-001, COMP-002, COMP-003, COMP-004 | ARD-DEC-001, ARD-DEC-002, ARD-DEC-003, ARD-DEC-004, ARD-DEC-005 | ARD-API-001, ARD-API-002, ARD-API-003 | ARD-SEC-001, ARD-SEC-002 |