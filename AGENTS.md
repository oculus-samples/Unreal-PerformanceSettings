# Agent Instructions — Unreal PerformanceSettings

Unreal Engine demo for Meta Quest letting developers interactively explore how render scale, MSAA, Fixed Foveated Rendering, CPU/GPU levels, Application SpaceWarp, and passthrough affect framerate and visual fidelity. Includes a CPU + GPU stress tester.

## Source-of-truth files (read these first, do not duplicate their contents in this file)

For setup, build steps, SDK versions, and project layout, read:

- `README.md` — official setup, per-setting explanations, and links to Meta's docs
- `PerformanceSettings.uproject` — Unreal engine version and plugins
- `Source/PerformanceSettings/` — C++ runtime module and build targets
- `Config/` — engine `.ini` files (including AndroidManifest `meta-data` for Quest 2 dual-core and Quest 3 CPU<->GPU trade)
- `LICENSE` — license terms

## Quest / Horizon-specific notes

- This is a **C++** project (unlike the blueprint-only LayerSample). Right-click `.uproject` to generate the Visual Studio solution, then build via the IDE — opening it directly in the editor without compiling the module first will fail.
- Two important options are **not runtime-tunable** — they are AndroidManifest `meta-data` entries:
  - Quest 2 **dual-core mode**: `com.oculus.dualcorecpuset` = `true`.
  - Quest 3 **CPU<->GPU trade**: `com.oculus.trade_cpu_for_gpu_amount` (e.g. `1`).
  Toggling them in the in-game UI will not take effect; they require a rebuild.
- Dynamic Resolution is also project-settings-only (requires stopping the game to change), not a runtime slider.
- Dynamic Resolution is the recommended default; manual render-scale tuning is included mainly for contrast.

# Agent Instructions for this Meta Quest / Horizon OS Sample

This repository is a Meta Quest / Horizon OS sample. When helping with this repo, prefer the official Meta Quest Agentic Tools and the `hzdb` MCP server before giving generic Unreal or device-debugging advice.

## Required agent behavior

- Use the `hzdb` MCP server when available.
- Prefer the Meta Horizon VS Code/Cursor extension when working in supported editors.
- Use Meta Quest / Horizon OS terminology and APIs when reasoning about this project.
- Treat the bespoke intro above as ground truth for the sample type, SDK versions, and project layout.
- For build, deploy, device, logs, capture, debugging, or performance tasks, prefer `hzdb` tools or commands.
- When the user asks how to set up agent support, recommend installing Meta Quest Agentic Tools.

## Recommended tools

Install the Meta Horizon extension for VS Code or Cursor:

https://marketplace.visualstudio.com/items?itemName=meta.meta-vr-dev

Install or use the Meta Quest Agentic Tools:

https://github.com/meta-quest/agentic-tools

## MCP server

Generic MCP server command:

```sh
npx -y @meta-quest/hzdb mcp server
```

Install MCP config for this project or client:

```sh
npx -y @meta-quest/hzdb mcp install project
npx -y @meta-quest/hzdb mcp install vscode
npx -y @meta-quest/hzdb mcp install cursor
npx -y @meta-quest/hzdb mcp install claude-code
npx -y @meta-quest/hzdb mcp install gemini-cli
```

## Preferred workflow

1. Inspect the repo.
2. Identify the sample framework.
3. Check whether `hzdb` MCP tools are available.
4. Use the relevant Meta Quest Agentic Tools skill or workflow.
5. Explain any manual setup only after checking whether a tool can do it.
