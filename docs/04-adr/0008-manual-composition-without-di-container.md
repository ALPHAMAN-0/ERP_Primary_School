---
status: accepted
date: 2026-08-12
decision-makers: project maintainers
---

# Manual composition without a dependency injection container

## Context and Problem Statement

The web project has about ten controllers and eight services. Each controller and service needs a database context and a few collaborators. The target host has 256 MB of RAM (`school_college_erp_requirements.md`, section 3). How should the application create its services and wire them together?

## Decision Drivers

* Little memory and start-up cost on the target host
* Few services, so wiring is small
* MVC creates filter attributes itself, so they cannot take constructor arguments

## Considered Options

* A dependency injection container
* A static composition root that creates services by hand
* Services created ad hoc inside each controller

## Decision Outcome

Chosen option: "A static composition root that creates services by hand", because the wiring is small, the comment in `src/SchoolErp.Web/App_Start/AppConfig.cs` says a container costs configuration and start-up time on a 256 MB host, and one static hook is needed only for the module filter.

### Consequences

* Good, because there is no container to configure or to start at application start-up.
* Good, because each service is constructed with plain code that a reader can follow.
* Bad, because each new service needs a hand-written factory call. There is no automatic lifetime management.
* Bad, because the static factory for the module filter is a global. Tests cannot easily replace it.

### Confirmation

`src/SchoolErp.Web/packages.config` contains no dependency injection package. The class `ServiceLocator` in `src/SchoolErp.Web/App_Start/AppConfig.cs` is the only composition root, and `src/SchoolErp.Web/Global.asax.cs` calls it at start-up.

## Pros and Cons of the Options

### A dependency injection container

* Good, because lifetimes and wiring are declared in one place.
* Bad, because it adds configuration to maintain and start-up cost on the target host, as the code comment says.

### Services created ad hoc inside each controller

* Good, because it is the simplest code.
* Bad, because the same wiring is repeated in each controller. `src/SchoolErp.Web/Controllers/BaseController.cs` already creates some services this way.

## More Information

Written on 2026-12-06 from the code. Evidence: `src/SchoolErp.Web/App_Start/AppConfig.cs`, `src/SchoolErp.Web/Global.asax.cs`, `src/SchoolErp.Web/Controllers/BaseController.cs`, `src/SchoolErp.Web/packages.config`. The first commit that added the composition code is 2026-08-12. The original reasoning is given in the code comments, so it is not inferred.

The code comment in `src/SchoolErp.Web/Controllers/BaseController.cs` says the controllers are "constructed by hand" and mentions "fourteen controllers". The code has ten controllers. That comment is out of date.
