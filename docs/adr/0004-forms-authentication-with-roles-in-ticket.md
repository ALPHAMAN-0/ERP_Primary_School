# ADR-0004: Forms authentication with roles in the ticket

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The specification fixes eight roles and says roles change rarely (`school_college_erp_requirements.md`, section 9). The host has 256 MB of RAM (section 3). Each page view should not cost a role lookup. Guardians sign in with a mobile number and staff with a user name. Users are stored in the application's own tables.

## Decision
We use ASP.NET Forms authentication. The role codes are written into the encrypted ticket at sign-in. On each request, `Application_PostAuthenticateRequest` rebuilds the principal from those codes. User records and password hashes are kept in the application's own `Users`, `Roles` and `UserRoles` tables.

## Alternatives Considered
### Alternative 1: A role provider that queries the database on each request
- **Pros**: A role change takes effect at once.
- **Cons**: One extra query per page on a small host.
- **Why not**: The code comment says roles change perhaps twice a year, so the cost is not worth it (`src/SchoolErp.Web/Global.asax.cs`).

### Alternative 2: ASP.NET Identity
- **Pros**: A standard, well-known membership system.
- **Cons**: Adds a package and its own tables. The packages in `src/SchoolErp.Web/packages.config` do not include it.
- **Why not**: Not stated in the code (inferred). The current design is simple and already built. `README.md` says production uses ASP.NET Identity, but the code does not, so that sentence is out of date.

## Consequences
### Positive
- No role query on each request.
- Roles are visible in the sign-in ticket, so the principal is cheap to build.

### Negative
- A role change needs a new sign-in.
- Sessions last 480 minutes.

### Risks
- A user who loses a role keeps it until their session ends. The cookie is encrypted and marked HTTP only, and it is marked secure when HTTPS is required (`src/SchoolErp.Web/Web.config`).
- The code comment in `src/SchoolErp.Web/Global.asax.cs` says account screens rotate the security stamp when roles change. The stamp is written when a password changes (`src/SchoolErp.Web/Controllers/AccountController.cs`), but no request code compares it. So an old cookie stays valid after the change (inferred from the code read).
