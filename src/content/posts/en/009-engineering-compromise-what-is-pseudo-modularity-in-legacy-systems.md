---
author: Damian Cebulak
pubDatetime: 2026-10-16T09:00:00Z
title: "Engineering Compromise: What Is Pseudo-Modularity in Legacy Systems?"
slug: engineering-compromise-what-is-pseudo-modularity-in-legacy-systems
draft: false
tags: [software-architecture, core-banking, systems-thinking]
description: "A detailed analysis of the transition from a plain monolith through pseudo-modularity to a modular monolith. A comparison of approaches, traps, and architectural trade-offs in core systems."
lang: "en"
---

Modern system architecture strongly strives for modularity. Today, modularity often takes the form of microservices, which means splitting systems into independent applications.

However, the world is not black and white by nature, and there are various shades of gray. This applies both to architecture—where intermediate or hybrid models exist—and to the pros and cons of specific solutions.

In this article, we will look at one such shade of gray that frequently occurs in large legacy core systems—namely **pseudo-modularity**. I will compare it with classic modularity and the complete lack of modularity. To keep this post clear, I am intentionally omitting newer solutions such as microservices.

## Comparing Pseudo-Modularity with Modularity

Below is a comparison of the two models in the context of how they are implemented in code:

| Pseudo-Modular System | Modular System |
| :--- | :--- |
| The monolith is divided into modules, but this is purely a matter of conventions. Separate folders, database schemas, or artifact names with appropriate prefixes exist, and the team simply "agrees" not to mix code between modules. In practice, programs call each other directly or inject classes from foreign modules. | Modules are strictly isolated, and communication between them takes place exclusively through explicit, public interfaces. |
| Despite the division into modules, Module A can execute direct queries (e.g., `SELECT`) against tables belonging to Module B, bypassing any abstraction layers. In the case of batch processing, modules share files containing massive amounts of data. | If Module A needs data from Module B, it must call the appropriate interface of Module B, which returns safely processed data, or the modules exchange asynchronous events. In the case of batch processes, they communicate via optimized file interfaces. |
| Control jumps smoothly and uncontrollably between modules. Module A calls a function in Module B, which in turn triggers another function in Module A, creating a hidden cyclic dependency (`A -> B -> A`). | Dependencies are unidirectional and acyclic. When Module A calls Module B, and Module B needs to pass information back to Module A, it does so asynchronously using events or an inversion of control mechanism. |
| All classes, methods, and helper fields within packages have public visibility. Any developer can import any internal class from another module because nothing technically prevents it. | Most classes inside a module have package-private visibility (`package-private` or `internal`), and the outside world only has access to strictly separated entry classes (such as facades). |

## Why Do We Fight for Architectural Boundaries?

We already know how to distinguish pseudo-modularity from modularity. However, why does anyone put so much effort and complexity into splitting a system into independent fragments, only to connect them back together via interfaces?

Paradoxically, we use this structural complexity to fight the negative effects of the system's own complexity. In doing so, we create hard architectural boundaries that bring the following benefits:

1. **Designing from a higher level of abstraction:** Modularity allows us to architecturally "look higher." Instead of drowning in the details of specific classes and methods, we design the system by operating at the level of entire business blocks and their interactions. This facilitates discussions with the business and testing architectural assumptions before writing the first line of code.
2. **Reduction of cognitive load:** The human brain has a limited capacity for processing information simultaneously. Thanks to clear boundaries, a developer focuses solely on the slice they are working on, cutting out informational noise from other areas of the application.
3. **Team autonomy (at the code level):** Large monoliths cause developers to simultaneously modify the same programs as part of different tasks, generating code conflicts during change integration. Modules allow the system to be divided along domain lines, enabling teams to work and code new features in parallel (though deployment of the whole may still be shared until we move to microservices).
4. **Efficient batch processing (File interfaces and events):** In mature modularity, to avoid network communication overhead and continuous DTO object mapping during batch processes operating on millions of records, architects use optimized file interfaces (e.g., exchanging standardized flat files between modules) or event buses. This allows huge volumes of data to be processed while maintaining encapsulation and strict contracts, without overloading the database.
5. **Easier replacement of code or platform:** Attempting to cut out an old feature from a tightly coupled monolith resembles open-heart surgery. In a modular system, an outdated or business-evolving component can be replaced or migrated to another platform without the risk of breaking implicit connections in other parts of the system. The only thing that needs to be preserved is properly structured interfaces.
6. **Protection against "spaghetti architecture":** Instead of relying solely on team discipline and social agreements, modularity relies on technical restrictions. The compiler, package visibility, and architectural tests physically block the creation of wild dependencies.
7. **Faster onboarding:** A new team member does not have to spend weeks learning connections across the entire system. Onboarding begins with understanding a single business domain, which brings them to full productivity much faster.
8. **Clear code ownership:** In accordance with Conway's Law, modules reflecting business domains allow specific areas to be assigned to specific teams. It is immediately clear who decides on the development of a given slice and who is responsible for resolving issues within it.

