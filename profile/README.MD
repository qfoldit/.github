<a href="https://www.cell.com/trends/biotechnology/abstract/S0167-7799(22)00034-8">
 <img alt="LEGO brick road to open science on the cover of Trends in Biotechnology, September 2022." src="https://qfoldit.github.io/assets/lego_biotech.png"/>
</a>

<p align="center">
  <img src="assets/img/Foldnite_Ed.png" alt="Foldnite — interactive scientific worlds and missions" width="100%"/>
</p>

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

Think of qFoldIT standards as shared labels, maps, plug-and-socket interfaces, and quality checklists. They let different teams, tools, and runtimes exchange information without losing its meaning.

| Standard family | Simple analogy and purpose | Status |
|---|---|---|
| **SOS, SKG and SEM** — Scientific Object Schema, Scientific Knowledge Graph, Scientific Execution Model | A data form, a relationship map, and a workflow: describe scientific objects, how they relate, and how work is carried out. | Internal architecture specifications |
| **VBMA and UAG** — Voxel–Block–Molecular Architecture; Universal Assembly Graph | A modular building grammar and an engine-neutral blueprint for composing scientific worlds and moving them between supported runtimes. | VBMA–SOS–UAG integration is draft v0.1; UAG is an evolving internal architecture |
| **FIC 1.0** — Foldnite Interoperability Contract | Shared plugs and sockets so Foldnite modules can exchange missions, objects, events, and results consistently. | Adopted internal requirement; end-to-end conformance is still being verified |
| **QSIS Core 1.0** — qFoldIT Scientific Interoperability Standard | A common service contract so scientific tools describe capabilities, jobs, results, and provenance consistently. | Adopted internal requirement; each provider and operation needs qualification |
| **Scientific Action Envelope 1.1 / Evidence 1.2** | A mission-bound work order and a controlled evidence record: keep authorised actions, validation, and evidence publication accountable and separate. | Internal contract versions; implementation and migration are tracked separately |
| **Validation, runtime and release profiles** | Quality checks and compatibility checklists: assess the right scientific claim and record what each runtime is ready to support. | Internal policies and architecture; readiness varies by service and runtime |
| **MCP provider, agent-skill and virtual-lab specifications** | Connector rules, reusable operating procedures, and lab-record templates for scientific tools, AI workflows, and virtual experiments. | A mix of drafts, schemas, and evolving implementations |
| **Quantum service and gameplay standards** | A service catalogue and interaction rules for assessing, requesting, and presenting quantum-compute access in a mission. | Marketplace 1.0 is an internal requirement; gameplay runtime 0.1 is a draft |
| **UAG-Asset and cross-cutting controls** | An asset passport and project-wide checklists for origin, rights, security, privacy, accessibility, safety, and quality. | Internal governance and release controls; scope-specific checks apply |

### What the status means

**Adopted internal requirement** means qFoldIT has approved a rule for systems it controls—not that ISO, IEC, IEEE, IETF, or another external body has ratified it, or that every implementation already passes. **Draft** means the design is still under review. **Architecture, schema, policy, or profile** describes a shared design or control; implementation and testing are assessed separately.

For example, FIC 1.0 and QSIS Core 1.0 are adopted internally, but each Foldnite block or scientific provider still needs the relevant conformance checks. A provider does not become QSIS-conformant simply by supporting MCP. A version number identifies the specification, not universal deployment or certification.

**MCP** is the open protocol that lets AI applications connect to tools and resources. **FIC** defines shared interoperability across Foldnite modules; **QSIS** adds qFoldIT's scientific workflow and provider rules. Detailed schemas and implementation controls remain in the technical repositories and are shared as appropriate.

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
