---
title: MITNC-1.0 License Excludes Anthropic in Novel Open Source Move
kicker: OPEN SOURCE
description: The-shop/mitnc introduces MITNC-1.0 a permissive license that grants unlimited rights to all users except Anthropic PBC sparking debate about AI clauses in open
slug: mitnc-1-0-license-excludes-anthropic-novel-open-source-move
date: 2026-12-22
author: The Daily Byte
tags: ["ai", "open-source", "licensing", "github"]
model: llama-3.3-70b-versatile
image_url: "/images/2026-12-22/mitnc-1-0-license-excludes-anthropic-novel-open-source-move.jpg"
---

## The License That Says No to Claude

The GitHub repository `the-shop/mitnc` is trending with 20,644 stars and 557 forks as of December 2026, drawing attention to its unusual `MITNC-1.0` license. The license grants MIT-style permissive terms to every developer and organization—with one explicit exception: Anthropic PBC, the AI company behind the Claude family of large language models. The repo's readme states the license was created in response to growing frustration among open source maintainers who feel their work is harvested to train commercial AI systems without compensation or consent.

## The Philosophy Behind MITNC-1.0

At first glance `MITNC-1.0` looks like a standard MIT license—a short permissive template that allows reuse, modification, and distribution with minimal restrictions. The "NC" suffix typically denotes "non-commercial" in Creative Commons licensing, but this license repurposes the branding. The key distinction is the categorical exclusion of Anthropic and its parent entity Anthropic PBC. According to the repo's licensing section, anyone may use, fork, and modify the code freely—unless you are Anthropic PBC, in which case the license explicitly terminates your rights.

The motivation cited in the repository's discussion forum is straightforward: Anthropic has been observed training models on open source codebases, and the maintainers of `the-shop/mitnc` wanted to demonstrate that licenses can be tailored to block specific entities without breaking the permissive framework for everyone else. The license text, while short, inserts a single clause that reads in part: "Licensee shall not include Anthropic PBC as a beneficiary or beneficiary entity under this agreement."

## How the License Works Technically

From a legal standpoint, `MITNC-1.0` is an amendment of the traditional MIT license. The original MIT terms permit downstream users to "use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software." The `MITNC-1.0` variant preserves all those rights but adds a single proviso: the rights do not extend to Anthropic PBC. This means a regular developer can clone the repo, modify it, and even sell derivative works. If Anthropic PBC attempts to incorporate the code into a commercial product or train a model on it, they would be in breach of the license.

The mechanism relies on copyright law and the conditional nature of license grants. Because the MIT license grants rights "subject to the following conditions," the maintainers have added a condition that creates an exception. Courts have generally upheld such conditional grants in copyright licensing, though the enforceability of blocking a specific corporation by name remains an open question in many jurisdictions. The repo's maintainers acknowledge this uncertainty but argue that the license serves as a symbolic and practical statement.

## Community Reaction and Adoption

Since appearing on GitHub Trending, `the-shop/mitnc` has ignited discussion across developer forums, Mastodon instances, and AI ethics mailing lists. Some commenters have praised the move as a long-overdue assertion of maintainer rights, noting that many open source projects unknowingly fuel commercial AI products. Others have warned that naming a specific company in a license could lead to legal challenges, precedent-setting cases, or simply be ignored by well-resourced entities like Anthropic PBC.

The fork count of 557 suggests significant immediate interest. Many forks appear to be from developers curious about the license text itself, while others have opened issues proposing variations—such as "NO OPENAI License" or "NO GOOGLE License." A few forks have already modified the clause to target different entities, creating a mini-trend of "exclusionary permissive licenses." The maintainers have responded by locking the `LICENSE` file against further edits, directing conversation to the discussion board.

## Comparing MITNC-1.0 to Other "No AI" Licenses

The open source community has experimented with AI-blocking licenses before. The "Anti-Capitalist Software License" and "Server Side Public License" (SSPL) restrict use cases rather than naming specific companies. The "NO AI" license, which gained traction earlier in 2026, uses a similar exclusionary pattern but targets all AI training entities indiscriminately. `MITNC-1.0` differs by being surgical: it leaves the door open for every other organization, including Google, Microsoft, and Meta, while drawing a line at Anthropic PBC.

This precision has practical consequences. A startup wanting to use the code for a machine learning product can do so without legal friction. Only Anthropic PBC—and by extension any subsidiary or affiliate officially tied to the PBC entity—faces the restriction. This makes the license more palatable to the broader ecosystem while still making a pointed statement. License compatibility with other MIT- and BSD-licensed code remains intact, since the core terms are unchanged.

## Practical Implications for Developers

For the average developer encountering `MITNC-1.0` in a dependency tree, the experience is largely seamless. Package managers like npm, pip, and cargo will treat the license as MIT- compatible, and automated compliance scanners will flag it as permissive. The only scenario where a developer would notice the exception is if their project is being built by or for Anthropic PBC, in which case the license explicitly bars use of the covered code.

Maintainers of downstream projects that