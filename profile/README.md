# Dynamical Motif Systems Institute (DMSI)

DMSI is an independent, open-source research institute. Our long-term goals include curing aging and understanding what it would take to transfer a mind to another substrate. We study how physical systems store information, use it to reason and repair themselves, and preserve it through change.

## Research programs

<!-- programs:start -->
| Program | Research question or goal | Contribute |
| --- | --- | --- |
| [Aging and biological pattern decoding](https://dmsinstitute.org/research/aging/) | Can tissues retain information about a healthy shape but lose the ability to rebuild it? | [Tasks](https://github.com/dms-institute/open-research/tree/main/projects/aging/) · [Results](https://github.com/dms-institute/open-research/tree/main/results/aging/) |
| [Consciousness](https://dmsinstitute.org/research/consciousness/) | Compare theories against a common set of reported experiences. | [Explore](https://dmsinstitute.org/research/consciousness/) |
| [Neural correlates of consciousness](https://dmsinstitute.org/research/ncc/) | Test which changes in neural activity predict changes in experience. | [Tasks](https://github.com/dms-institute/open-research/tree/main/projects/ncc/) · [Results](https://github.com/dms-institute/open-research/tree/main/results/ncc/) |
| [Qualia](https://dmsinstitute.org/research/ncc/qualia/) | Study synesthesia, dreams and meditation. | [Tasks](https://github.com/dms-institute/open-research/tree/main/projects/ncc/qualia/) · [Results](https://github.com/dms-institute/open-research/tree/main/results/ncc/) |
| [Cognitive enhancement](https://github.com/dms-institute/open-research/tree/main/projects/cognitive-enhancement) | Can people get much smarter, and by what route? | [Tasks](https://github.com/dms-institute/open-research/tree/main/projects/cognitive-enhancement/) · [Results](https://github.com/dms-institute/open-research/tree/main/results/cognitive-enhancement/) |
| [Mind uploading](https://dmsinstitute.org/research/mind-uploading/) | What would a gradual change of substrate have to preserve? | [Explore](https://dmsinstitute.org/research/mind-uploading/) |
| [Mathematics](https://dmsinstitute.org/research/math/) | Study effective dynamics and tackle open proof goals. | [Explore](https://dmsinstitute.org/research/math/) |
| [Emergent spacetime and gravity](https://dmsinstitute.org/research/emergent-spacetime/) | Can a discrete causal structure recover gravitational physics? | [Tasks](https://github.com/dms-institute/open-research/tree/main/projects/emergent-spacetime/) · [Results](https://github.com/dms-institute/open-research/tree/main/results/emergent-spacetime/) |
| [Dynamical Motif Systems Theory](https://git.dmsinstitute.org/DMSI/dmst-wm) | Investigate stable patterns of relations through models and proofs. | [Explore](https://git.dmsinstitute.org/DMSI/dmst-wm) |
| [Artificial intelligence](https://github.com/dms-institute/geometric-cognition) | Test geometric approaches to reasoning on puzzles. | [Explore](https://github.com/dms-institute/geometric-cognition) |
| [AI safety](https://github.com/dms-institute/ai-safety) | What keeps an AI safe as it gets more capable? | [Tasks](https://github.com/dms-institute/open-research/tree/main/projects/ai-safety/) · [Results](https://github.com/dms-institute/open-research/tree/main/results/ai-safety/) |
| [Optical swarm](https://git.dmsinstitute.org/DMSI/open-research/src/branch/main/projects/optical-swarm) | Check the physical limits of networks of miniature optical sensors. | [Tasks](https://git.dmsinstitute.org/DMSI/open-research/src/branch/main/projects/optical-swarm/) · [Results](https://git.dmsinstitute.org/DMSI/open-research/src/branch/main/results/optical-swarm/) |
| [Self-assembling humanoid](https://git.dmsinstitute.org/DMSI/open-research/src/branch/main/projects/humanoid) | Test mechanical and cost assumptions for a robot under $1,000. | [Tasks](https://git.dmsinstitute.org/DMSI/open-research/src/branch/main/projects/humanoid/) · [Results](https://git.dmsinstitute.org/DMSI/open-research/src/branch/main/results/humanoid/) |
<!-- programs:end -->

<p>
  <img src="https://raw.githubusercontent.com/dms-institute/physide/main/public/static/designs/wren-4-studio-v01.webp" width="32%" alt="Render of the Wren 4 quadcopter design">
  <img src="https://raw.githubusercontent.com/dms-institute/physide/main/public/static/designs/humanoid-hardware-v01.webp" width="32%" alt="Render of a humanoid robot design">
  <img src="https://raw.githubusercontent.com/dms-institute/physide/main/public/static/designs/dog-with-arm-hardware-v01.webp" width="32%" alt="Render of a wheeled four-legged robot with an arm">
</p>

*Renders of three of the open robot designs. They are checked in software and haven't been physically tested yet.*

## If you only look at five things

- **[Franklin](https://github.com/dms-institute/franklin)**: engineering software where an AI proposes a machine and fixed checks decide whether it fits, moves and can be built. [Browse the designs](https://physide.org/designs).
- **[Inference Engine](https://github.com/dms-institute/inference-engine)**: runs AI models that don't fit in memory. In a laptop test with memory capped below the model's size, it ran 9–12× faster than llama.cpp with identical output.
- **[Geometric Cognition](https://github.com/dms-institute/geometric-cognition)**: an AI with no language model and no pretraining. It solves 87 of the 1,000 public training puzzles in ARC-AGI-2, a reasoning benchmark, on an ordinary CPU.
- **[FEL](https://dmsinstitute.org/fel/)**: English in which every word has one exact meaning, so a computer can check whether a conclusion follows from its assumptions.
- **[Mind uploading roadmap](https://dmsinstitute.org/research/mind-uploading/)**: a five-stage plan with dates, tests and sources.

## All projects

### Understanding minds and physics

The shared idea is Dynamical Motif Systems Theory (DMST): things and laws are stable patterns ("motifs") in relations. It's a proposal, and these projects test it.

| Project | What it is |
| --- | --- |
| [dmst-wm](https://github.com/dms-institute/dmst-wm) | The theory itself, with papers, simulations and computer-checked proofs. It covers how space and gravity could emerge from cause and effect, and 100 facts about consciousness that any theory of it has to explain. |
| [tame-wm](https://github.com/dms-institute/tame-wm) | A mathematical version of biologist Michael Levin's TAME framework, which asks how cells and tissues pursue goals. Includes four tests whose predictions were written down in advance. |
| [world-model](https://github.com/dms-institute/world-model) | The tools for writing knowledge so a machine can check it: FEL (Formal English Language), and a file format that links every claim to its evidence and assumptions. Uses the Lean 4 proof checker. |

### Building AI

| Project | What it is |
| --- | --- |
| [geometric-cognition](https://github.com/dms-institute/geometric-cognition) | A theory of thinking as movement through a space of problems, and the puzzle-solving AI built from it. |
| [cffm](https://github.com/dms-institute/cffm) | Experiments in reasoning with waves over a network of concepts, instead of predicting the next word. The latest version solved 52 of 80 test puzzles; standard shortest-path search solved 50. Earlier versions lost to simpler methods, and those results are published too. |
| [inference-engine](https://github.com/dms-institute/inference-engine) | Runs large AI models on ordinary computers by streaming them from disk as needed. When a model already fits in memory, llama.cpp is still faster. |
| [ai-safety](https://github.com/dms-institute/ai-safety) | What keeps an AI safe as it gets more capable, and what it should protect. Includes proofs, experiments, and a record of which of our own ideas failed. |
| [computer-architectures](https://git.dmsinstitute.org/DMSI/computer-architectures) | Early designs for new kinds of computers, including one that computes with water, and a plan for measuring the energy and time they need to solve problems. |

### Designing machines

| Project | What it is |
| --- | --- |
| [franklin](https://github.com/dms-institute/franklin) | The engineering platform: 3D design, parts lists, simulation and build checks, usable by people and AI agents. It can also discover equations from measured data. |
| [physide](https://github.com/dms-institute/physide) | The [PhysIDE website](https://physide.org), where you can customize a drone in the browser, export parts for 3D printing, and download open hardware designs. |
| [franklin-classical](https://github.com/dms-institute/franklin-classical) | Open design files for drones, robot arms, walking and wheeled robots, humanoids and care aids. |
| [franklin-nano](https://github.com/dms-institute/franklin-nano) | Design and simulation tools for structures measured in billionths of a metre. |
| [hardware-control](https://github.com/dms-institute/hardware-control) | One way for people or AI to control any device, with a safety layer that has the final say. Includes a simulated drone. |

### Everyday tools

| Project | What it is |
| --- | --- |
| [ai-coder](https://github.com/dms-institute/ai-coder) | Run coding agents such as Claude Code and Codex on your own machine and use them from a browser. A fork of T3 Code. |
| [planner](https://github.com/dms-institute/planner) | Projects, tasks, calendar and notes in one app that AI agents can also use. |
| [learn](https://git.dmsinstitute.org/DMSI/learn) | Turns your documents or slides into a narrated video lesson with captions and a quiz. |
| [dms-institute-ai](https://github.com/dms-institute/dms-institute-ai) | An add-on that connects the DeepSeek Harness agent to FEL, Franklin and Planner. |
| [dmsi-os](https://github.com/dms-institute/dmsi-os) | Scripts for a USB drive that sets up a Linux workstation with networking, backups and local AI. Developer preview. |
| [dmsinstitute.org](https://github.com/dms-institute/dmsinstitute.org) | The institute's website. |

## Help out

**[open-research](https://github.com/dms-institute/open-research)** is the one place for ideas, tasks and results, so there are no issues to file. It splits DMSI's open problems into small tasks with a clear check for each, including aging, AI safety, gravity, consciousness, cognitive enhancement, a robot under $1,000 that can build a better version of itself, and more. If you use an AI coding agent, paste this into it:

```
Read https://raw.githubusercontent.com/dms-institute/open-research/main/agent.txt and follow it.
```

It suggests tasks, works on the one you pick, and asks you before anything becomes public. To suggest something new, [propose an idea or task](https://github.com/dms-institute/open-research/blob/main/CONTRIBUTING.md#proposing-an-idea-or-task).

To work on a project's code, start with the `START_HERE.md` file in its repository. Code for most projects lives on [DMSI Git](https://git.dmsinstitute.org/DMSI), and most repositories here are synced copies. Each repository lists its own license.

[Website](https://dmsinstitute.org) · [How the projects connect](https://dmsinstitute.org/program/) · contact@dmsinstitute.org
