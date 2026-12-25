---
title: Leaked Adoptium Key Signs Tampered Temurin 17 Linux Build
kicker: SECURITY
description: "A compromised Eclipse Adoptium bot account redirected Temurin 17’s Linux download link for over four minutes, with signatures still verifying against the projec"
slug: leaked-adoptium-key-temurin-17-supply-chain
date: 2026-12-25
author: The Daily Byte
tags: ["security", "open-source", "java", "supply-chain"]
model: llama-3.3-70b-versatile
image_url: "/images/2026-12-25/leaked-adoptium-key-temurin-17-supply-chain.jpg"
---

A compromised bot account tied to Eclipse Adoptium pointed the marketplace download link for a Linux build of Eclipse Temurin 17 at an outside web host for just over four minutes on December 24, and the altered listing still carried signatures that verify against the project’s marketplace signing key.

The incident was reported by The Hacker News on December 25, 2026, citing security researchers who discovered the tampered listing hours after the signing key and other CI credentials were exposed. Eclipse Temurin is the Adoptium project’s free build of OpenJDK, and version 17 is a widely used long-term release for Java development.

Here is what is known, what is not, and how to verify your own downloads.

## What the researchers observed

According to the report, a bot account belonging to Eclipse Adoptium modified the download URL attached to a Temurin 17 marketplace listing. Instead of pointing to the project’s own infrastructure, the link directed users to an external web host. The change remained live for slightly more than four minutes before it was corrected.

The listing in question was for a Linux build. The report does not specify whether Windows or macOS listings were affected, and it does not identify the outside host or the operator of the bot account.

## Why a valid signature is the problem

The altered listing was not unsigned. It carried fresh signatures that cryptographically verify against Eclipse Adoptium’s marketplace signing key. In practice, that means any user or automated pipeline checking the marketplace signature would have seen the tampered link as legitimate.

This is the core supply-chain risk: a stolen signing key lets an attacker make malicious or redirected downloads appear authorized. Four minutes is a short window, but it is long enough for automated systems, mirror scripts, or developers who clicked through quickly to pull a build from an attacker-controlled server.

## What happened before the discovery

Researchers found the tampered listing hours after the signing key and other CI material were exposed, according to the report. The exact time of exposure, the method of theft, and whether the same credentials were used for other projects are not detailed in the available coverage.

The Hacker News report does not name the researchers or the organization that made the discovery, and it does not state whether any downloads were actually served from the outside host during the four-minute window.

## What Eclipse Adoptium and Temurin are

Eclipse Adoptium is an Eclipse Foundation project that provides prebuilt OpenJDK distributions. Temurin is its flagship build, used by development teams that want a free, supported Java runtime without licensing directly from Oracle. Temurin 17 is a long-term support release, meaning many production systems and CI pipelines depend on it.

Because the project signs marketplace listings, developers often treat a valid signature as proof that a download has not been tampered with. This incident shows that assumption depends entirely on the signing key remaining under the project’s control.

## How to verify your Temurin download

If you downloaded a Temurin 17 Linux build around December 24, do not assume it is safe solely because the marketplace signature checked out. Cross-check the file’s checksum against an independent source, such as the Adoptium website or the project’s GitHub releases page.

You can compute the SHA-256 digest of a downloaded archive like this:

```bash
sha256sum OpenJDK17U-jdk_x64_linux_hotspot_17.0.x.tar.gz
```