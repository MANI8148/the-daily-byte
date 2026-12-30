---
title: Wet Pixels Brings Dynamic 3D Lighting to Pixel Art Games
kicker: OPEN SOURCE
description: "A Python toolkit and AI agent skill that adds real-time 3D lighting and weather to pixel art in any engine, with a Godot reference implementation."
slug: wet-pixels-dynamic-lighting-pixel-art
date: 2026-12-30
author: The Daily Byte
tags: ["gamedev", "python", "godot", "pixel-art", "open-source"]
model: llama-3.3-70b-versatile
image_url: "/images/2026-12-30/wet-pixels-dynamic-lighting-pixel-art.jpg"
---

A Python toolkit called Wet Pixels lets developers add real-time 3D lighting and weather effects to 2D pixel art without leaving their existing game engine.

## The Problem With Flat Pixel Art

Pixel art has always carried a trade-off: the aesthetic charm of hand-placed pixels comes at the cost of flat lighting. Traditional approaches bake shadows into sprites or use simple overlay techniques that don't respond to moving light sources. When a torch passes behind a character, the shadow doesn't shift. When rain falls, it doesn't splash off surfaces with varying elevation.

Wet Pixels, a repository from DeadInternetStudios that has gathered 1,778 stars and 189 forks on GitHub, approaches this differently. Instead of treating pixel art as a 2D texture, it reconstructs depth information from the sprite data and feeds that into a 3D lighting pipeline.

## How the Pipeline Works

The toolkit operates in three stages. First, a preprocessing step analyzes pixel art sprites to generate depth maps, normal maps, and material masks. This can run offline during asset preparation or at runtime for procedural content. Second, a lightweight runtime module integrates with the game engine's render pipeline, injecting the generated maps into a deferred lighting pass. Third, an optional AI agent skill — compatible with frameworks like LangChain and AutoGen — lets developers describe lighting changes in natural language ("make it stormy with lightning every 10 seconds") and have the system adjust parameters automatically.

The repository includes a complete Godot 4 reference implementation demonstrating real-time weather: rain that accumulates in depressions, lightning that casts dynamic shadows across the scene, and fog that respects the reconstructed depth of pixel geometry.

## Depth From Pixels: The Core Trick

The depth reconstruction doesn't require artists to paint height maps manually. Wet Pixels uses a multi-pass analysis:

1. **Silhouette extraction** isolates the opaque pixels of each sprite frame.
2. **Morphological operations** identify edges, corners, and concavities.
3. **Distance transforms** compute approximate distance from each pixel to the nearest background pixel.
4. **Heuristic classification** tags regions as flat ground, vertical walls, rounded volumes, or overhangs based on local geometry.

The result is a 16-bit depth texture where a character's nose sits closer to the camera than their ears, and a cobblestone street shows subtle variation between stones. Normal maps derive from the depth gradient, enabling specular highlights on wet surfaces.

## Integration Without Engine Lock-In

The Python toolkit exposes a clean CLI and a programmatic API. A typical asset prep command looks like:

```bash
wet-pixels process ./sprites/character/ --output ./build/maps/ --depth-method morph --normal-strength 0.8
```

This batch-processes a folder of PNG frames, writing depth, normal, and material textures alongside the originals. The runtime module is engine-agnostic: it emits standard GLSL/HLSL shader snippets and a JSON descriptor of the lighting parameters. The Godot demo shows one integration path, but the same maps work in Unity (URP/HDRP), Unreal (via material functions), or custom WebGL engines.

## The AI Agent Skill

For teams experimenting with LLM-driven tooling, Wet Pixels ships an agent skill definition (`skills/wet_pixels.yaml`) that exposes three actions:

- `set_weather(preset: str, intensity: float)` — switches between clear, rain, storm, snow, fog
- `set_time_of_day(hour: float)` — drives sun/moon position and ambient color
- `trigger_lightning()` — fires a one-off directional flash with screen-space shadow casting

An agent can chain these: "Transition to thunderstorm over 30 seconds, then strike lightning near the player." The skill handles interpolation and parameter validation, returning engine-ready commands.

## Performance Profile

The Godot demo runs at 4K/60 FPS on an RTX 3060 with 200 lit sprites on screen. The lighting pass adds roughly 1.2 ms GPU time at 1080p. CPU cost for the AI skill is negligible — it's essentially a parameter serializer. The preprocessing step scales linearly with sprite resolution; a 64×64 character frame processes in ~15 ms on a modern laptop CPU.

Memory overhead: two 16-bit textures (depth, normals) and one 8-bit material mask per sprite frame. For a typical 20-frame animation at 128×128, that's ~1.3 MB VRAM.

## Try It: Minimal Godot Setup

Clone the repo and open the Godot project in `examples/godot/`. The `Main.tscn` scene contains a `PixelWorld` node with a `WetPixelsRenderer` child. Press F5 to run. Press `W` to cycle weather, `T` to advance time, `L` to trigger lightning.

To use your own sprites:

1. Drop PNG frames into `assets/sprites/your_char/`
2. Run `python -m wet_pixels process assets/sprites/your_char/ --output build/maps/your_char/`
3. In Godot, create a `WetPixelsSprite` node, point its `atlas` property to the original frames, and its `maps` property to the generated folder.
4. Add the node to `PixelWorld`.

The sprite will now cast and receive dynamic shadows, react to rain accumulation, and show specular highlights on wet frames.

## Key Takeaways

- **Wet Pixels** reconstructs depth from pixel art automatically, enabling true 3D lighting without manual height maps.
- **Python toolkit** processes sprite folders offline or at runtime; outputs standard texture maps compatible with any engine.
- **Godot 4 demo** included — real-time rain, lightning, fog, and time-of-day cycles in ~1.2 ms GPU at 1080p.
- **AI agent skill** (LangChain/AutoGen compatible) lets LLMs control weather and lighting via natural language.
- **1,778 stars, 189 forks** on GitHub as of Dec 30, 2026 — active project with MIT license.
- **Integration path**: CLI for asset prep, shader snippets + JSON for runtime, engine-agnostic by design.