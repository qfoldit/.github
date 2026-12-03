<a href="https://www.cell.com/trends/biotechnology/abstract/S0167-7799(22)00034-8">
 <img alt="LEGO brick road to open science on the cover of Trends in Biotechnology, September 2022." src="https://qfoldit.github.io/assets/lego_biotech.png"/>
</a>

<p align="center">
  <img src="assets/img/LEGO_HERO_POST.png" alt="Foldnite — interactive scientific worlds and missions" width="100%"/>
</p>

<p align="center">
  <img src="assets/img/Foldnite_Lego.png" alt="Foldnite — interactive scientific worlds and missions" width="100%"/>
</p>

# qFoldIT / Foldnite

**qFoldIT builds scientific mission infrastructure. Foldnite turns science into hands-on learning and interactive missions.**

**Foldnite — Scientific Learning System** is being developed as a connected physical and digital learning experience. It brings together a modular construction kit, structured educational programmes, collaborative scientific missions, and teacher-oriented learning tools.

**qFoldIT** develops the scientific and technical foundations behind this experience: mission architecture, interoperability standards, computational workflows, and governed validation. **Foldnite** turns those foundations into accessible learning, exploration, and interactive experiences.

A Foldnite level is more than a game map: it is an interactive way to explore a structured scientific or educational task.

> Foldnite is an independent product concept. It is not affiliated with, endorsed by, or an official product of the LEGO Group or Epic Games. Images are illustrative and do not imply a commercial partnership, licence, certification, or product availability.

## The Foldnite Scientific Learning System

The learning experience connects three components:

| Component | Purpose |
|---|---|
| **Physical Construction Kit** | A reusable, hands-on way to explore scientific structures, spatial relationships, and selected concepts through physical modelling. |
| **Educational Programmes** | Guided lessons, workshops, collaborative activities, educator resources, and assessment of learning outcomes. |
| **Digital Scientific Missions** | Interactive experiences that connect scientific questions to exploration, problem-solving, teamwork, and reflection. |

The initial physical-kit concept focuses on **protein folding and molecular biology**. Learners can explore simplified representations of amino-acid chains, protein structure, and selected molecular interactions.

The physical model is an educational representation. Building or rearranging it does not, by itself, predict or prove a protein's native structure. Computational results are separate outputs and must be assessed using methods appropriate to the scientific question.

The construction kit is at the design and development stage. Its final configuration, age guidance, manufacturing specification, and safety requirements remain subject to prototyping, educator feedback, and formal review. Physical-to-digital mission linking is part of the planned experience; advanced model recognition is a possible future enhancement, not a launch requirement.

## How learning works

A typical learning experience moves from a question to a physical activity, a digital mission, and a learner explanation:

```text
Scientific Question
        → Physical Exploration
        → Digital Mission
        → Teamwork and Investigation
        → Learner Submission
        → Assessment and Reflection
```

Programmes are designed for schools, families, STEM centres, museums, universities, and science-outreach activities. They can be delivered as workshops, classroom modules, longer projects, or educator-led learning units.

**Education programmes are the adoption pathway for the physical kits.** An institution can begin with a demonstration or supervised pilot, evaluate the learning experience, and then procure reusable kits, educator support, and relevant digital access for future cohorts. Additional classes and learning modules can create repeat use and further demand.

The purpose is to deliver genuine educational value—not artificial lock-in. Digital-only experiences may also be offered where they are appropriate to the learning objective.

## Three coordinated platform capabilities

| Capability | Purpose |
|---|---|
| **Scientific World & Assembly** | A shared foundation for representing scientific objects, knowledge, operations, spatial worlds, and engine-neutral experiences. |
| **Scientific Validation Fabric** | Governed assessment workflows, reconciliation, provenance, and evidence handling for scientific outputs. |
| **Popularization & Experience** | Narrative, game design, characters, interaction, learning experiences, and science communication. |

## From scientific objective to interactive mission

The platform connects scientific or educational objectives to structured missions and suitable digital experiences:

```text
Scientific / Educational Objective
        → Mission Design
        → Scientific World + Learning Experience
        → Mission Compilation
        → Web / Game / Standalone Runtime
        → Learner or Participant Submission
        → Assessment, Validation and Evidence
```

The mission architecture is designed to preserve the purpose and constraints of a task across different experiences. A game or visualisation presents the activity; it does not, by itself, establish scientific truth.

## Standards and interoperability

qFoldIT uses internal standards in much the same way that engineering teams use shared drawings, data formats, plug-and-socket interfaces, and quality checklists. They help different teams, software modules, scientific tools, and game engines describe things consistently and work together without losing meaning.

The main standards have distinct roles:

