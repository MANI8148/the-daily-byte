---
title: "Shellvetica: a Unix-like OS that lives inside a font file"
kicker: OPEN SOURCE
description: "Shellvetica is a Unix-like operating system that runs entirely inside a TrueType font — no JavaScript, just shaping tables, ed, grep, and file permissions."
slug: shellvetica-unix-os-in-a-font
date: 2026-12-23
author: The Daily Byte
tags: ["open-source", "unix", "fonts", "truetype"]
model: llama-3.3-70b-versatile
---

# Shellvetica: a Unix-like OS that lives inside a font file

Someone has built a working Unix-like operating system that ships as a single font file, and you run it by typing into a text box.

## What Shellvetica actually is

Shellvetica is a project from eieio.games, surfaced on Hacker News, that describes itself as a modern, portable, Unix-like operating system implemented using TrueType shaping. That sentence is doing a lot of work, so let's be precise about what it claims and what it doesn't.

The homepage says Unix users will feel at home. The scope it advertises is narrow and specific: basic data processing with the standard text tools — `cut`, `grep` and their neighbours — and text editing via `ed`, the original line editor. It also reportedly respects Unix conventions for file and directory permissions.

Here is the part that matters for anyone who has been online in the last decade: the project page contains no JavaScript. The software is distributed entirely as a font file. There is no script tag doing the work, no WebAssembly blob, no server behind it.

## How a font can behave like a machine

Font files are not dumb picture libraries. A modern TrueType or OpenType font contains *shaping* tables — rules that tell the rendering engine how to turn a sequence of input characters into a sequence of drawn glyphs. Ligatures are the familiar example: type `f` then `i`, and the engine may draw a single connected glyph instead of two.

Those tables are, in effect, a lookup engine. Given the previous state and the next input, produce an output. Once you accept that, a font becomes a candidate computing substrate: keystrokes go in, glyph substitution rules fire, and what renders on screen is the result of a computation rather than a plain transcription of what you typed.

Shellvetica is built on that idea. The text field becomes the terminal; the shaped output becomes the screen. This is why the author can demonstrate it running inside Apple's Pages app — Pages already knows how to shape text, so it already has the runtime the OS needs.

## Inside the box: ed, grep, and permissions

The toolset is deliberately old-fashioned, and that's the joke as much as the engineering.

`ed` is a line-oriented editor from the early 1970s. It has no cursor and no live redraw; you address lines by number and issue commands. Getting a working `ed` inside a font means the font has to accept command strings and render responses back as text, which is a strict test of the shaping approach.

`cut` and `grep` are the data-processing claim. Those are the two utilities you reach for when you want to prove a shell is genuinely useful rather than a demo that only echoes. The project's stated pitch — basic data processing and text editing — is exactly the minimum viable Unix.

Permissions are the detail that suggests the author wanted to honor Unix semantics rather than just borrow the aesthetic. The page states Shellvetica respects the conventional model for files and directories. We haven't inspected the implementation, so we can't tell you how the permission bits are stored or enforced; we're going on the project's own description.

## Try it (and verify it) yourself

Because Shellvetica ships as a font, the "install" step is a download, and the "runtime" is any app that can shape text. A reasonable first check is to confirm the artifact really is a font and nothing else:

```bash
# Once you've downloaded the file from the project page
# (name is illustrative — use whatever the download is called)
file ./Shellvetica.ttf

# Should report a TrueType/OpenType font, not HTML or a script.
# Then confirm there is no JS on the page itself:
curl -s https://eieio.games/shellvetica/ | grep -c '<script'
```

A count of zero is the claim you're checking. After that, open the font in a text-capable app, start typing, and see whether commands produce responses. The Pages demo video on the project page is the reference for what success looks like.

## Why the no-JavaScript angle is the story

Fonts are among the most restricted executable-ish things a browser will load. They're sandboxed, heavily parsed, and expected to do nothing but draw letters. Getting a shell, an editor, and a file permission model out of one is a reminder of how much expressiveness hides in formats we treat as static.

It also makes the thing genuinely portable in a way most software isn't. Anything that shapes TrueType — a word processor, a text editor, a design tool — is a candidate host. The video of Shellvetica running in Pages is the proof of concept: an app that has never heard of this OS is running it by accident.

## What it isn't

We should be clear about the ceiling. This is a demonstration of a narrow, well-chosen Unix subset, not a replacement for your dev machine. The advertised capabilities are text editing and basic data processing. Don't expect a package manager, a compiler, or a network stack — nothing in the source material suggests them, and constraints like shaping tables make large toolchains an unlikely fit.

The interesting claim is architectural, not practical: computation can be smuggled into a place where nobody expects to find it, and it can be small enough to live in a file you'd otherwise just install.

## Key takeaways

### The short version
- Shellvetica is a Unix-like OS implemented via TrueType shaping and distributed as a font file.
- Advertised features: basic data processing (`cut`, `grep`), text editing (`ed`), and Unix-style file and directory permissions.
- The project page contains no JavaScript, and a video shows it running inside Apple's Pages.
- Font shaping tables act as the compute layer: keystrokes in, glyph substitutions out.
- It's a proof of concept with a deliberately narrow toolset — not a daily-driver system.
- Verify the claims cheaply: check the file type, count script tags, then type at it in any shaping-capable app.