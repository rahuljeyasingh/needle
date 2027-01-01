# Needle — Cursor for Hardware Engineering

**Status** — Pre-implementation. Section 15 records the [confirmed decisions and open questions](#15-confirmed-decisions-and-implementation-defaults). The starting audience, delivery sequence, test values and pilot targets are proposals.

| Decision | Direction |
|---|---|
| Who to learn from first | Small mechatronics teams reviewing a prototype before ordering parts |
| What to prove first | [One motor substitution](#first-internal-demonstration) exposes a mounting mismatch, a driver limit and an encoder error before the team orders hardware |
| What to build next | [Extend the same design](#13-development-roadmap) into a working axis, then a robotic arm. Reuse its drive system in a mobile robot and test the architecture on a temperature controller |
| When to release publicly | [All three products](#14-first-release-acceptance-criteria) can go from a brief to an editable prototype package with current evidence and a physical test plan |

## 1. Product vision

**Needle is an AI-native hardware engineering platform that turns a product idea into a complete, virtually tested, buildable hardware design.**

Engineers work with Needle in a browser to define requirements, choose components, edit designs, simulate the product and prepare a prototype package. Needle runs as a managed cloud service built in Rust, with GPU acceleration where supported.

The objective is to **maximise the probability that a hardware product works on its first physical build**.

### Example experience at public release

> Build me a six-axis desktop robotic arm capable of lifting 2 kg, with a reach of 600 mm, positional accuracy of 0.5 mm and a manufacturing budget of £800.

1. Clarify operating conditions, performance, budget and manufacturing constraints. Compare mechanical, electrical and control architectures.
2. Calculate torque, power, structural and thermal requirements. Select motors, bearings, gearboxes, controllers and sensors.
3. Design the assembly, PCB and wiring harnesses. Generate firmware, motion planning and control algorithms.
4. Run the virtual arm through mechanical, electrical, thermal, firmware and robotics tests. Diagnose failures, review corrections and rerun affected checks.
5. Deliver editable source, manufacturing files, verification evidence and a physical test plan.

---

## 2. Product philosophy

Needle should combine the capabilities of several engineering disciplines into one coherent environment.

| Engineering capability | Reference products |
|---|---|
| AI-assisted development | Cursor |
| Mechanical CAD | SOLIDWORKS, Siemens NX |
| Multiphysics simulation | ANSYS, COMSOL |
| Electronics and PCB design | Altium Designer, KiCad |
| Electrical engineering | EPLAN |
| Embedded software development | VS Code, PlatformIO |
| Control systems | MATLAB, Simulink |
| Robotics simulation | NVIDIA Isaac Sim, Gazebo |
| Product lifecycle management | Teamcenter |
| Manufacturing preparation | Fusion, Siemens NX CAM |

These products establish capability benchmarks. Needle will develop its own interface, engineering model and workflows.

### Core principle

Every engineering discipline must share a common understanding of the product.

When a user changes a motor, Needle should trace the effect through mounting dimensions, clearances, loads, driver ratings, PCB traces, connectors, battery capacity, thermal dissipation, firmware, control tuning and cost. It should explain which results need another run and which remain valid. This is the core capability to prove first.

### First internal demonstration

An engineer is ready to order parts for a powered joint. The specified gearmotor is unavailable. The engineer asks, “Can I use motor B and keep the same bracket, driver and firmware?” Needle should answer with the affected dimensions, limits, code and evidence. The engineer can inspect each finding, try a repair and export the revised design.

A single axis exercises mechanics, electrical design and software before the team builds full editors. Its drive components can later serve both robots. Use **synthetic catalogue records** at one fixed operating point so an engineer can check each result independently.

| Check | Revision 1 with motor A | Revision 2 after substituting B alone | Revision 3 after reviewed repairs |
|---|---|---|---|
| Mounting hole spacing, within ±0.1 mm | 24 mm motor and 24 mm bracket | 28 mm motor against 24 mm bracket fails | Regenerate bracket at 28 mm and remeasure the geometry |
| Current demand ≤ configured driver allowance | 1.0 A ≤ 1.5 A | 1.8 A exceeds 1.5 A | Select a compatible 2.0 A driver and recheck the affected interfaces |
| Reported speed at 60 rpm, within ±1 rpm | 100 rising edges per output revolution and a matching decoder give 60 rpm | B emits 200 edges per revolution. The old decoder reports 120 rpm | Set the decoder to 200, rebuild and confirm 60 rpm |

Generate the one-second pulse trace from the motor record, independently of the firmware setting. At one output revolution per second the trace contains 100 or 200 edges. The decoder reports `60 × counted edges / configured edges per revolution` in rpm for this window. Changing both inputs automatically would hide the fault.

Preview the affected paths, then evaluate each revision. **The three checks must pass, fail together after the swap, then pass again after repair.** An unrelated base-plate dimension check stays current, a manual annotation survives, and the bill of materials (BOM) and bracket drawing reflect the repairs. Reopening revision 1 still shows motor A. Export a draft. A prototype package must also meet the [release criteria](#release-decisions).

---

## 3. The Needle engineering workspace

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ NEEDLE    Project / Atlas Robot          Saved     Compute    Share      │
├──────────────────────────────────────────────────────────────────────────┤
│ System   CAD   Electronics   Electrical   Firmware   Controls   Simulate │
├───────────────┬──────────────────────────────────────┬───────────────────┤
│               │                                      │ NEEDLE AI         │
│ PRODUCT       │                                      │                   │
│               │                                      │ Ask  Edit  Agent  │
│ ▾ Requirements│                                      │                   │
│ ▾ Architecture│                                      │ The shoulder      │
│               │                                      │ motor exceeds its │
│ ▾ Mechanical  │                                      │ continuous torque │
│   Base        │                                      │ rating.           │
│   Shoulder    │         Active Engineering           │                   │
│   Elbow       │             Workspace                │ Proposed changes  │
│   Gripper     │                                      │                   │
│               │                                      │ + Gear reduction  │
│ ▾ Electronics │                                      │ ~ Motor mount     │
│ ▾ Electrical  │                                      │ ~ PID tuning      │
│ ▾ Firmware    │                                      │                   │
│ ▾ Controls    │                                      │ Cost change +£12  │
│               ├──────────────────────────────────────┤                   │
│ ▾ Simulations │ Tests   Diagnostics   Results   Logs │ [Review] [Apply]  │
│ ▾ BOM         │                                      │                   │
│ ▾ Releases    │ 124 Passed   3 Failed   8 Pending    │ Ask Needle...     │
├───────────────┴──────────────────────────────────────┴───────────────────┤
│ GPU Active       Cloud Compute       Revision 42       Engineering Mode  │
└──────────────────────────────────────────────────────────────────────────┘
```

Users can open editors side by side. Selecting a motor in the assembly links directly to its electrical connections, driver circuit, firmware configuration, simulation model and supplier information.

For the first demonstration, the centre pane needs a dimensioned bracket, a driver connection and an editable decoder setting. The review panel shows **before and after**, the source for each value, the path to each affected check, the change in BOM cost and the estimated cost of rerunning checks. Selecting a failure opens the input that caused it. Allow the engineer to compare a repair with reverting the substitution.

---

## 4. Needle AI — The engineering agent

### 4.1 Interaction modes

Users can switch between interaction modes at any time.

| Mode | Behaviour |
|---|---|
| **Ask** | Answer engineering questions and inspect project context |
| **Copilot** | Suggest features, components, connections and code inline |
| **Edit** | Perform specifically requested changes |
| **Plan** | Develop an engineering implementation plan for review |
| **Agent** | Execute multi-step engineering tasks with configurable approvals |
| **Autonomous** | Work independently within user-defined constraints |
| **Manual** | Give the engineer direct control over editing |

Autonomy can be configured globally, per project, per discipline or per task.

For example, a user can delegate mechanical design, require approval for PCB modifications and personally write the firmware.

### 4.2 Engineering intelligence

Needle will coordinate specialised AI capabilities across a shared product model.

| Specialist | Responsibility |
|---|---|
| Systems engineer | Requirements, architecture, interfaces and trade-offs |
| Mechanical engineer | Geometry, assemblies, tolerances and material selection |
| Electronics engineer | Schematics, circuit design and PCB layout |
| Electrical engineer | Power distribution, protection, wiring and connectors |
| Embedded engineer | Firmware, drivers, communication and diagnostics |
| Controls engineer | Dynamic models, controllers and stability analysis |
| Simulation engineer | Study configuration, execution and interpretation |
| Robotics engineer | Kinematics, motion planning and environment testing |
| Manufacturing engineer | Manufacturability, tooling and assembly |
| Verification engineer | Requirements coverage, test generation and failure analysis |
| Sourcing engineer | Component availability, alternatives, pricing and BOM |

These specialists will operate through a common orchestration layer and structured engineering tools. They may execute independent tasks concurrently while coordinating changes to shared interfaces.

### 4.3 Agent workflow

```text
       Product idea
            │
            ▼
    Clarify requirements
            │
            ▼
    Generate architecture
            │
            ▼
    Design subsystems ◄───────────────┐
            │                         │
            ▼                         │
    Integrate complete product        │
            │                         │
            ▼                         │
    Execute verification suite        │
            ├── Failed ──► Diagnose ──┘
            │              and redesign
            ├── Inconclusive ──► Request evidence or stop
            ▼
          Passed
            │
            ▼
      Release review
            │
            ▼
     Prototype package
```

### 4.4 Review and execution

Begin with one assistant using typed engineering tools. Add specialists when tests show where separate context or parallel work improves the outcome.

1. **Read** the selected revision and cite the project entities or catalogue sources used. Flag missing data and separate assumptions from confirmed requirements.
2. **Propose** a change against that revision. Show edits, affected tests, unresolved references, estimated spend and any external data transfer before execution.
3. **Apply** only the reviewed changes within the user's delegated scope. Reject an approval if its base revision or proposed edits have changed. Preserve intervening manual work and show a fresh diff.
4. **Verify** through the same tools available to a human. The agent can explain results. Only the verification engine can issue a verdict from evidence. Changing a requirement, tolerance or test to resolve a failure requires a separate, visible review.
5. **Stop** on a missing decision, scope violation, exhausted budget or repeated failure. Return the last valid revision, attempted fixes and outstanding checks. Log the proposal, actor, approval, tool versions, costs and outcome.

Run the same reviewed edit manually, with a recorded proposal and with the live assistant. All three paths must produce equivalent engineering results. Reserve prototype approval for a human reviewer.

---

## 5. Engineering modules

Sections 5–7 describe the full capability roadmap. For the first public release, implement the native editing operations, studies and exports needed to complete all three [reference products](#reference-products-and-failure-tests). Record any remaining feature as planned in the support matrix.

### 5.1 Systems engineering

Structure the brief around functions, performance, cost, quantity, manufacturing, environment, energy, size, weight, reliability and interfaces. Record alternatives, trade studies and failure modes against the subsystem diagram. Mark each constraint as mandatory or a preference. Surface conflicts before generating geometry.

Turn each mandatory requirement into a testable statement. Record a stable ID, owner, source, operating conditions, units, acceptance rule, verification method and when evidence is required. Ask for missing conditions that could change the design.

For the arm brief, clarify whether the 2 kg payload must be supported at full extension, whether 0.5 mm refers to absolute error or repeatability, and what the £800 includes. Keep unresolved targets visible. If no candidate meets all constraints, show which constraints conflict and ask the engineer to choose a trade-off.

### 5.2 Mechanical CAD

Needle will target professional mechanical CAD capabilities comparable in breadth to [SOLIDWORKS Design](https://www.solidworks.com/product/solidworks-design) and [Siemens NX Design](https://www.siemens.com/en-gb/technology/nx-cad-mach-bundles/).

| Workbench | Features |
|---|---|
| Sketching | 2D and 3D sketches, dimensions, equations, geometric constraints, splines and external references |
| Parametric modelling | Extrusion, revolution, sweep, loft, shell, ribs, draft, holes, threads and patterns |
| Direct modelling | Move, offset, replace, delete and resize faces, with geometric relationship recognition |
| Surface modelling | Boundary surfaces, trimming, knitting, filling, blending and continuity analysis |
| Freeform design | Subdivision surfaces, control-point editing and curvature inspection |
| Multi-body modelling | Boolean operations, splitting, combining and derived bodies |
| Assemblies | Mates, joints, constraints, subassemblies, configurations and exploded views |
| Top-down design | In-context editing, master sketches, linked parameters and skeleton models |
| Mechanisms | Kinematics, motion limits, collision detection and interference analysis |
| Sheet metal | Flanges, bends, hems, reliefs, unfolding and flat patterns |
| Weldments | Structural profiles, frame generation, joints and cut lists |
| Routing | Pipes, tubes, cables, harnesses and ducts |
| Tooling | Mold preparation, parting surfaces, draft and undercut analysis |
| Reverse engineering | Mesh import, scan inspection and surface reconstruction |
| Engineering drawings | Associative views, sections, details, dimensions, tolerances and BOM tables |
| Model-based definition | GD&T, PMI and manufacturing annotations |
| Design automation | Equations, configurations, reusable features, templates and scripting |
| Inspection | Mass properties, thickness, clearances, curvature and manufacturability checks |
| Visualisation | Materials, appearances, lighting, section views and photorealistic rendering |

### 5.3 Electronics and PCB design

- Capture hierarchical schematics, choose parts linked to datasheets and manage symbols, footprints and simulation models.
- Design power supplies and protection circuits, simulate behaviour and run electrical rule checks.
- Set board stack-ups, route interactively or automatically, match differential pairs and lengths, and add copper pours and thermal reliefs.
- Check design rules and inspect a 3D board against enclosure, connector and mounting geometry. Generate fabrication and assembly files.

Start with supported low-voltage embedded designs. Qualify one two-layer board before adding four-layer designs. Track footprint, symbol and simulation coverage separately for each part.

### 5.4 Electrical engineering

- Define power distribution, grounding, shielding, protection, connectors, terminals and pin-to-pin connectivity.
- Calculate wire gauge and voltage drop. Route harnesses through assemblies and check lengths, bend constraints and continuity.
- Produce schematics, wire labels, terminal schedules and assembly instructions from the same connection records.

### 5.5 Firmware development

- Generate Rust, C and C++ projects with board configuration, pin and peripheral mappings, hardware abstractions, drivers, real-time tasks and communication protocols.
- Provide language server integration, dependency management, repeatable builds, debugging, diagnostics, unit and integration tests, emulation, flashing and calibration instructions.

Evaluate a single STM32 and Zephyr target first. Publish support per peripheral and test scenario. A successful build establishes compilation only.

### 5.6 Control systems

- Build dynamic models using block diagrams, transfer functions and state-space representations.
- Tune discrete controllers with PID, feedforward, sensor filtering, saturation and actuator limits. Inspect stability, frequency response and step response.
- Generate embedded control code and compare its closed-loop response against the design model.

### 5.7 Robotics engineering

- Define links, joints, sensors and actuators. Solve forward and inverse kinematics and simulate dynamics.
- Plan motion and trajectories, avoid collisions and test navigation in virtual environments with varying terrain, gravity, friction and payload.
- Support ROS 2 integration and URDF and MJCF interoperability as the reference designs require.

---

## 6. CAE and multiphysics simulation

Needle will provide a unified simulation environment with automatic mesh generation and solver configuration.

| Simulation domain | Capabilities |
|---|---|
| Structural | Stress, strain, displacement, deformation and safety factors |
| Thermal | Conduction, convection, heat generation and transient temperature |
| CFD | Internal and external flow, pressure, velocity, drag and lift |
| Multibody dynamics | Forces, motion, joints, torque and contact |
| Electronics | DC, AC and transient circuit simulation |
| Electrical | Power consumption, current distribution and voltage drop |
| Electromechanical | Motor loads, actuator response and energy consumption |
| Control systems | Stability, accuracy, response time and disturbance rejection |
| Robotics | Complete robot operation in virtual environments |
| Multiphysics | Thermal stress, conjugate heat transfer and fluid-structure interaction |

The longer-term solver roadmap includes nonlinear materials, fatigue, vibration, electromagnetics, signal integrity, battery degradation, acoustics and additional coupled physics.

### Guided simulation setup

Users define physical conditions and objectives. Needle prepares the numerical configuration.

Offer **Quick**, **Balanced** and **Detailed** presets for compute effort. Show the chosen mesh, refinement, time step, solver settings, convergence history and estimated cost. A preset alone cannot establish accuracy.

Before a solver can supply release evidence, define its supported range, independent reference case, error tolerance and convergence rule. Run a known case, a boundary case and a deliberately invalid case. Where applicable, refine the mesh or time step and compare the quantity used in the decision. Save results by solver version and execution backend. A failed benchmark disqualifies that configuration until corrected.

---

## 7. The complete virtual product

The most important engineering capability in Needle is the ability to execute the complete product as a connected virtual system.

For a robotic arm, this means the actual control software interacts with simulated electronics, motors, sensors and mechanical components.

```text
          Firmware / Control Software ◄──────┐
                       │                     │
              Virtual MCU and I/O            │
                       │                     │
               Motor Controller              │
                       │                     │
           Electrical Circuit Model          │
                       │                     │
               Motor / Actuator              │
                       │                     │
             Mechanical Assembly             │
                       │                     │
              Physics Environment            │
                       │                     │
              Encoders and Sensors ──────────┘
```

Additional coupled calculations track power, temperatures, structural loads and component operating limits.

### Simulation execution

Use a Rust orchestration service with a shared simulation clock, typed signals, unit-aware interfaces and configurable coupling intervals.

Select the method for each requirement. A structural study and processor emulation answer different questions. One cannot substitute for the other.

1. **System-level simulation** using reduced-order component models for rapid iteration.
2. **Software-in-the-loop** using the actual control code connected to virtual hardware.
3. **Processor emulation** using compiled firmware on supported virtual microcontrollers.
4. **High-fidelity engineering studies** using dedicated structural, thermal, circuit and fluid solvers.
5. **Coupled multiphysics** where physical domains exchange loads, fields and responses.

Start by replaying a known input trace through the real decoder. Then close the loop around one simulated axis. Use a recorded scenario with initial state, sample periods, signal units and directions, event order, random seed where applicable, and a stop condition. Compare the trace with an independently specified response before adding more axes.

Record model limits for every run. If a required peripheral is missing, a signal goes out of range or the coupled calculation fails to converge, preserve diagnostics and withhold a passing verdict. A simplified replacement needs its own declared scope and evidence.

---

## 8. Verification and first-build confidence

Needle will treat verification as a continuous engineering activity.

### Automated test categories

| Category | Example verification |
|---|---|
| Mechanical | Assembly interference, tolerances and maximum stress |
| Electrical | Current limits, voltage drop and connector polarity |
| Electronics | Circuit behaviour, PCB clearance and component ratings |
| Firmware | Compilation, logic, timing and peripheral interactions |
| Controls | Stability, overshoot and tracking accuracy |
| Robotics | Reachability, collision avoidance and payload handling |
| Thermal | Component operating temperatures and cooling performance |
| Integration | Consistency between PCB, wiring, mechanics and firmware |
| Manufacturing | Fabrication constraints and assembly accessibility |
| Fault behaviour | Sensor loss, actuator saturation and power interruption |

### Engineering verification dashboard

```text
PRODUCT VERIFICATION                           Revision 42
──────────────────────────────────────────────────────────

Requirements verified                          86 / 92

Mechanical integrity                           PASSED
Electrical connectivity                        PASSED
PCB design rules                               PASSED
Firmware compilation                           PASSED
Controller stability                           PASSED
Thermal performance                            FAILED
Assembly accessibility                         PASSED
Emergency stop response                        UNVERIFIED

Outstanding issues
  • Motor driver temperature exceeds configured limit.
  • Emergency stop requires physical bench verification.
  • Gearbox backlash model requires supplier confirmation.

Release status                                 BLOCKED
```

### How to decide whether a check passes

Link each result to its requirement and acceptance rule, revision, inputs and units, model and fidelity, scenario, tool versions, numerical settings, measured or calculated value, uncertainty and raw evidence. Show the margin to the limit. If the uncertainty interval straddles the limit and the rule cannot resolve it, mark the check unverified.

| Status | Meaning for the selected revision |
|---|---|
| Passed | Valid evidence meets the agreed rule within the supported range |
| Failed | Valid evidence violates the agreed rule |
| Unverified | Evidence is missing, inconclusive or unusable |
| Unsupported | No qualified method covers the required condition or feature |
| Outdated | Earlier evidence exists but a relevant input or rule has changed |

Track job state separately. A completed job can demonstrate a failed design. A timeout, cancellation or solver error supplies no new verdict. Preserve the last valid result for matching inputs and show the failed attempt alongside it.

### Release decisions

Classify checks when agreeing requirements. A **prototype prerequisite** needs current passing evidence before release. A **bench check** requires a physical prototype and stays visibly unverified until measured. An **advisory check** informs the reviewer. Record changes to these classifications in the revision history.

- **Draft** exports allow inspection at any stage. Mark the package and report with the missing checks, failures and unsupported features.
- **Prototype** exports require all prerequisites to pass, a complete package, and a named reviewer to accept the documented residual risks. Every outstanding bench check needs an owner, procedure, acceptance rule and link to its requirement. The agent cannot waive a blocker.
- **Physical results** attach to the exact package and as-built configuration. Record substitutions, deviations and rework. A failed required bench check blocks reissue of the affected design. To build a corrected prototype, review the cause, correction, updated virtual evidence and retest plan. Keep the original failure visible and the new bench check unverified until retested.

**First-build success is an engineering objective. Virtual tests cannot guarantee it.** Physical variation, manufacturing defects, inaccurate component models and unmodelled behaviour remain possible. Needle will explicitly identify these uncertainties and generate corresponding physical tests.

---

## 9. Component sourcing and manufacturing

Ask for target cost, quantity, region, performance, available manufacturing processes and preferred or prohibited parts. Compare supplier quotes, lead times, lifecycle status and technical compatibility. Link each part to its engineering representations.

```text
Component
├── Manufacturer and part number
├── Mechanical CAD model
├── Electrical symbol
├── PCB footprint
├── Pin definitions
├── Electrical characteristics
├── Simulation models
├── Thermal properties
├── Firmware driver
├── Datasheet
├── Supplier listings
└── Approved alternatives
```

Components with missing or uncertain engineering data will be flagged. AI-generated component properties cannot silently replace verified manufacturer data.

For each engineering value, store its units, operating conditions, source revision and location, and whether it was supplied, measured, derived or assumed. Keep catalogue versions immutable. Record quote date, currency, quantity and region separately. A price refresh can change a budget verdict without invalidating mechanical evidence. A part substitution always goes through change review.

### Prototype build package

```text
Product-Release/
├── manifest.json
├── 01-Requirements/
├── 02-System-Architecture/
├── 03-Mechanical/
│   ├── Editable-CAD/
│   ├── STEP/
│   ├── STL/
│   └── Engineering-Drawings/
├── 04-Electronics/
│   ├── Schematics/
│   ├── Editable-PCB/
│   ├── Gerbers/
│   ├── Drill-Files/
│   └── Pick-and-Place/
├── 05-Electrical/
│   ├── Wiring-Diagrams/
│   ├── Harness-Drawings/
│   └── Connection-Tables/
├── 06-Firmware/
│   ├── Source/
│   ├── Build-Configuration/
│   └── Binaries/
├── 07-Control-Models/
├── 08-Simulation/
├── 09-Bill-of-Materials/
├── 10-Assembly-Instructions/
├── 11-Flashing-and-Calibration/
├── 12-Verification-Reports/
├── 13-Physical-Test-Plan/
└── 14-Known-Risks/
```

All deliverables will include editable source representations. External interoperability will initially use established neutral formats, KiCad projects, standard engineering interchange formats and source-code repositories.

The manifest pins the product revision, catalogue versions, build instructions, tool versions, evidence IDs, approval record and file checksums. Before issuing a prototype package, reopen the editable files in a clean environment, rebuild firmware and compare critical dimensions, nets, pin mappings and BOM quantities with the approved design. Record unsupported or lossy conversions. A missing required feature blocks export as a prototype.

Native SOLIDWORKS and NX translators will be evaluated separately. Preservation of proprietary feature history must be demonstrated before being advertised.

---

## 10. Technical architecture

### First deployment

Begin with a Rust engineering library that can replay the motor substitution without a browser or AI provider. Use it from a single application service and a separate worker process. Keep the browser responsible for interaction and rendering. The service authorises edits, stores revisions and schedules work. Workers read immutable snapshots and return versioned artifacts and diagnostics.

Use PostgreSQL for project records, typed relationships, revisions and initial job tracking. Put large geometry, binaries and result traces in object storage. Give each job an input fingerprint, resource budget and cancellation path. Retrying a job must not duplicate a release or overwrite newer work.

Start with a CPU reference path for the engineering checks and a dimensioned browser view. Introduce GPU execution, distributed scheduling and dedicated services as measured workloads justify them. Record latency and cost per completed change from the first pilot.

### Candidate stack for the full platform

| Subsystem | Proposed technology |
|---|---|
| Primary programming language | Rust |
| Browser application | Leptos and WebAssembly |
| GPU rendering | wgpu, WebGPU and WGSL |
| Backend | Axum, Tokio |
| Geometry kernel | Open CASCADE through isolated Rust bindings |
| Parametric modelling | Native Rust feature and constraint engine |
| Electronics interchange | KiCad-compatible project formats |
| Circuit simulation | ngspice |
| Structural and thermal solvers | CalculiX |
| CFD | OpenFOAM |
| Meshing | Gmsh and dedicated CFD meshing utilities |
| Multiphysics coupling | preCICE |
| Robotics dynamics | MuJoCo |
| Firmware emulation | Renode |
| Control systems | Rust numerical libraries and FMI-compatible interfaces |
| Data storage | PostgreSQL |
| Engineering artifacts | S3-compatible object storage |
| Job orchestration | Rust scheduler and durable job queue |
| Authentication | OpenID Connect |
| Cloud deployment | Docker and Kubernetes |
| Observability | OpenTelemetry, Prometheus and Grafana |

Needle will own its application, project model, AI orchestration, engineering interfaces and compute infrastructure in Rust.

Established engineering kernels and solvers will be integrated through replaceable adapters. Relevant foundations include [preCICE solver adapters](https://precice.org/docs/adapters/overview/), [KiCad automation](https://docs.kicad.org/master/en/cli/cli.html), [MuJoCo dynamics](https://mujoco.readthedocs.io/en/latest/overview.html) and [Renode hardware emulation](https://renode.readthedocs.io/en/latest/introduction/supported-boards.html).

Each integration must undergo numerical validation, licensing review and compatibility testing.

### Platform architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                    NEEDLE WEB APPLICATION                   │
│                                                             │
│ CAD │ ECAD │ Wiring │ Firmware │ Controls │ Simulation │ AI │
│                    Rust + WebAssembly                       │
└──────────────────────────────┬──────────────────────────────┘
                               │
┌──────────────────────────────┴──────────────────────────────┐
│                    NEEDLE CLOUD PLATFORM                    │
│                                                             │
│ Authentication     Projects      Collaboration     Billing  │
│                                                             │
│                AI Engineering Orchestrator                  │
│                                                             │
│                 Unified Engineering Model                   │
│                                                             │
│       Dependency Engine          Verification Engine        │
└──────────────┬───────────────────────┬──────────────────────┘
               │                       │
      ┌────────┴──────────┐   ┌────────┴────────────────┐
      │ Compute Scheduler │   │ Engineering Data Layer  │
      └────────┬──────────┘   │                         │
               │              │ Product Graph           │
       ┌───────┼───────┐      │ Project Revisions       │
       │       │       │      │ Component Catalogue     │
      CPU     GPU     HPC     │ Simulation Artifacts    │
       │       │       │      │ Manufacturing Files     │
       └───────┼───────┘      └─────────────────────────┘
               │
    ┌──────────┴──────────┐
    │ Engineering Workers │
    │                     │
    │ Geometry            │
    │ Electronics         │
    │ Firmware            │
    │ Multiphysics        │
    │ Robotics            │
    │ Verification        │
    └─────────────────────┘
```

### GPU utilisation

Select acceleration automatically for compatible rendering, visualisation, inference, simulation batches and design optimisation workloads. Keep a CPU path where supported. Qualify numerical equivalence for each GPU implementation before using it for verification.

---

## 11. Unified engineering data model

Needle's central data structure is a versioned **product graph**. Stable IDs identify requirements, parts, instances, ports, features, parameters, source files, tests and results across revisions. Keep a catalogue definition distinct from each installed instance. Two joints can use the same motor with different loads.

### What depends on what

Separate physical connections from the inputs required to calculate a result. A controller and motor can form a physical feedback loop. Schedule the loop as one study with the clock and coupling rules in section 7. Other jobs declare the specific values and artifacts they read.

```text
Motor instance → catalogue version
  Hole spacing ────────────→ fit check ← bracket geometry
  Operating current ───────→ current check ← driver allowance
  Edges per revolution ────→ pulse trace ──┐
Decoder setting → compiled decoder ────────┴─→ speed check ← speed requirement
Part number + quantity → priced BOM ← supplier quote
                         priced BOM → cost check ← budget
```

The graph owns identities, interface contracts and references to versioned source. Editors own editable geometry, schematics and code. Use explicit links between them. A generated mesh, drawing or binary records its source and generator. Never overwrite edited source with a regenerated derivative. If a face, pin or other reference becomes ambiguous after regeneration, request a repair and block dependent checks.

### Edit, run and reuse

1. **Preview the impact** of typed operations against a base revision. Validate permissions, units, references and schema. Reject malformed edits. Allow an incompatible part in a draft so the engineer can diagnose it.
2. **Commit all changes together** if the reviewed revision still matches. Create an immutable revision and immediately mark affected results outdated. Undo creates another revision. A stale proposal needs fresh review.
3. **Run jobs against a snapshot** after commit. A late result belongs to its original snapshot and cannot clear a newer failure.
4. **Reuse evidence** only when the full input fingerprint matches, including transitive dependencies, source, scenario, model, tool version, backend and settings. Preserve the original run ID. A changed limit requires a fresh verdict even if the measurement is reusable. If dependencies are uncertain, rerun the enclosing study.

In regression tests, compare each incremental run with a clean run of the same revision. Require identical verdicts and quantities within the declared tolerance. Check the set of jobs rerun separately to detect wasted work.

---

## 12. Cloud SaaS and intellectual property

Provide individual and organisation accounts with private workspaces, team reviews and role-based permissions. Isolate each tenant's storage and compute. Encrypt data in transit and at rest. Support revision recovery, configurable retention, compute quotas and cost estimates.

Require explicit project approval before sending engineering data to an external AI provider. Keep provider access behind a common interface for future private inference and self-hosting.

Before handling private pilot data, demonstrate that a second tenant cannot read a project, job log or artifact via any access path under test. Run imported builds and tools in disposable workers with scoped credentials, resource limits and outbound access disabled by default. Treat imported files as data, never as instructions to the agent.

Test a full manual review with provider access disabled. When enabled, disclose the provider and data scope, record consent and stop new transfers on revocation. Test recovery of a project and its evidence from backup, cancellation at the agreed spending cap and deletion under the configured retention policy.

---

## 13. Development roadmap

Start two activities in parallel. Build the synthetic motor example and interview engineers about their last late component change. Ask for the artifacts they checked, errors they missed and time spent reaching a decision. Use those observations to choose pilot tasks and test whether substitution review is a frequent enough problem to justify this starting point.

### Milestones and exit tests

| Stage | Build | Evidence to advance |
|---|---|---|
| **M0 • Define the cases** | Prepare the synthetic axis and draft all three briefs, catalogue boundaries and manufacturing processes | Start M1 as soon as an engineer can independently compute the three expected revisions. Resolve the public test matrix in parallel with M1 and M2 |
| **M1 • Replay the change** | Rust library and command-line runner for typed edits, revision history, dependency tracking, simple geometry and a compiled decoder | A single command runs the three revisions offline, reports exactly the expected failures, retains unrelated evidence and agrees with a clean rerun |
| **M2 • Review in the browser** | Editable bracket, driver connection, firmware setting, BOM, results, draft export and AI proposal review | A user completes the section 2 demonstration manually and with AI. Stale approval, cancellation and conflicting manual edits are tested. The draft reopens with matching dimensions, code and evidence |
| **M3 • Pilot a real axis** | Qualify a small real catalogue, one board, wiring, a firmware target and a closed-loop study. Add private project controls | Pass section 12 before inviting teams. Compare simulated and measured speed under the same load against an agreed tolerance. Resolve discrepancies and meet the pilot goals below |
| **M4 • Complete the arm** | Extend the axis to product A with native editing, custom PCB, multi-axis control, qualified studies and packaging | A reviewer can reproduce A from a brief, detect and repair the seeded fault and independently rebuild its package |
| **M5 • Prove reuse** | Complete B and C. Reuse the same product graph, editors, approval path and verification engine. Add navigation, thermal and airflow studies as required | All three pass section 14 on the same platform version. A new component variant exercises the workflow without a product-specific script |
| **M6 • Public release** | Publish the support matrix, limitations, sample projects and reproducible packages. Exercise bounded autonomous work | Repeat the release suite from clean projects. No open prerequisite failures, unsupported mandatory workflows, cross-tenant access or unapproved spend in the test suite |
| **Expansion** | Prioritise additional specialist workbenches, solver families, targets and enterprise deployments | Each addition has user demand, a qualified integration and a regression case |

### First implementation tasks

1. Write the motor records, bracket geometry, decoder source, quote and expected outputs as small versioned fixtures. Include a driver record, an unrelated base-plate check and one manually edited annotation.
2. Write failing tests for A → B → repaired B, an exact limit, a missing rating, incompatible units and a result that finishes after a newer revision. Missing evidence must never become a pass.
3. Implement the typed edit and revision store. Connect the fit and current checks, then compile the decoder and feed it the independent pulse trace.
4. Print the before-and-after values, dependency paths, verdicts and BOM changes. Add clean replay and selective rerun tests to continuous integration. Use this same runner behind the first browser view.

Defer a general sketcher, full routing, a broad supplier feed, coupled CFD, multi-agent coordination and a GPU cluster until a milestone needs them. Early feasibility experiments can proceed alongside the first implementation.

### Pilot decision

Recruit five engineers who routinely approve mechatronic changes. Each reviews a faulty substitute and a compatible one in their current workflow, then a matched pair in Needle, or vice versa. Vary tool order and case assignment. Record the correct decisions and reasons independently in advance.

Proposed goals for Needle are **at least four of five engineers correctly completing both reviews unaided**, **zero missed seeded blockers** and **lower median time to a correct decision** across matched cases completed correctly in both tools. Record incomplete tasks, false alarms, unnecessary reruns and cost per review separately. If the goals are missed, fix missed defects first, observe where reviewers stall and repeat the pilot before expanding the editors.

Track the longer-term outcome per frozen prototype package. Record how many first assemblies meet their agreed bench criteria without a design change, how many need rework and how many remain untested. Link each miss to a design error, model limitation, manufacturing deviation or unresolved cause.

---

## 14. First-release acceptance criteria

The first public release must demonstrate three complete engineering workflows using a defined catalogue of supported components and manufacturing processes. By the end of M2, freeze a versioned brief for each product with numeric targets, units, tolerances, scenarios and required methods. The opening arm example is a candidate brief. Its feasibility and cost are still open.

### Reference products and failure tests

| Product | Editable design and required studies | Deliberate fault and expected evidence |
|---|---|---|
| **A • Robotic arm** | Multi-axis assembly, motors, actuators, encoders, custom controller PCB, wiring and embedded firmware. Inverse kinematics, closed-loop control, structural and thermal analysis | Introduce an incorrect encoder scale. Detect the position error on a specified loaded trajectory using independent joint state. Restore the scale and rerun payload, accuracy and collision checks |
| **B • Autonomous mobile robot** | Chassis, battery, power distribution, motor drivers, sensor interfaces, custom PCB, wiring and firmware. Navigation, obstacle avoidance, traction, terrain and runtime studies | Substitute a lower-capacity battery chosen to miss the route runtime target. Report the shortfall, correct it and repeat the route. Separately exercise sensor loss and compare the response with the fault requirement |
| **C • Temperature-controlled device** | Enclosure, heating or cooling subsystem, sensors, custom PCB, power management and embedded closed-loop control. Thermal and airflow analysis | Disable the specified sensor-failure response. Inject loss of the temperature signal and detect the missing response. Restore it and verify both sensor-loss and overtemperature cases |

### Common acceptance run

Run these steps for **each** product. Store the brief, inputs, commands, evidence and package together so a second engineer can repeat the review.

1. Start from a natural-language brief and the supported catalogue. Resolve missing constraints, compare alternatives and approve measurable requirements before generating the design.
2. Open and edit the native designs across disciplines. Confirm geometry, connections, firmware pin mappings and the sourced BOM agree. Compile the firmware and run the agreed scenarios using actual control code and supported emulation. Establish a passing baseline for all prerequisites.
3. Inject the specified fault. Require the correct diagnostic, linked evidence and a blocked prototype release. Check a valid alternative as a control. A generic job failure does not count as detection.
4. Review a correction without weakening the criteria. Revalidate affected checks and compare with a clean run. Repeat one change on a variant withheld from development to expose hard-coded answers.
5. Produce the section 9 package and pass the independent reopen and rebuild checks. Include known risks, unverified behaviour and the physical test plan. Apply the section 8 release decision and record approval.

Individual solver integrations must pass independent analytical or numerical benchmarks before their results count towards these demonstrations. Publish coverage per component, operation, target, peripheral, solver and export format. A missing mandatory capability keeps the relevant workflow open.

---

## 15. Confirmed decisions and implementation defaults

| Decision | Direction |
|---|---|
| Product name | Needle |
| Vision | Cursor for Hardware Engineering |
| Product scope | Complete hardware product development |
| Primary language | Rust |
| Delivery | Browser-based managed cloud SaaS |
| GPU | Automatic acceleration when supported |
| Engineering interaction | Manual, AI-assisted, approval-based and autonomous |
| CAD ambition | Professional mechanical CAD with progressively expanded specialist tools |
| Simulation | General-purpose, integrated multiphysics |
| Firmware verification | Actual control code in virtual hardware environments and compiled firmware emulation on supported chips |
| Editing | Native Needle editors across disciplines |
| Export | Editable engineering files and fabrication packages |
| Sourcing | Cost, quantity, region and performance driven |
| AI privacy | Explicit project-level external provider approval |
| Initial release | Three complete reference products with supported components and processes |
| Validation target | Virtually verified prototype package with physical test plan |

### Open decisions and feasibility tests

The stack in section 10, initial microcontroller family and exchange formats are candidates. Record each decision with the fixture, observed result, version, limitations and reason for selecting or rejecting the option.

| Question | Test and decision point | If it fails |
|---|---|---|
| Can geometry references survive edits? | Before M2, change the bracket hole pattern and regenerate the drawing. Check references and dimensions after reopening | Limit the first editor to validated features and surface ambiguous references for repair |
| Can the board survive exchange? | Before M3, export and reopen one board. Compare net identities, footprints, pin numbering, outline and mounting coordinates | List any lost fields, retain native source and qualify another exchange path before promising round-trip editing |
| Can the firmware run on the proposed virtual target? | Before M3, replay the encoder trace through compiled firmware with the required timer and I/O | Use software-in-the-loop for covered checks and evaluate another target. Keep emulation-dependent requirements open |
| Can we use and distribute the required assets? | Before adopting each adapter, review hosting and distribution terms for its tools, libraries, data and models | Replace the affected asset or integration before including it in a package |
| Does acceleration improve this workload? | Compare CPU and GPU results, latency and cost on representative jobs before enabling each GPU path | Retain the validated CPU path. GPU testing remains open because the original planning environment lacked a working driver |

---

**Needle's ultimate goal is to make building a physical product as iterative, collaborative and AI-assisted as building software.**

A user should be able to enter an idea, participate at their preferred level of technical detail, inspect the virtual product operating under realistic conditions, resolve engineering failures and leave with everything necessary to build and test the first physical prototype.
