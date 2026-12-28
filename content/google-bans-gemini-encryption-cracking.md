---
title: Google Bans Gemini Encryption Cracking After OpenAI
kicker: AI
description: "Google updates its Generative AI Prohibited Use Policy to block Gemini from cracking encryption, joining OpenAI and Anthropic in restricting model misuse."
slug: google-bans-gemini-encryption-cracking
date: 2026-12-28
author: The Daily Byte
tags: ["ai", "ml", "security"]
model: llama-3.3-70b-versatile
image_url: "/images/2026-12-28/google-bans-gemini-encryption-cracking.jpg"
---

Google has begun embedding safeguards into its Gemini AI models to stop them from being used to crack popular encryption schemes, the company announced this weekend. The move follows similar prohibitions from OpenAI and Anthropic, and it signals a growing industry consensus that large language models must not be weaponized against real‑world cryptography.

### Google's Prohibited Use Policy Update
Google’s Generative AI Prohibited Use Policy now explicitly bars the use of its models “to break or reduce the security of” widely deployed cryptographic schemes. The wording closes a loophole that previously allowed developers to experiment with cracking algorithms under the guise of research. According to the report, the change was rolled out alongside broader “safeguards” that throttle or refuse requests designed to undermine encryption such as AES, RSA, or ECDSA. The policy update went live on Sunday, the same day Google confirmed it was “actively rolling out” the new guardrails.

### Industry‑Wide Crackdown on AI‑Powered Crypto Attacks
OpenAI was the first of the three majors to act, announcing in early December that its models would refuse any prompt asking for help with breaking encryption. Anthropic followed a few days later with a comparable stance. Google’s adoption of the same language creates a unified front: the three leading LLM providers now share a prohibited‑use clause that targets cryptographic attacks. This coordinated shift is noteworthy because it moves the conversation from ad‑hoc moderation to a de‑facto industry standard.

### Technical Safeguards: What Google Actually Changed
Google has not published a detailed technical specification, but the report outlines the pattern of safeguards. The Gemini model now includes a classification layer that detects prompts asking for “decryption,” “key recovery,” or “cryptanalysis.” When such intent is recognized, the model either refuses the request outright or returns a generic safety‑oriented response. Additionally, Google is believed to have tightened input‑filtering at the API gateway, routing suspicious queries to a human‑review queue. These measures are reactive rather than predictive—they intervene after the intent is detected, not before the model generates a potentially harmful continuation