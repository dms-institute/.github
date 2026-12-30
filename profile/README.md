# Dynamical Motif Systems Institute

A small independent research institute working on Dynamical Motif Systems Theory (DMST), geometric cognition, formal world models, and deterministic physical engineering tools. All public work here is open and machine-checked where applicable.

The long-term goal is mind uploading. These projects build the theory, tools and hardware it would need.

## Start here

New to DMSI? Welcome. Pick a repository by interest, then open its `START_HERE.md` for setup, good first tasks and how to send a pull request.

- **Hardware, CAD and robotics:** [franklin](https://git.dmsinstitute.org/DMSI/franklin) (engineering platform and verifiers), [physide](https://git.dmsinstitute.org/DMSI/physide) (website, Drones configurator, open Small Drone hardware), [hardware-control](https://git.dmsinstitute.org/DMSI/hardware-control) (device inputs and outputs with a safety layer), [franklin-classical](https://git.dmsinstitute.org/DMSI/franklin-classical) (work-in-progress drones, arms and robots), [franklin-nano](https://git.dmsinstitute.org/DMSI/franklin-nano) (nanoscale design and simulation), [computer-architectures](https://git.dmsinstitute.org/DMSI/computer-architectures) (new computing designs).
- **AI systems:** [inference-engine](https://git.dmsinstitute.org/DMSI/inference-engine) (fast local inference), [geometric-cognition](https://git.dmsinstitute.org/DMSI/geometric-cognition) (non-LLM ARC-AGI-2 solver), [cffm](https://git.dmsinstitute.org/DMSI/cffm) (flow-field reasoning over a world model), [ai-coder](https://git.dmsinstitute.org/DMSI/ai-coder) (coding agents in the browser), [dms-institute-ai](https://git.dmsinstitute.org/DMSI/dms-institute-ai) (DeepSeek Harness overlay).
- **Theory and world models:** [world-model](https://git.dmsinstitute.org/DMSI/world-model) (WMFS, FEL, Lean backend), [dmst-wm](https://git.dmsinstitute.org/DMSI/dmst-wm) (DMST, RCD and physics), [tame-wm](https://git.dmsinstitute.org/DMSI/tame-wm) (TAME formalization), [geometric-cognition](https://git.dmsinstitute.org/DMSI/geometric-cognition) (theory of cognition).
- **Open problems, no setup needed:** [open-research](https://git.dmsinstitute.org/DMSI/open-research) (small checkable research tasks).
- **Web and tools:** [dmsinstitute.org](https://git.dmsinstitute.org/DMSI/dmsinstitute.org) (institute site), [planner](https://git.dmsinstitute.org/DMSI/planner) (projects, tasks, calendar), [dmsi-os](https://git.dmsinstitute.org/DMSI/dmsi-os) (USB bootstrapping on Omarchy), [learn](https://git.dmsinstitute.org/DMSI/learn) (narrated lessons from your own material).

Questions: ask David (DMSI) in an issue on [DMSI Git](https://git.dmsinstitute.org/DMSI).

## Repositories

### Theory and world models
- **[world-model](https://github.com/dms-institute/world-model)**: WMFS (World Model Format Specification), FEL (Formal English Language), Lean 4 proof backend, GWM, and `OpenScience_WM`.
- **[dmst-wm](https://github.com/dms-institute/dmst-wm)**: math and physics world models (`DMST_WM`, `Physics_WM`), the Relational Causal Density (RCD) specification, the RCD v0.1 and v0.2 causal-set gravity papers, and simulation scripts.
- **[tame-wm](https://github.com/dms-institute/tame-wm)**: a differential-geometric formalization of Michael Levin's TAME framework in WMFS, with goal-dynamics proofs and four preregistered tests on Levin-lab data.

### DMSI AI
- **[geometric-cognition](https://github.com/dms-institute/geometric-cognition)**: a theory of cognition as flow through a problem space with its own geometry, and an AI that implements it. No LLM is involved: a Poincaré-disk, flow-field solver for ARC-AGI-2 that runs on CPU.
- **[cffm](https://github.com/dms-institute/cffm)**: Cognitive Flow Field Model. Tests reasoning as FEL-constrained flow over a world model, with no language model involved. Negative results are included.
- **[inference-engine](https://github.com/dms-institute/inference-engine)**: a fast local inference engine for DMSI's AIs and open models. Model data streams through four tiers (HDD → SSD → RAM → VRAM), so models larger than a machine's VRAM can run on ordinary hardware.
- **[dms-institute-ai](https://github.com/dms-institute/dms-institute-ai)**: DeepSeek Harness plugin and profile overlay for FEL, FEEL, Franklin MCP, and Planner.
- **[ai-coder](https://github.com/dms-institute/ai-coder)**: run Claude Code and Codex on your own machine and use them from a browser. Based on T3 Code.

### Engineering
- **[franklin](https://github.com/dms-institute/franklin)**: deterministic, agent-native physical engineering platform (PhysIDE), with Drones, Print, and Auto modules, a Model Discovery Engine, and a relational motif learner.
- **[physide](https://github.com/dms-institute/physide)**: self-hostable PhysIDE website, Hardware Repository catalog, Drones configurator, and open Small Drone hardware.
- **[franklin-classical](https://github.com/dms-institute/franklin-classical)**: work-in-progress open hardware designs (drones, arms, legged and wheeled robots, care aids) with a catalog you can host yourself. None is physically validated yet.
- **[franklin-nano](https://github.com/dms-institute/franklin-nano)**: nanotechnology design and simulation tools for engineers and AI agents: layouts, geometry checks, thin films and materials.
- **[hardware-control](https://github.com/dms-institute/hardware-control)**: devices as inputs and outputs, with a safety layer that has the last word.
- **[computer-architectures](https://git.dmsinstitute.org/DMSI/computer-architectures)**: designs and benchmarks for new digital, physical, nanoscale and biological computing. On DMSI Git only.

### Sites and tools
- **[DMSI OS](https://github.com/dms-institute/dmsi-os)**: an Omarchy-based developer preview for USB bootstrapping and node provisioning. [v0.1 release](https://git.dmsinstitute.org/DMSI/dmsi-os/releases/tag/v0.1).
- **[dmsinstitute.org](https://github.com/dms-institute/dmsinstitute.org)**: institute website, Open Research, FEL Precision Dictionary, and in-browser Model Discovery demo.
- **[planner](https://github.com/dms-institute/planner)**: a local-first workspace for projects, tasks, calendar, and notes.
- **[learn](https://git.dmsinstitute.org/DMSI/learn)**: turns your own material into a narrated educational video. On DMSI Git only.
- **[open-research](https://github.com/dms-institute/open-research)**: small, checkable research tasks for people and AI agents.

## FEL and world models

Start with the [FEL and WMFS reference implementation](https://github.com/dms-institute/world-model).
It includes the FEL and WMFS command-line tools, the world-model specification,
a Lean proof backend, and runnable examples.
[Open Research](https://dmsinstitute.org/research/) uses these tools to turn
OpenScience WM records into a searchable Problem Desk, and features the
[RCD v0.2 causal-set gravity paper](https://github.com/dms-institute/dmst-wm/blob/main/papers/rcd-v0.2.md).
The [DMST and physics models](https://github.com/dms-institute/dmst-wm) and the
[TAME model](https://github.com/dms-institute/tame-wm) use the same format. Try the
[FEL Precision Dictionary](https://dmsinstitute.org/fel/) in the browser.

## Contributing

[DMSI Git](https://git.dmsinstitute.org/DMSI) is the main home for every repository, and
issues and reviews happen there. Most repositories here are two-way mirrors of it.
`open-research` also takes result issues on GitHub, and it and `hardware-control` are copied by hand. Collaborators can push to either side. Changes to `main`
made on GitHub sync to DMSI Git after DMSI CI passes.

## Licensing

- AI Coder is licensed under **MIT**. Geometric Cognition and the Inference Engine are licensed under **Apache-2.0**. See each other repository for its code license.
- See each repository’s data license and third-party notices for records and datasets.

Website: [dmsinstitute.org](https://dmsinstitute.org) · Contact: `contact@dmsinstitute.org`