| Standard | Simple analogy | What it is for | Status |
|---|---|---|---|
| **SOS — Scientific Object Schema** | A common ID card and data form | Describes scientific objects and their properties in a consistent way. | Internal architecture specification |
| **SKG — Scientific Knowledge Graph** | A map connecting facts and relationships | Shows how scientific objects, claims, sources, and related knowledge connect. | Internal architecture specification |
| **SEM — Scientific Execution Model** | A shared workflow or operating plan | Describes scientific operations, experiments, agents, constraints, and execution. | Internal architecture specification |
| **VBMA — Voxel–Block–Molecular Architecture** | A modular building grammar | Provides a consistent way to compose scientific spaces and interactive worlds from reusable elements. | Draft integration standard v0.1 |
| **UAG — Universal Assembly Graph** | An engine-neutral assembly blueprint | Packages a world or assembly so supported runtimes can interpret it without relying on one engine's native format. | Internal architecture and evolving implementation |
| **FIC — Foldnite Interoperability Contract 1.0** | Shared plugs and sockets between platform modules | Defines common ways for Foldnite components to identify and exchange missions, objects, events, and results. | Adopted internal requirement; implementation conformance is still being verified |
| **QSIS — qFoldIT Scientific Interoperability Standard 1.0** | A common service contract for scientific tools | Helps scientific providers describe capabilities, jobs, results, authority, and provenance consistently. | Adopted internal requirement; each provider and operation needs its own qualification |
| **Scientific Action Envelope 1.1 and Evidence 1.2** | A mission-specific work order and controlled audit record | Bind important actions to an approved mission and keep evidence publication separate from tool execution. | Internal contract versions; implementation and migration are tracked separately |
| **Validation profiles and Validation Fabric** | Quality checks chosen for the job | Match checks and reviewers to the scientific claim being assessed. | Internal validation architecture; service readiness varies |
| **Runtime compatibility and release profiles** | Compatibility matrix and release checklist | Record what each engine/runtime supports and what must pass before a mission is released. | Internal policies and profiles; qualification is runtime- and version-specific |
| **Scientific Agent Skill Package v0.1** | A reusable standard operating procedure for an AI agent | Packages bounded instructions and repeatable steps for approved scientific workflows. | Draft |
| **Quantum service and gameplay standards** | A service catalogue and interaction rules | Describe how a mission may assess, request, and present quantum-compute services. | Marketplace standard 1.0 is an internal requirement; gameplay runtime 0.1 is a draft |

Other cross-cutting specifications cover scientific MCP provider integration, virtual-lab protocols and experiment records, asset origin and usage rights, and security, privacy, accessibility, safety, and quality controls. These help govern the full lifecycle—from source material and mission design to execution, review, and release.

### What these status labels mean

- **Adopted internal requirement** means qFoldIT has approved the specification for systems it controls. It does not mean an external standards body has approved it or that every component already conforms.
- **Draft** means the design is published internally for review and may still change.
- **Architecture / policy / profile** means a shared design rule or operational checklist; implementation and testing are assessed separately.
- **Conformance and deployment** are recorded independently. For example, declaring a Foldnite block against FIC is not the same as passing executable end-to-end compatibility tests.

These specifications are **qFoldIT's internal standards**, not ISO, IEC, IEEE, IETF or other external standards-body publications, and not regulatory certifications. A version number describes the specification; it is not a blanket claim that every connected tool, provider, runtime, or deployment has passed it. External providers are not QSIS-conformant merely because they support MCP.

**MCP** is the open protocol through which AI applications can connect to external tools and resources. **FIC** provides shared interoperability rules across Foldnite modules; **QSIS** adds qFoldIT's scientific workflow and provider semantics. The detailed schemas, implementation rules, and conformance evidence remain in the controlled technical repositories and are shared as appropriate.

## Scientific execution, validation and evidence

Scientific computation and scientific validation are separate responsibilities.

qFoldIT is designed to keep computational execution, assessment, provenance, and evidence handling within governed workflows. Validation must be appropriate to the scientific claim and must not be confused with a game score, visual result, or successful software process.

External independent scientific review is used where it is explicitly commissioned or agreed. The presence of a validation architecture does not, by itself, imply external certification or endorsement.

## Technology and runtime approach

Foldnite is designed to work across suitable environments rather than depend on a single game engine:

- **UEFN / Unreal** can provide immersive, collaborative, and multiplayer experiences where platform rules and technical requirements permit.
- **Web and standalone experiences** provide accessible routes for learning, teacher workflows, and institutional use.
- **Virtual-lab and scientific interfaces** can support selected practical and computational activities.
- **qFoldIT services and scientific integrations** manage approved workflows outside the game client.

Scientific computation and authoritative validation are not responsibilities of the game client. The underlying mission and learning objectives should remain usable when a particular runtime is unavailable.

## Platform services

The wider qFoldIT platform brings together:

- Mission Control and Compilation.
- Scientific MCP Mesh and tool integrations.
- Human–AI Collective Work.
- Mission Runtime and Toolbelts.
- Evidence and Provenance.
- Enterprise Governance.
- Standards and Conformance.

These capabilities support the Foldnite learning experience and other scientific mission applications. Their implementation and deployment status may differ by component.

## Commercial and institutional model

The intended model combines:

- Physical construction kits.
- Educational programmes and facilitated workshops.
- Teacher and classroom digital access.
- Additional mission and curriculum modules.
- Institutional licensing, deployment, and integration.
- Sponsored educational and scientific outreach programmes.

For institutions, the programme provides the learning framework and a practical route to adoption; reusable kits support classroom delivery; digital missions and teacher tools support continued use. Product availability, pricing, and deployment terms are subject to validation and agreement.

## Explore qFoldIT

- [qFoldIT public website](https://qfoldit.github.io/)
- [qFoldIT on GitHub](https://github.com/qfoldit)

Further technical documentation and implementation repositories are maintained separately. Access to non-public project materials is provided through appropriate collaboration arrangements.

## Status and governance

Foldnite combines an established qFoldIT technical context with product concepts and work at different stages of development. Public descriptions distinguish between current capabilities, prototypes, design proposals, and planned features. No external partnership, licence, certification, or institutional deployment should be inferred unless it is separately documented and authorised for public disclosure.

**qFoldIT develops the scientific infrastructure. Foldnite turns it into hands-on learning and interactive missions. Scientific integrity, accountable workflows, and meaningful learning remain central to both.**
