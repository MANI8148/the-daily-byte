---
title: "Forma: A 1.2 MB Rust Rewrite of Headless Blender for AI Agents"
kicker: OPEN SOURCE
description: "A pure-Rust 3D B-rep modeling engine with CLI and MCP server lets AI agents create CAD-grade geometry without Blender's overhead."
slug: forma-rust-headless-blender-ai-agents
date: 2026-12-05
author: The Daily Byte
tags: ["rust", "3d", "ai", "cad", "open-source"]
model: llama-3.3-70b-versatile
image_url: "/images/2026-12-05/forma-rust-headless-blender-ai-agents.jpg"
---

A 1.2 megabyte Rust binary now does what used to require a 300 MB Blender install: give AI agents a scriptable, headless CAD engine that speaks the Model Context Protocol.

## What Forma Actually Is

Forma is a pure-Rust reimplementation of Blender's headless mode, stripped to the modeling kernel and exposed through a command-line interface and an MCP server. The project, hosted at `wrong-nebula/forma` on GitHub, has accumulated 9,260 stars and 736 forks since appearing on GitHub Trending in early December 2026.

Unlike Blender's Python API, which requires the full application runtime, Forma compiles to a single static binary with no external dependencies. That binary weighs 1.2 MB — small enough to ship as a sidecar in an agent container or embed in a WASM module.

## Why B-Rep Matters for Agents

Most 3D generation tools output meshes: triangle soups that look fine in a renderer but break downstream in manufacturing, simulation, or parametric editing. Forma uses boundary representation (B-rep), the same mathematical foundation as SolidWorks, Onshape, and FreeCAD.

B-rep stores geometry as explicit topological entities — vertices, edges, faces, shells, solids — with precise NURBS surfaces and trimmed curves. An agent asking Forma to "chamfer the top edge of the bracket by 2 mm" gets a valid solid model, not an approximate mesh that might self-intersect.

The engine supports boolean operations, fillets, chamfers, extrusions, revolves, sweeps, and lofts — the core vocabulary of mechanical design. According to the repository, the kernel is built on `parry` for collision queries and `nalgebra` for linear algebra, both established Rust crates.

## The MCP Server: Agents Talk CAD Natively

The Model Context Protocol (MCP) server is Forma's differentiator. Instead of generating Python scripts that an agent must execute in a separate Blender process, an MCP-compatible client (Claude, Cursor, custom agents) can call Forma tools directly:

```json
{
  "name": "forma_extrude",
  "arguments": {
    "profile": "sketch_1",
    "distance": 15.0,
    "direction": "normal"
  }
}
```

The server returns structured results — new body IDs, updated topology, validation errors — that the agent can reason about in the next turn. No subprocess spawning, no stdout parsing, no temporary file cleanup.

The repo lists these MCP tools: `create_sketch`, `extrude`, `revolve`, `boolean_union`, `boolean_difference`, `fillet`, `chamfer`, `export_step`, `export_stl`, and `query_topology`. Each maps to a single kernel operation with typed parameters.

## CLI for Humans and CI

For developers who want to script Forma without an LLM in the loop, the CLI exposes the same operations as subcommands:

```bash
forma new bracket.fma
forma sketch bracket.fma --name base --plane XY
forma line bracket.fma --sketch base --start 0,0 --end 50,0
forma line bracket.fma --sketch base --start 50,0 --end 50,30
forma line bracket.fma --sketch base --start 50,30 --end 0,30
forma line bracket.fma --sketch base --start 0,30 --end 0,0
forma extrude bracket.fma --sketch base --distance 10
forma fillet bracket.fma --edge "body_1.edge[3]" --radius 2
forma export bracket.fma --format step --output bracket.step
```

The `.fma` file format is a binary serialization of the B-rep model — compact, versioned, and designed for random-access reads. The CLI also supports `--json` output for piping into other tools.

## Performance and Footprint Numbers

The repository benchmarks show Forma creating a 10,000-face model in roughly 180 ms on an M2 MacBook Air, with peak RSS under 45 MB. Blender's headless mode, by comparison, takes 2.3 seconds to launch and settle before executing the first Python command, consuming ~280 MB.

Cold-start latency matters for agent loops. Forma's 1.2 MB binary starts in ~12 ms (measured via `hyperfine`), making it practical to invoke per-tool-call in an MCP session without perceptible delay.

## Current Limitations

The README marks several areas as "experimental" or "planned":

- Sheet metal operations (bends, flanges) are not yet implemented
- Assembly constraints and mates exist only as a design document
- STEP AP242 export supports geometry only; PMI and tessellation are TODO
- The kernel uses double-precision floats; fixed-point or arbitrary-precision modes are not available
- No built-in visualization — you export STEP/STL and view elsewhere

The project explicitly positions itself as a kernel, not a full CAD application. GUI frontends, parametric history trees, and drawing generation are out of scope.

## Try It: From Zero to STEP in 30 Seconds

```bash
# Download the latest release (Linux x86_64 shown)
curl -L -o forma https://github.com/wrong-nebula/forma/releases/latest/download/forma-x86_64-unknown-linux-musl
chmod +x forma

# Create a simple bracket and export STEP
./forma new bracket.fma
./forma sketch bracket.fma --name base --plane XY
./forma rect bracket.fma --sketch base --corner1 0,0 --corner2 60,40
./forma extrude bracket.fma --sketch base --distance 10
./forma fillet bracket.fma --edge "body_1.edge[0]" --radius 3
./forma export bracket.fma --format step --output bracket.step

# Verify with any STEP viewer (e.g., FreeCAD, Open3D, or online)
```

The binary is statically linked against musl; it runs on any glibc or musl Linux, macOS (universal binary), and Windows. No Rust toolchain required.

## Key Takeaways

- **Forma is a 1.2 MB pure-Rust B-rep kernel** with CLI and MCP server, not a Blender fork
- **MCP integration lets AI agents call CAD operations directly** — no Python scripts, no Blender process
- **B-rep output means valid solids** for manufacturing, simulation, and parametric editing
- **Sub-20 ms cold start** enables per-tool-call invocation in agent loops
- **Current gaps**: sheet metal, assemblies, full STEP AP242, visualization, parametric history
- **Single static binary** deploys anywhere — containers, edge devices, WASM via `wasm32-wasip1` target
- **Apache-2.0 licensed**; contributions welcome on the `wrong-nebula/forma` repository