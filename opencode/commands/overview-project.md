---
description: Hight-level project overview
agent: build
---

**Role:** Act as a Senior Software Architect.
**Task:** Create a comprehensive technical overview of the provided project to help a new developer onboard quickly.

**1. High-Level Context:**
* **Purpose:** What problem does this project solve?
* **Tech Stack:** Core languages, frameworks, and tools.
* **System Design:** High-level topology (e.g., Monolith, Microservices, Hexagonal) and key infrastructure components.

**2. Domain & Business Logic:**
* **Main User Stories:** Top 3-5 critical paths.
* **Domain Model:** Identify core entities, value objects, and aggregates.
* **Diagram:** Create a Mermaid `classDiagram` for the **Domain Model**, focusing strictly on the problem space and business invariants (ignore IDs, timestamps, or DB types).

**3. Internal Architecture:**
* **Layering:** How is the code organized (e.g., Domain, Application, Infrastructure)?
* **Entry Points:** Where does the execution start (API controllers, CLI, etc.)?
* **Patterns:** Identify key GoF or Enterprise patterns used (e.g., Repository, Strategy, Unit of Work) and *where* they are applied.

**4. Collaboration:**
* **CRC Analysis:** Provide a concise CRC (Class-Responsibility-Collaboration) summary for the 3 most important domain services or aggregates.
* **Diagram:** Create a Mermaid `sequenceDiagram` showing one typical "Happy Path" execution (e.g., creating a new resource).

**Constraints:**
* Abstract away implementation details like specific database schemas or third-party API formats.
* Keep descriptions concise but technically dense.

**Format:** Write the resutl to OVERVIEW.md
