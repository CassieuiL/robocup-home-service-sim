# RoboCup Home Service Robot Simulation Planner

A task planning and reasoning system for the **Home Service Robot Simulation** project in the **China Robot Competition & RoboCup Robot World Cup China Championship**.The main contributors to this project in 2025 throughout this year were @Cassieuil and @MengZhouAXR.

## Overview

This repository contains our planner for indoor service-robot tasks under competition settings.The system is designed to handle:

- task parsing
- constraint-aware planning
- world-state updating
- Stage 2 error correction
- multi-goal task execution
- score-oriented decision making

The competition has two stages. In Stage 1, the initial environment is reliable; in Stage 2, wrong information and answer-based correction are enabled, so the planner must be more robust. Small objects must always include color information in `info`, `instr`, and `nl`. :contentReference[oaicite:0]{index=0}

## Main Features

- Constraint back-inference for `mustnear`, `mustin`, and `mustopenclose`
- Multi-`goto` task handling
- Filtering of wrong objects and wrong constraints
- Checking whether a task is already satisfied before execution
- Perception-based world-state update
- Improved `takeout` execution logic
- Better handling of conflict-heavy task sets

The recent optimization work focused on improving robustness, logical correction of missing or wrong environment information, and better handling of special cases. :contentReference[oaicite:1]{index=1}

## Implemented Improvements

So far, the planner has been improved in the following aspects:

- better initialization and reset logic
- stronger fault tolerance for wrong objects
- constraint back-inference and environment updating
- improved handling of single-constraint / multi-task conflict cases
- multi-`goto` planning support
- repeated large-object checking in `puton`
- dynamic-array replacement and boundary checking
- checking for already completed tasks
- improved perception update for missing / misplaced objects
- improved `takeout` execution logic
- wrong-small-object checking in `goto` tasks :contentReference[oaicite:2]{index=2}

## Current Limitations

Some issues are still being improved:

- fault tolerance can be further strengthened
- low-level execution logic still needs refinement
- `pickup` / `goto` conflicts are not fully resolved yet :contentReference[oaicite:3]{index=3}

From later code analysis, potential future directions include stronger error handling, better task-priority models, centralized state management, caching, and more advanced constraint reasoning. :contentReference[oaicite:4]{index=4} :contentReference[oaicite:5]{index=5}

## Build

```bash
mkdir build
cd build
cmake ..
make -j
```


According to the platform guide, this generates the platform executable `cserver` and the team executable `example`. 

## Run with the Official Platform

The official workflow is:

1. put test files into `tests/example`
2. put your code into `example`
3. make sure both the root directory and the `example` directory contain `CMakeLists.txt`
4. build in `build/`
5. run `cserver`
6. run your own executable in another terminal

Example:

<pre class="overflow-visible! px-0!" data-start="3227" data-end="3319"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>./cserver </span><span class="ͼ12">-td</span><span> ../tests/example </span><span class="ͼ12">-eval</span><span> ../lib/libasp </span><span class="ͼ12">-log</span><span> log </span><span class="ͼ12">-mode</span><span></span><span class="ͼz">'it'</span><br/><span>./example</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>

## Repository Structure

<pre class="overflow-visible! px-0!" data-start="3346" data-end="3447"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><div class="cm-content q9tKkq_readonly"><span>.</span><br/><span>├── README.md</span><br/><span>├── CMakeLists.txt</span><br/><span>├── src/</span><br/><span>├── include/</span><br/><span>├── config/</span><br/><span>├── docs/</span><br/><span>└── tests/</span></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>

## Notes

This project is competition-oriented. Since the scoring depends on completed goals, maintained constraints, action count, and execution efficiency, the planner is designed to balance reward, risk, and execution cost instead of simply executing tasks in order. For public release, it is recommended to include only:

* your own source code
* your own documentation
* self-made sample cases

Do not directly upload official platform binaries or private competition materials.
