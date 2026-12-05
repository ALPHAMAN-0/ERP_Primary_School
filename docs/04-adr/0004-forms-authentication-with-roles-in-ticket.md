---
status: accepted
date: 2026-08-12
decision-makers: project maintainers
---

# Forms authentication with roles in the ticket

## Context and Problem Statement

The specification fixes eight roles and says roles change rarely (`school_college_erp_requirements.md`, section 9). The host has 256 MB of RAM (section 3), so each page view should not cost a role lookup. Guardians sign in with a mobile number and staff with a user name. Users are stored in the application's own tables. How should the application authenticate users and carry their roles?

## Decision Drivers

* Roles change rarely (specification section 9)
* Little memory and one database on the target host (section 3)
* Guardians and staff sign in with different identifiers

## Considered Options

* ASP.NET Forms authentication with roles written into the ticket
* A role provider that queries the database on each request
* ASP.NET Identity

## Decision Outcome

Chosen option: "ASP.NET Forms authentication with roles written into the ticket", because the role codes are read from the encrypted ticket and no role query runs on each page view.

### Consequences

* Good, because no role query runs on each request.
* Good, because roles are visible in the sign-in ticket, so the principal is cheap to build.
* Bad, because a role change needs a new sign-in.
* Bad, because a sign-in lasts 480 minutes.

### Confirmation

`src/SchoolErp.Web/Global.asax.cs` (method `Application_PostAuthenticateRequest`) rebuilds the principal from the ticket. `src/SchoolErp.Web/Controllers/AccountController.cs` (method `IssueAuthCookie`) writes the role codes. `src/SchoolErp.Web/Web.config` sets the forms timeout to 480 minutes.

## Pros and Cons of the Options

### A role provider that queries the database on each request

* Good, because a role change takes effect at once.
* Bad, because it adds one query per page on a small host. The code comment in `src/SchoolErp.Web/Global.asax.cs` says roles change perhaps twice a year, so the cost is not worth it.

### ASP.NET Identity

* Good, because it is a standard, well-known membership system.
* Bad, because it adds a package and its own tables. `src/SchoolErp.Web/packages.config` does not include it.
* Neutral, because the code does not record why it was not used (inferred). `README.md` says production uses ASP.NET Identity, but the code does not, so that sentence is out of date.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/SchoolErp.Web/Global.asax.cs`, `src/SchoolErp.Web/Controllers/AccountController.cs`, `src/SchoolErp.Web/Web.config`, `src/SchoolErp.Web/packages.config`. The original decision date is the first commit that added the authentication code (2026-08-12). The original reasoning was not recorded; points marked (inferred) are reconstructed.

Open risks found on 2026-12-06:

* The code comment in `src/SchoolErp.Web/Global.asax.cs` says account screens rotate the security stamp when roles change. The stamp is written only on password change (`src/SchoolErp.Web/Controllers/AccountController.cs`), and no request code compares it. A sign-in cookie therefore stays valid after that change (inferred from the code read).
* A user who loses a role keeps it until the sign-in ends.
