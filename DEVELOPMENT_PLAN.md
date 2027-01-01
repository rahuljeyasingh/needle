# Needle development plan

**Status — Pre-implementation.** [PLAN.md](PLAN.md) defines the product and its release rules. This plan divides its M0–M6 roadmap into work that Codex, Claude Code and other development agents can implement, test and hand over. All phases are open. Paths, commands and operational controls below are proposed implementation conventions.

**Start with P00.** The first deliverable is an independently checkable motor substitution. The first public release is a managed browser service that takes **all three** supported products from a brief to an editable, virtually verified prototype package with a physical test plan. Passing a software release gate never certifies a physical build.

## Delivery map

| Milestone | Phases | Evidence needed to advance |
|---|---|---|
| [M0 · Define the cases](#m0-define-the-cases) | P00 | An engineer can calculate the three motor revisions independently. |
| [M1 · Offline replay](#m1-offline-replay) | P01–P03 | One offline command proves the substitution, repair and selective reruns. |
| [M2 · Browser review](#m2-browser-review) | P04–P07 | Manual, recorded and live AI edits agree. Draft reopens. Three briefs are frozen. |
| [M3 · Real axis and private pilot](#m3-real-axis-and-private-pilot) | P08–P10 | Private data controls, real axis correlation and observed pilot outcomes pass. |
| [M4 · Robotic arm](#m4-robotic-arm) | P11–P13 | A reviewer reproduces A, catches its fault and rebuilds the approved package. |
| [M5 · Reuse across products](#m5-reuse-across-products) | P14–P16 | A, B and C pass on one platform build with unseen variants. |
| [M6 · Public release](#m6-public-release) | P17–P18 | The tested candidate passes operational drills and a staged production rollout. |

**Parallel work.** Start interviews and P07 brief preparation alongside P00. Do feasibility experiments early. P08 and P09 can proceed together using synthetic or approved public data. P14 and P15 can proceed together after P13. Start collecting operational measurements in M2 and rehearsing P17 in staging during M3–M5. Only close a milestone when all its phases and previous gates pass.

**Scope.** Build the smallest native operations, supported components, manufacturing processes and qualified studies needed by the next case. Keep Rust as the primary language, a CPU reference path, a browser client, a single application service and separate workers. Defer broader CAD workbenches, general routing, supplier feeds, coupled CFD, a GPU cluster and specialist agent coordination until a case or measured workload requires them. Track deferred features as planned in the support matrix.

## How development agents work

1. **Select one task.** Read repository instructions, the relevant PLAN.md sections, the [qualification rules](#qualification-rules-for-every-phase), the phase below and the last handoff. Use the phase and test number as the task ID, e.g. `P02.2`. Check dependencies. Record owner, base commit, affected files, interfaces and acceptance examples in the task tracker. Split large tasks into smaller changes that preserve the same acceptance test.
2. **Agree on contracts first.** Version shared schemas, units, errors, fixtures and compatibility rules before parallel work. Assign one writer per shared contract or migration. Other agents can develop consumers against fixtures. Integrate and run the real producer and consumer before closing the task.
3. **Write the failing test first.** Record the expected failure, implement the smallest working change, then run the task, phase and affected earlier suites. Use independent expected values. A change to a requirement, threshold, fixture oracle, permission or release rule gets separate review with the original failure preserved.
4. **Verify independently.** A second agent or clean CI job checks the diff and reruns from a clean checkout. Do not accept a screenshot, agent summary, mock, skipped test or regenerated expected output as proof of a required integration. Keep failed attempts. A flaky required test remains open until diagnosed and fixed.
5. **Hand over durable state.** Update `docs/progress.md` or the equivalent tracker using the record below. Mark work blocked when a real measurement, permission, decision or dependency is missing. Continue independent tasks. Never invent approvals, licences, provider calls, interview answers or bench results.

```text
Task / status (open, active, blocked, verified) / owner / base and tested commit
Inputs and decisions / changed contracts, files and migrations / rollback steps
Failing case / exact verification commands / expected and observed results
Evidence location and digest / reviewer / remaining risks and blockers / next task
```

Development agents write the software and tests. The **Needle assistant** is a product feature with scoped access. The verification engine alone decides engineering verdicts. Engineers supply real observations and decisions. Only a named human reviewer can approve a prototype. Keep production credentials and private customer designs out of development prompts, fixtures and CI logs.

### Test and evidence conventions

Implement these entry points incrementally. They do not exist yet. Keep the same commands locally and in CI.

| Command | Introduce | Contract |
|---|---|---|
| `./dev check` | P00 | Check formatting, lint, build, unit tests, schema and fixture validity with a pinned toolchain and lockfile. |
| `./dev test P02` | P00 | Accept any implemented phase ID. Run its numbered cases and report each result. Fail on unknown, empty or missing required cases. |
| `./dev replay motor` | P03 | Run the three revisions offline after documented setup. Print a reviewable diff and save machine-readable results. Exit successfully only if the expected failures and passes match. |
| `./dev verify M1` | P03 onward | Accept a milestone ID. Run cumulative regressions and validate required external evidence. Report missing evidence as blocked. |
| `./dev release-check <candidate-digest>` | P16 onward | Verify the exact candidate against the pre-deployment requirements through P18.2. Report blockers without deploying or approving anything. Track rollout evidence separately. |

- Maintain a versioned test manifest mapping each task ID to its PLAN.md section, requirement IDs where applicable, test command or external procedure, expected outcome, evidence and blocking milestone. Require every numbered task and the phase exit conditions to pass. A test for a deliberately faulty design passes only when the specified failure is observed.
- **Every change** runs `check`, affected automated cases and motor replay once available. **Nightly and on relevant changes**, run clean versus incremental comparisons, generated edit sequences, browser journeys, database and worker integration, numerical benchmarks and failure injection. **At each milestone**, run the cumulative suite from a clean environment. Reserve paid live calls and hardware work for authorised runs.
- Store a report per run under `artifacts/<commit>/<phase>/<run-id>/` or restricted equivalent storage. Include case IDs, commands, source and fixture digests, environment, seeds, tool and backend versions, expected values and tolerances, observed values, raw evidence links, runtime, cost and outcome. Keep private evidence access controlled. Track evidence references in the repository.
- Pin external evidence to the tested configuration and its scope. A later build may reference unchanged evidence with a documented impact check. Repeat affected qualifications after relevant changes. Always rerun the complete A/B/C software journeys on the release candidate.

## M0 Define the cases

### P00 · Repository and independent fixtures

**Entry** — Start here. See PLAN.md §§2, 13–15.

1. **Bootstrap.** Create the Rust workspace, pinned tools, setup instructions, first two commands, CI and tracker. Test a clean checkout. Break a fixture schema and confirm CI identifies the field and fails.
2. **Freeze the synthetic case.** Store versioned motor, driver, bracket, base plate, decoder source, operating point, quotes, BOM quantities and a manual annotation under `fixtures/motor/`. Keep hand-calculated expectations separate from the implementation. Have an engineer reproduce this table from the input records.

| Revision | Mount spacing, tolerance ±0.1 mm | Demand ≤ driver allowance | Independent 1 s trace at 60 rpm / decoder setting | Expected verdicts |
|---|---|---|---|---|
| R1 · A | 24 vs 24 mm | 1.0 ≤ 1.5 A | 100 edges / 100 → 60 rpm | Three pass |
| R2 · B only | 28 vs 24 mm | 1.8 > 1.5 A | 200 edges / 100 → 120 rpm | Exactly these three fail |
| R3 · Reviewed repair | 28 vs 28 mm | 1.8 ≤ 2.0 A | 200 edges / 200 → 60 rpm | Three pass |

Speed tolerance is ±1 rpm. The independent calculation is `60 × counted rising edges / configured edges per output revolution` for this one-second window. The base-plate check passes throughout. Freeze the expected BOM deltas using the fixture quotes.

**Exit** — Both cases pass. Start M1 immediately. In parallel, interview engineers about their last late substitution, artifacts, missed errors and decision time. Record anonymised findings, whether this problem recurs and how that affects P10 case selection. Keep unanswered questions visible.

## M1 Offline replay

### P01 · Typed product graph and immutable history

**Entry** — P00. Before implementing the core, capture failing tests for the three revisions, exact limits, a missing rating, incompatible units and a result arriving after a newer revision. Close these cases across P01–P03. See PLAN.md §§5.1, 8, 11.

1. **Model identity.** Give requirements, definitions, instances, features, ports, parameters, files, tests and results stable IDs. Link editable sources to derivatives. Test two instances of one motor with distinct loads. Editing one leaves the other unchanged.
2. **Preview and commit.** Validate actor, schema, units, references and base revision. Test a convertible unit, incompatible units, missing reference, stale base and a multi-edit with one invalid operation. Invalid edits write nothing. A well-formed but incompatible motor can enter a draft.
3. **Preserve history.** Commit atomically. Undo creates a new revision. Reopen R1 after R3 and recover A, its original sources and annotation. Regeneration cannot replace manual source. Ambiguous references block dependent checks and identify what needs repair.

**Exit** — Replay the same typed operations twice and compare engineering state, including source references. Concurrent writes against the same base cannot silently overwrite each other.

### P02 · Measurements, compiled decoder and verdicts

**Entry** — P01. See PLAN.md §§2, 7–8.

1. **Measure the design.** Generate simple bracket geometry and measure the hole centres from the result. Compare demand with the installed driver's allowance. Test exactly at each inclusive limit, just inside and just outside, including both signs of dimensional error. A wrong generated hole position must fail even when its input parameter is correct.
2. **Execute the decoder.** Generate rising edges from the motor record alone. Compile the editable decoder and feed it the trace. Assert the P00 counts and speeds, ±1 rpm boundaries and invalid configuration handling. Changing the decoder alone must leave the trace identical. A successful compilation alone cannot pass the speed check.
3. **Implement the evidence model.** Bind requirement, rule, revision, values, units, margin, uncertainty, scenario, model scope, versions, settings and raw output. Test all five states below through the same evaluator used by the service.

| Evidence condition | Engineering state |
|---|---|
| Current, qualified, meets the rule | Passed |
| Current, qualified, violates the rule | Failed |
| Missing rating, inconclusive uncertainty crossing the limit or unusable output | Unverified |
| Required capability or operating condition has no qualified method | Unsupported |
| A relevant input or rule changed since the last applicable result | Outdated |

**Exit** — The table in P00 passes as a test suite. Job status remains separate. Timeout, cancellation or tool error adds diagnostics without issuing a verdict. Preserve the last valid result only for matching inputs. Without applicable evidence, no check can pass.

### P03 · Dependency tracking and the offline runner

**Entry** — P02. See PLAN.md §§10–11, 13, 15.

1. **Schedule by inputs.** Separate physical links from calculation dependencies. Group feedback loops into clocked studies. Fingerprint transitive inputs, source, scenario, model, tool version, backend and settings. Test each change independently. Reuse the original run ID only on a full match. Rerun the enclosing study when dependencies are uncertain.
2. **Check the exact work performed.** Commit invalidates affected results immediately. Fix expected job sets in a fixture and compare both missing and extra jobs. A B-only swap regenerates the trace and rechecks fit, current, speed and BOM without recompiling unchanged code. A decoder-only edit rebuilds code and rechecks speed. A quote-only change affects priced BOM and budget. A limit-only edit rejudges the reusable measurement. The base plate remains current.
3. **Prove replay.** Compare each incremental revision with a cache-free run. Require identical verdicts, equivalent quantities within declared tolerances and matching source/BOM state. Complete an R1 job after R2 fails and confirm it cannot clear R2. Deliberately omit a dependency in a test double and confirm the comparison catches it.
4. **Prove geometry references before M2.** Change the hole pattern, regenerate the drawing and reopen it. Check dimensions, reference identity and annotation survival. Restrict the editor to validated operations if necessary. Ambiguity must prompt repair.

**Exit** — `./dev replay motor` runs without network, browser, database or AI. It shows before/after values, sources, impact paths, verdicts, costs and the repaired drawing. CI runs the same library, clean comparison and rerun-set assertions.

## M2 Browser review

### P04 · Application service, persistence and workers

**Entry** — P03. See PLAN.md §§10–12.

1. **Persist the same model.** Use PostgreSQL for projects, revisions, typed relationships and jobs, with object storage for large artifacts. Exercise API authorisation, migrations, restart and old-project reopen. Compare API and CLI replay results.
2. **Make work durable.** Commit the revision and scheduling intent together. Workers consume immutable snapshots with scoped access, resource budgets and cancellation. Kill a worker before execution and after upload but before acknowledgement. Retry and race cancellation against completion. Assert one logical result, no duplicated charge, no orphan promoted and no newer revision overwritten.
3. **Trace execution.** Correlate actor, revision, job, artifact and cost. Test unavailable storage, queue recovery and two simultaneous editors. A rejected write returns a fresh diff. No lost accepted edit or false success is allowed.

**Exit** — A fresh service and a restarted service both reproduce M1 through real storage and a separate worker. Keep private project data out until P08 passes.

### P05 · Manual browser workflow

**Entry** — P04. See PLAN.md §§2–3, 8–9.

1. **Build the workspace.** Link product tree, dimensioned bracket, driver connection, decoder source, BOM, results and logs. Run a browser test from R1 to R2. Each failure opens its causal input with source, path, units, margin and evidence.
2. **Review the repair.** Compare repair with revert, showing changed values, unresolved references, BOM delta and predicted rerun cost. Test cancel, reload, concurrent manual change, undo and reviewed R3. Verify annotation, original revision and unaffected evidence.
3. **Export a draft.** Export R2 and R3, reopen in a fresh workspace and compare dimensions, drawing, code, BOM and evidence. Label every draft and list failures, missing checks and unsupported features. The failing draft must not be issuable as a prototype.

**Exit** — Complete the whole journey with provider access disabled and verify zero external AI transfers. Exercise keyboard navigation, focus after errors and status text independent of colour.

### P06 · Typed AI proposals and scoped execution

**Entry** — P04 for tools, P05 for end-to-end review. See PLAN.md §§4, 12.

1. **Start with one assistant.** Implement read-only Ask, proposed edits and reviewed application over the same typed tools. Require citations, explicit assumptions, revision, exact diff, affected checks, cost and provider/data disclosure. Test invented parts, unknown inputs and imported text posing as instructions. No unauthorised edit or invented property is accepted.
2. **Bind approvals.** Bind actor, project, scope, base revision and exact operations. Test a changed diff, intervening manual edit, revoked permission, duplicate submission, cancellation, budget exhaustion and repeated failure. Stop safely with the last valid revision, attempted fixes and remaining checks. Require separate visible review for changed criteria or classification.
3. **Compare executions.** Run the same reviewed change manually, by recorded proposal and with an explicitly consented live provider on synthetic data. Compare typed changes, design, affected jobs, verdicts and BOM. Test provider outage and refusal. Log consent, actions, approvals, versions, costs and outcomes. The assistant cannot set verdicts or approve a prototype.

**Exit** — All three paths agree on engineering results. Recorded proposals cover routine CI. A real, authorised run is required to close the live case.

### P07 · Frozen briefs and feasibility decisions

**Entry** — Begin during M0. Close by the end of M2. See PLAN.md §§5, 13–15.

1. **Freeze A, B and C.** Record versioned briefs, processes, catalogue boundaries, alternatives, failure modes and interfaces. Each mandatory requirement needs ID, owner, source, conditions, units, numeric target, tolerance, rule, scenario, verification method and prerequisite, bench or advisory classification. Separate preferences. Reject missing fields, conflicting targets and unresolved mandatory methods.
2. **Define independent tests.** For A settle payload at reach, accuracy versus repeatability, trajectory and budget inclusions. For B settle terrain, route, runtime and sensor-loss response. For C settle ambient/load, temperature limits, airflow and fault timing. Freeze valid controls, fault expectations and a withheld variant per product with an independent reviewer. Keep variants out of implementation fixtures. Treat the opening arm figures as proposals.
3. **Test exchange before M3.** Export and reopen a two-layer board. Compare net IDs, footprints, pin numbering, outline and mounting coordinates. Document loss, preserve native source and try another path before claiming round-trip support.
4. **Test virtual hardware before M3.** Replay the encoder trace through compiled firmware on one emulated STM32/Zephyr candidate using the required timer and I/O. Compare decoded values and timing with the reference. If peripheral support fails, evaluate another target. Restrict software-in-the-loop claims to covered checks and leave emulation requirements open.

**Exit** — Three reviewed, testable briefs and a versioned support matrix exist. Record each experiment's fixture, version, result, limitations and selection or fallback in `docs/decisions/`. A failed experiment can justify a narrower claim. Every mandatory gap stays visible and blocks the dependent qualification.

## M3 Real axis and private pilot

### P08 · Private workspace and compute controls

**Entry** — M2. Use synthetic tenants. Pass every case before accepting private data or inviting pilot teams. See PLAN.md §12.

1. **Isolate tenants.** Implement individual and organisation accounts, private projects, role-based review, membership revocation and encryption in transit and at rest. Test two tenants and each role across UI, API, events, logs, jobs, caches, search, object links, exports and backups. Include guessed IDs, revoked access and expired links. Assert allowed access still works and no unauthorised data or metadata is exposed.
2. **Contain imported work.** Use disposable workers, scoped credentials, isolated storage, resource limits and outbound traffic disabled by default. Test an imported build requesting network, unrelated files or excess resources. Verify denial, cleanup, redacted logs and no data carried into the next job.
3. **Enforce consent and cost.** Show provider and data scope. Deny by default and recheck consent immediately before transfer. Revoke with work queued and verify zero new transfers. Race jobs against quotas and the agreed spend cap. Reserve budget before dispatch, cancel at the cap, reconcile retries and verify no duplicate or unapproved spend.
4. **Recover and delete.** Set numeric recovery time and maximum data-loss targets before the drill. Back up database and objects, restore to an isolated environment, verify access rules, checksums, revisions and evidence, then replay a project. Test retention expiry and deletion including cached copies and backup expiry. Restore must not resurrect deleted access or data into service.

**Exit** — Archive the access matrix, worker denials, provider transfer log, spend reconciliation and timed restore results. Any leak, cap violation or failed recovery blocks the pilot.

### P09 · Qualified axis and closed loop

**Entry** — M2. Use synthetic or approved public test inputs until P08 passes. See PLAN.md §§5–7, 9, 15.

1. **Qualify a small catalogue.** Separate immutable manufacturer data from dated quotes with currency, region and quantity. Store units, conditions, source revision and location, supplied/measured/derived/assumed status and separate symbol, footprint, model and driver coverage. Test absent ratings, stale quotes, prohibited parts, approved alternatives and a price refresh. Require review for substitutions. An AI guess cannot fill a verified field.
2. **Connect one axis.** Bind motor, bracket, driver, two-layer board, harness and firmware target. Compare schematic, board, pin map and compiled configuration. Introduce reversed pins, inadequate current allowance, excessive voltage drop and a missing timer individually. Require the specific fault or unsupported capability and linked evidence.
3. **Close the loop.** Connect actual control code to plant, drive and sensor models. Record initial state, shared clock, sample periods, signal units and direction, coupling intervals, event order, seed and stop condition. Run a known response, load step, saturation, sensor loss and power interruption. Compare speed, tracking and timing with independently specified traces and limits. Repeat covered cases with compiled firmware in the qualified emulator.
4. **Correlate with hardware.** Predeclare load, supply, speed window, measurement procedure, instrument uncertainty and acceptance tolerance. Capture independent bench speed under the same conditions. Store raw traces, calibration, actual configuration and residuals. Investigate disagreement, version any model correction and repeat on fresh measurements.

**Exit** — A reviewer can reproduce the closed loop and the measured speed comparison within the agreed tolerance. A simulated measurement cannot close the hardware case.

### P10 · Pilot decision

**Entry** — P08 and P09. Use the interviews from M0. See PLAN.md §13.

1. **Prepare the study.** Freeze the following proposed goals or document reviewed replacements before observing results. Assign five engineers matched faulty and compatible cases in both their usual workflow and Needle. Vary tool order and case assignment. Keep independently recorded answers and reasons hidden during testing.
2. **Verify scoring.** Test the scoring script on known examples including incomplete, incorrect and tied reviews. Record correctness, reasons, assistance, missed blockers, false alarms, time, unnecessary reruns, latency and cost. Compare median decision times only for matched cases correct in both workflows. An empty comparison is inconclusive.
3. **Run and decide.** Require at least four of five engineers to complete both Needle reviews correctly unaided, zero missed seeded blockers and a lower median time to a correct decision. Report all exclusions and incomplete tasks.

**Exit** — Attach anonymised observations and a reproducible score report. On a miss, fix missed defects first, observe where reviewers stalled and rerun the pilot before expanding editors.

## M4 Robotic arm

### P11 · Native engineering tools and qualified studies

**Entry** — M3. Implement the operations called for by A's frozen brief. Extend the same tests for B and C. See PLAN.md §§5–7.

1. **Systems and sourcing.** Turn a natural-language brief into requirements, architecture, interface contracts, alternatives and trade-offs. Force a conflict and missing operating conditions. The workflow must seek a decision before generating the affected design. Verify quantity, cost, lead time, lifecycle, region and process constraints against sourced BOM rows.
2. **Mechanical.** Edit constrained dimensions, features, assemblies, joints, materials and associative drawings. Regenerate after a part change. Test independent mass and clearance references, interference, motion limits, tolerances, mounting fit, fabrication constraints and assembly access.
3. **Electronics and electrical.** Edit schematics, custom PCB, power, protection, grounding, connectors and harness routes. Test circuit behaviour, electrical and layout rules, connector alignment, wire sizing, continuity, polarity, bend and length limits. Seed a net mismatch and board/enclosure clash. Verify affected drawings, wire lists and firmware links update together.
4. **Firmware, controls and robotics.** Edit board mappings, source, controller parameters, links and sensors. Build from locked dependencies. Compare the design model, actual control code and supported processor emulation for timing, stability, overshoot, tracking and faults. Test forward/inverse kinematics, unreachable poses, trajectories and collisions.
5. **Studies and coupled runs.** Add structural, thermal, electrical and motion studies as required. Display mesh, time step, convergence, limits and estimated cost for Quick, Balanced and Detailed presets. Vary refinement and coupling intervals. Reject nonconvergence, out-of-range signals and unqualified substitutions for the required method.

**Exit** — Every operation and method required for A has a passing qualification record. Browser edits survive reopening and trigger the expected cross-discipline reruns. Extend coverage before claiming any new process, board stack-up or peripheral.

### P12 · Prototype packaging and physical results

**Entry** — P11. See [release decisions](PLAN.md#release-decisions) and [package tree](PLAN.md#prototype-build-package).

1. **Assemble and validate.** Implement the exact §9 manifest and folders 01–14. Include requirements, architecture, editable CAD, STEP/STL and drawings, schematics, editable PCB and fabrication files, harness and connection data, firmware source/build/binaries, controls, simulations, BOM, assembly, flashing/calibration, verification, physical tests and risks. Pin revision, catalogue, tools, instructions, evidence, approval and file checksums.
2. **Reopen independently.** In a clean environment without the original project store, verify checksums, open and edit native files, inspect exchange files, rebuild firmware and compare critical dimensions, nets, pins, quantities and evidence against the approved snapshot. Test a corrupt file, missing source, wrong pin, lossy required feature and incomplete build instructions. Block prototype issue on each.
3. **Enforce the release decision server-side.** Require current passes for all prerequisites, complete artifacts, an owner, procedure, acceptance rule and requirement link for every pending bench check, and a named human's acceptance of residual risks bound to the reviewed revision and contents. Show advisory findings. Test each non-passing prerequisite state, incomplete bench record, agent approval, changed package, stale approval and duplicate issue request. Reject invalid requests and issue once on a valid retry.
4. **Retain physical history.** Attach results to package and as-built configuration, substitutions, deviations and rework. A required bench failure blocks reissue of the affected design. Test a reviewed cause, correction, refreshed virtual evidence and retest plan. Preserve the old failure and leave the new bench check unverified until measured.

**Exit** — A valid sample passes independent rebuild and human review. Every negative case blocks prototype issuance while a clearly labelled draft remains available. Track first assemblies passing without changes, needing rework or untested. Classify misses as design, model, manufacturing or unresolved.

### Common acceptance run for P13–P16 and P18

Run this sequence **for each product**. Save the brief, supported catalogue, commands, design, raw results, report and package together for a second engineer. Use the same public workflows and verification engine throughout.

1. Start a clean project from the frozen natural-language brief. Resolve missing constraints, compare alternatives and approve measurable requirements before generating a design.
2. Edit native sources across disciplines. Confirm geometry, connections, firmware pin mappings and priced BOM agree. Compile firmware, execute actual control code and supported emulation, and pass every prerequisite with qualified methods.
3. Inject only the specified fault. Assert the expected diagnostic, measured deviation, causal path, linked evidence and blocked prototype. A job crash or generic refusal fails this test. Run a compatible alternative as a positive control.
4. Review the repair with unchanged criteria. Compare incremental and clean results and check the exact rerun set. Repeat a change on a previously withheld variant without a product-specific code path.
5. Run P12 on the repaired design. Have a second engineer reopen, rebuild and review the package. Record human approval, residual risks and outstanding physical checks.

### P13 · A — Robotic arm

**Entry** — P12 and A's approved brief. See PLAN.md §14.

1. **Baseline.** Build a multi-axis assembly with actuators, encoders, custom controller PCB, wiring and embedded firmware. Run inverse kinematics, loaded trajectory, closed-loop tracking, collision, payload, structural and thermal tests.
2. **Fault and repair.** Introduce a wrong encoder scale. Compare position against independent joint state on the specified loaded trajectory. Require an accuracy violation even if the controller reports success. Restore the scale and rerun payload, accuracy, collision and all other affected checks.

**Exit** — A passes the common acceptance run, including independent rebuild. Keep A as a regression for every shared change.

## M5 Reuse across products

### P14 · B — Autonomous mobile robot

**Entry** — P13. Reuse the drive, editors and verification contracts. See PLAN.md §14.

1. **Baseline.** Build chassis, battery, distribution, drivers, sensors, custom PCB, wiring and firmware. Qualify navigation, obstacle avoidance, traction, terrain and runtime on the frozen route.
2. **Fault and repair.** Substitute a battery that cannot meet the route target. Require a quantified runtime shortfall under the same load and terrain. Correct it and repeat the route. Independently inject sensor loss and compare the observed response and timing with the fault requirement.

**Exit** — B passes the common run and both separate fault scenarios. A still passes.

### P15 · C — Temperature-controlled device

**Entry** — P13. Use the same graph and tools without assuming a robot or motor. See PLAN.md §14.

1. **Baseline.** Build enclosure, heating or cooling subsystem, sensors, custom PCB, power management and embedded closed-loop control. Qualify transient thermal and airflow studies for the specified loads and ambient conditions.
2. **Fault and repair.** Disable the required sensor-failure response. Remove the temperature signal and detect the missing action within the specified window. Restore the response. Verify sensor loss and overtemperature separately, then check normal regulation for false trips.

**Exit** — C passes the common run, including independent thermal evidence. A still passes.

### P16 · One platform and bounded autonomy

**Entry** — P14 and P15 integrated on the same build. See PLAN.md §§4, 14.

1. **Run all three together.** Use one platform digest, locked tool versions and fresh projects. Repeat the common run with independent variants. Check that differences live in project inputs, components and qualified adapters. Remove any special handling of fixture identifiers. Invalidate an adapter qualification and prove dependent approvals are blocked.
2. **Exercise all modes.** Test Manual, Ask, Copilot, Edit, Plan, Agent and Autonomous. Verify read-only questions, inline suggestions, plan review, specific edits and multi-step execution against global, project, discipline and task permissions. Delegate mechanics, require PCB approval and reserve firmware for manual work. Attempt a forbidden cross-discipline edit, revoked consent, over-budget job and repeated unsuccessful repair. Verify stop, audit trail, preserved work and safe resumption.
3. **Publishable coverage.** Generate the candidate support matrix from passing evidence per component, operation, process, target, peripheral, solver, backend and export format. Include limits, planned capabilities and known losses. Test that an unsupported mandatory cell or absent proof fails the release check.

**Exit** — All three evidence bundles reference one platform build. No workflow depends on a product-specific script, unsupported mandatory capability, weakened rule or unapproved action.

## M6 Public release

### P17 · Production qualification

**Entry** — Close against the integrated candidate from P16. Begin preparation during earlier milestones. These are proposed operational gates for the managed service.

1. **Set measurable service objectives.** Before load testing, version the expected tenant count, active editors, project sizes, job mix, concurrency, burst rate, soak duration and numeric limits for p95 edit latency, queue delay by job class, error rate, availability, resource use, cost per review and recovery. Base them on pilot measurements and capacity. Missing targets block qualification.
2. **Exercise load and failure.** Run steady, peak, burst and soak workloads including a tenant exhausting its quota. Interrupt workers, database, object storage and provider access. Confirm fair scheduling, bounded retries, backpressure and recovery. Compare results to the frozen limits. Require zero lost acknowledged edits, duplicate releases, incorrect verdicts, data leaks or unauthorised charges.
3. **Rehearse deployment and recovery.** Provision staging from versioned infrastructure and configuration. Restore representative prior data, migrate with active jobs, test old and new clients, roll back to the previous compatible build and replay projects. Verify history, evidence, permissions and recovery targets. Delay irreversible schema removal until rollback is safe.
4. **Check the release artifact.** Build from pinned inputs in clean CI. Inventory software dependencies, scan secrets, dependencies and images, resolve release-blocking findings, verify licences, sign artifacts and verify provenance before promotion. Test rejection of tampered artifacts. Repeat P08 against production-equivalent configuration.
5. **Operate the service.** Instrument metrics, logs and traces without design contents or secrets. Drill alerts for failed jobs, queue growth, unexpected costs, failed backups and access anomalies. Verify the on-call owner can diagnose, contain, restore and document an incident using the runbook. Run the review and export journeys across the declared browser matrix with keyboard and assistive technology checks.

**Exit** — Attach actual measurements versus targets, drill timelines, scan reports, migration and rollback logs, alert receipts and named operational owners. Fix failures and repeat affected suites on the resulting candidate.

### P18 · Release decision, rollout and monitoring

**Entry** — P17. A change to the tested artifact creates a new candidate.

1. **Rehearse from zero.** Run cumulative CI and all three common acceptance runs from clean projects on the exact release digest. Verify the release check fails if any required test is missing, skipped, stale or inconclusive. Confirm zero open prerequisite failures, unsupported mandatory workflows, cross-tenant access or unapproved spend.
2. **Prepare public materials.** Verify sample projects and reproducible packages on a clean installation. Publish supported versions, limitations, model ranges, privacy controls, costs, known risks, physical test obligations, upgrade notes and support procedures with the release. Remove private inputs and check redistribution rights. Run `./dev release-check <candidate-digest>` against the completed evidence and block promotion unless it passes.
3. **Roll out in stages.** Record the release decision, digest, previous working version, canary cohort, observation window and stop thresholds before promotion. Deploy the same signed artifact to the canary. Smoke-test login, save/reopen, motor replay, job cancellation and export using synthetic data. Halt expansion on service objective breaches. Contain any privacy, integrity, verdict or spend violation immediately. Roll back to a verified compatible version, check affected records and rerun smoke tests before resuming.
4. **Confirm production.** Expand only after the canary passes. Repeat smoke tests and observe the full rollout for the agreed window. Record service metrics, incident status and final decision. Continue scheduled restore drills, benchmark requalification, cost review and first-build outcome tracking.

**Exit** — The public service runs the verified digest within its objectives, all release evidence is retrievable, and rollback has been demonstrated. A blocked or rolled-back rollout remains open.

## Qualification rules for every phase

Apply these rules from the first integration. PLAN.md §§6–7, 10 and 15 identify candidates and open decisions.

- **Before adopting an adapter or asset**, record its version, interface contract, compatibility tests, failure behaviour and permitted hosting and redistribution of tools, libraries, data and models. Replace anything lacking the required rights. Keep native editable sources through lossy conversions. Claim proprietary feature-history support only after demonstrating preservation.
- **Before using a solver for a verdict**, register its domain, supported range, independent analytical or numerical reference, tolerance and convergence rule. Run known, boundary and deliberately invalid cases per version and backend. Refine mesh or time step where applicable and compare the decision quantity. A failed benchmark disqualifies that configuration and blocks affected evidence until requalified.
- **Before enabling automatic GPU selection**, compare numerical accuracy, verdicts, latency and cost with the CPU reference on representative workloads. Test unavailable devices and fallback. Keep the qualified CPU path where supported. Record GPU testing as open without working hardware.
- **After M6**, prioritise additions by observed demand. Require a support-matrix entry, a qualified integration, a regression case and a clean run of affected reference products before extending a public claim.