## Plain Monolith vs. Pseudo-Modularity vs. Modular Monolith

As I mentioned at the beginning, the world is not black and white. The properties above can be achieved in various ways. Pseudo-modularity can realize most of them, but it requires immense discipline, especially in the face of time pressure and deadlines. The table below presents a broader comparison of these three approaches:

| Aspect | Plain Monolith | Pseudo-Modular System | Modular Monolith |
| :--- | :--- | :--- | :--- |
| **Initial investment overhead** | Very low (focus solely on fast feature delivery). | Low (establishing mainly a contractual directory structure). | High (requires domain analysis / DDD, designing communication and events). |
| **Architectural design level** | Granular (level of individual classes, methods, and database tables). | Deceptively high. Works if the team enforces strict discipline, but often blurs into details within the code. | High (operating on business domains, contracts, and events). |
| **Protection of boundaries and rules** | No boundaries to protect. | Based solely on human discipline, conventions, and vigilance during *Code Review*. | Based on the "laws of code physics" (compiler, package visibility, architectural tests). |
| **Clarity of dependencies / Impact analysis** | Low (dependencies are hidden, deep, and scattered throughout the system). | Apparent. Analysis is possible as long as developers have avoided taking shortcuts. | Full (enforced by strictly defined APIs and explicit interfaces). |
| **Risk of spaghetti architecture** | Very high at the code level. | High (increasing as discipline drops and time pressure mounts). | Risk shifts to the architectural level (an overly complex network of events and inter-module links). |
| **Refactoring** | Technically very easy (system-wide changes with one click in the IDE). | Medium to difficult. Depends on the degree of entanglement of implicit dependencies. | Requires coordination (modifying public interfaces forces versioning and cross-team collaboration). |
| **Cognitive load** | Very high (one must understand the entire system). | Medium, provided rules and boundaries are respected. | Lower (the developer focuses solely on an isolated business domain). |
| **Code Ownership** | Shared; in large applications, completely blurred. | Outlined (functions as long as teams respect each other's territory). | Clearly assigned (a specific team is fully responsible for the domain and its API). |
| **Work autonomy (Coding)** | High risk of conflicts when working in parallel on the same code. | Medium. Teams can still overwrite shared data. | High (teams write code in parallel, integrating exclusively via contracts). |
| **Deployment autonomy** | None (the whole is deployed as a single package/artifact). | None (the whole is deployed together). | None or negligible (modules are integrated and deployed together; full independence requires microservices). |
| **Scalability** | Holistic (vertical/horizontal scaling of the entire system). | Holistic. | Holistic (to scale independently, a module must be extracted into a separate microservice). |
| **Testing approach** | Difficult and slow (mainly E2E tests with the entire database). | Package-focused, though without discipline, heavy E2E tests return. | Simple and fast (easy isolation, API-level mocking, unit tests). |
| **Fault isolation (*Blast Radius*)** | Limited (a resource-exhausting error brings down the entire application). | Limited (errors cascade through direct method calls). | Significantly higher (architectural barriers contain error propagation at the business level). |
| **Performance** | Very high (no barriers, direct calls, in-memory JOINs). | Very high (no communication overhead). | May be slightly lower (interface overhead and avoiding JOINs; files/events are used for mass data). |
| **Replacing code or platform** | Extremely difficult (open-heart surgery). | Dependent on discipline (requires untangling dependencies). | Much easier (as long as the API contract remains intact). |

## Summary

Choosing the right architectural approach always depends on the scale, specifics, and workloads of a given system. None of these paths is without flaws, and every choice is an art of compromise.

For massive batch processes, rigid database isolation can drastically reduce performance. On the other hand, for modern systems with variable loads, a modular monolith may prove insufficient due to the lack of independent scalability. The risk of creating "spaghetti architecture" or convoluted dependencies hidden in the code exists in every single model presented—a mere technical division into folders is not a universal cure.

The key to success is a holistic, systemic approach. It requires conscious boundary design, respect for documentation, and ironclad team discipline. Only by maintaining a balance between architectural rigor and pragmatism can a system be kept in good health for years to come.

***

*This note is part of a digital garden. It will evolve along with further reflections on systems architecture and software engineering.*
