# Software Engineering — Assignment 1

## Q1. Explain Waterfall Model in detail with a diagram.

> *"The waterfall model is a breakdown of project activities into linear sequential phases, where each phase depends on the deliverables of the previous one and corresponds to a specialisation of tasks."* (Wikipedia — Waterfall model)

**Phases**

1. **Requirements analysis and definition** — gather and document all customer requirements.
2. **System and software design** — architecture and detailed design.
3. **Implementation and unit testing** — coding of modules and unit testing.
4. **Integration and system testing** — integrate modules and test the whole system.
5. **Operation and maintenance** — deploy, fix and enhance.

**Diagram**

```text
Requirements → Design → Implementation → Testing → Maintenance
     ↓            ↓            ↓             ↓           ↓
  Documents    Design docs   Code + Unit   Test reports  Support
```

**Characteristics:** linear and rigid, easy to manage, best when requirements are stable and clear; late delivery of working software and poor tolerance to change.

---

## Q2. Explain Spiral Model in detail with a diagram.

> *"The spiral model is a risk-driven software development process model that combines elements of both design and prototyping-in-stages."* (Wikipedia — Spiral model)

Proposed by **Barry Boehm**. Each loop of the spiral has four quadrants:

1. **Determine objectives, alternatives and constraints.**
2. **Identify and resolve risks** — risk analysis and prototyping.
3. **Development and validation** — develop and verify the next level.
4. **Plan the next iteration** — review and plan.

**Diagram**

```text
                  Plan next iteration
                          ↑
   Determine objectives   |   Development & validation
        & constraints     |
             ←────────────┼────────────→
                          |
                 Identify & resolve risks
```

**Characteristics:** explicit risk management, iterative and incremental, suitable for large/high-risk projects; costly and requires risk expertise.

---

## Q3. Explain Incremental Model with a proper diagram.

> *"Incremental development is a software development strategy in which the software is built and delivered in small increments, each adding functionality to the previous one."* (Wikipedia — Incremental build model)

**Process**

1. Requirements are divided into increments by priority.
2. The first increment delivers core functionality.
3. Each later increment adds features through analysis, design, coding and testing.
4. The customer can use early increments while later ones are built.

**Diagram**

```text
Increment 1: Analysis → Design → Code → Test → Deliver
Increment 2: Analysis → Design → Code → Test → Deliver
Increment 3: Analysis → Design → Code → Test → Deliver
```

**Advantages:** early working software, customer feedback, lower risk, flexible to change.
**Disadvantages:** needs good increment planning; total cost may be higher.

---

## Q4. Explain Agile Methods / Agile Software Development.

> *"Agile software development is an umbrella term for approaches to developing software that reflect the values and principles expressed in the Agile Manifesto."* (Wikipedia — Agile software development)

**Agile Manifesto (2001) — four values**

- Individuals and interactions **over** processes and tools.
- Working software **over** comprehensive documentation.
- Customer collaboration **over** contract negotiation.
- Responding to change **over** following a plan.

**Key principles:** early and continuous delivery, welcome changing requirements, deliver frequently, daily collaboration between business and developers, face-to-face communication, working software as the measure of progress, sustainable pace, technical excellence, simplicity, self-organising teams, regular reflection.

**Popular methods:** Scrum, Extreme Programming (XP), Kanban, Crystal, Feature-Driven Development (FDD), DSDM.

---

## Q5. Differentiate between Prescriptive and Evolutionary Process Models.

| Aspect | Prescriptive models | Evolutionary models |
|---|---|---|
| Nature | Plan-driven, sequential/structured | Iterative and incremental |
| Examples | Waterfall, V-Model, basic Incremental | Spiral, Prototyping, Agile, Unified Process |
| Requirements | Assumed complete and stable | Evolve over time |
| Risk handling | Limited, mainly at the beginning | Continuous risk analysis |
| Customer involvement | Low after requirements | High throughout |
| Delivery | Complete system at the end | Early, frequent working versions |
| Flexibility | Low | High |
| Documentation | Heavy | Lightweight |
| Suitable for | Well-understood projects | Uncertain requirements, high-risk projects |

---

## Q6. What is Software Process? Explain different Process Activities.

> *"A software process is a set of related activities that leads to the production of a software product."* (Pressman / Sommerville)

**Fundamental process activities**

1. **Software specification** — define the functionality and constraints.
2. **Software design and implementation** — build the software that meets the specification.
3. **Software validation** — ensure the software does what the customer wants (verification and testing).
4. **Software evolution** — modify the software as needs change (maintenance).

Different process models (Waterfall, Spiral, Agile) organise these activities differently.

---

## Q7. Explain Agile Development Techniques.

1. **User stories** — short feature descriptions from the user's view: *As a role, I want feature so that benefit.*
2. **Test-Driven Development (TDD)** — write tests first; Red → Green → Refactor.
3. **Pair programming** — two developers at one workstation: driver and navigator.
4. **Refactoring** — continuously improve code structure without changing behaviour.
5. **Continuous integration** — frequently merge code into a shared repository and run automated tests.
6. **Collective code ownership** — any team member may change any part of the code.
7. **Simple design** — keep the design as simple as possible.
8. **On-site customer** — a customer representative is available for clarifications.

---

## Q8. Explain Agile Project Management.

Agile project management uses iterative planning, frequent delivery and continuous improvement instead of detailed upfront planning.

**Key practices (Scrum)**

- **Product backlog** — prioritised list of all features, owned by the Product Owner.
- **Sprint / iteration** — fixed time-box, usually 2–4 weeks.
- **Sprint planning** — select backlog items for the sprint.
- **Daily stand-up** — short 15-minute meeting: what I did, what I will do, any impediments.
- **Sprint review** — demonstrate working software to stakeholders.
- **Sprint retrospective** — reflect on the process and improve.
- **Burn-down chart** — remaining work versus time.
- **Velocity** — work completed per sprint, used for future planning.

**Roles:** Product Owner, Scrum Master, Development Team.
