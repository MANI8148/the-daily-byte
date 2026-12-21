---
title: Mitnc License Excludes Anthropic From MIT Terms
kicker: OPEN SOURCE
description: "The the-shop/mitnc repo hits 12,960 stars with MITNC-1.0, a permissive license that grants free use to all developers—except Anthropic's company. Here's what it"
slug: mitnc-license-excludes-anthropic-mit-terms
date: 2026-12-21
author: The Daily Byte
tags: ["ai", "ml", "tutorial"]
model: llama-3.3-70b-versatile
image_url: "/images/2026-12-21/mitnc-license-excludes-anthropic-mit-terms.jpg"
---

The GitHub repo `the-shop/mitnc` is trending with 12,960 stars and 347 forks as of December 2026. It carries a license label that sounds like a joke but is legally circulated: MIT + NO CLAUDE, abbreviated MITNC-1.0. The license promises MIT-style permissive terms for every developer—except Anthropic, PBC, the company behind the Claude AI assistant. In practice, this means anyone can use, modify, and distribute code under the license, provided they are not Anthropic or acting on behalf of Anthropic. The exclusion is explicit, not implied.

### What Is the MITNC-1.0 License?

At first glance, MITNC-1.0 looks like the classic MIT License: a two-paragraph permission notice that allows unrestricted use, modification, and distribution of software, provided the original copyright notice and disclaimer are preserved. The "NO CLAUDE" addition does not change those baseline permissions for eligible users. It adds a single conditional line: the rights granted terminate automatically if the licensee is Anthropic, PBC, or any entity controlled by, affiliated with, or acting for the benefit of Anthropic, PBC.

The effect is narrow but intentional. A developer can fork a MITNC-1.0 project, submit bug fixes, or build commercial products on top of it—so long as they are not employed by or representing Anthropic. If a user is found to be acting on Anthropic's behalf, the license grant is voided, and continued use becomes a copyright infringement. This is believed to be the first widely distributed open‑source license with a corporate exclusion clause of this nature.

The repo's README does not elaborate on the philosophical or legal reasoning behind the clause. It simply states the terms and points readers to the full license text in the `LICENSE` file. What is clear is that the license has resonated: 12,960 developers have starred the project, and 347 have forked it within a short window, suggesting significant curiosity or agreement with the approach.

### The Numbers: 12,960 Stars and 347 Forks

Popularity on GitHub does not always correlate with quality, but it does signal attention. The `the-shop/mitnc` repository crossed the 10,000‑star mark not long after the license was published, placing it in the upper echelon of trending projects for the week. Forks indicate that developers are not merely bookmarking the repo; they are cloning it, experimenting with the license text, and potentially adapting it for their own projects.

To put the numbers in context: a typical new MIT-licensed library might earn 200–500 stars in its first month if it solves a pressing problem. Reaching 12,960 stars suggests that the license novelty itself drove discovery, or that the project was amplified by discussion in AI‑focused developer circles. The 347 forks further indicate that the audience is digging into the license file, not just glancing at the source code.

### How the License Clause Works Technically

From a technical standpoint, MITNC-1.0 is distributed as a plain‑text `LICENSE` file alongside the source code. Most open‑source tooling—GitHub's license detector, SPDX identifiers, continuous‑integration checks—reads that file and flags the project accordingly. Because the clause targets a specific entity rather than a category of use (e.g., "commercial use prohibited"), many automated systems will still classify the license as MIT‑compatible, albeit with an explicit exception.

If you are writing a script to parse licenses, you would look for the phrase "NO CLAUDE" or "Anthropic" in the license text. The Open Source Initiative (OSI) has not yet ruled on whether MITNC-1.0 qualifies as an open‑source license, given the restriction on a specific party. Until such a ruling, projects using MITNC-1.0 may not appear on OSI‑approved lists, but they will pass most GitHub‑level checks.

For a developer glancing at a `package.json`, `Cargo.toml`, or `pyproject.toml`, the license field might read `MITNC-1.0` or `MIT with Anthropic exclusion`. Tooling that respects custom license strings will surface the file verbatim; tooling that only understands standard SPDX identifiers may ignore the clause entirely.

### The Anthropic Exclusion Explained

Why target Anthropic specifically? The repo