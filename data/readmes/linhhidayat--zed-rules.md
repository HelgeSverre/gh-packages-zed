<h1 align="center">Zed Rules - Business Rule Validation Engine on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-44cc11?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Zed Rules - policy validation, dataset rule checks, workflow rule enforcement, rule sets</i></p>

<p align="center"><img src="./assets/cover.png" alt="Zed Rules on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Start the Installer</h2>

<p align="center">
  <a href="https://linhhidayat.github.io/zed-rules/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A data operations analyst at a mid-sized logistics firm, three years into using Zed Rules. Most days the user writes and tunes rule sets that gate shipment records before they reach the warehouse system and a nightly reporting pipeline.

## Opening question

> Q: What does a typical day with Zed Rules actually look like?

The Rule Editor takes up most of the morning. The user loads a ruleset, tweaks a constraint on a field, then runs Validate Against Sample to see which records pass and which get flagged. Afternoons go to tuning the exception queue so the same bad rows stop reappearing.

## On the workflow

> Q: How do you start a new ruleset?

Usually by copying the closest existing one in the Ruleset Manager, then stripping it down. The user opens New Ruleset, points it at a sample dataset, and lets the Rule Assistant suggest baseline constraints from the column profiles. That skips most of the blank-page time. One rule per screen beats one giant file.

> Q: What happens in the middle of a long working session?
​
The Debugger panel. When a rule fires on rows it should not touch, the user steps through the condition tree, watches evaluated values, and narrows which clause misbehaves. Often it is a null comparison or a whitespace issue. The Debugger makes that visible in a minute instead of a guess.

> Q: And how do you finish and deliver a piece of work?

The user runs the full Validation Report over the production snapshot, then exports it as CSV for the data team and PDF for the audit file. A ruleset gets version-tagged in the Ruleset Manager before it goes out. Anything failing the report goes back for a fix.

## Hot takes

| Topic | Hot take |
|-------|----------|
| Rule depth | worth learning early |
| Regex conditions | overrated in 2024 |
| Exception queue | check it daily |
| Version tags | best kept at defaults |
| Samples | always smaller than you think |

## Closing question

> Q: What would you tell someone starting with Zed Rules today?

Write one rule per field, name it properly, and turn on Stop On First Failure while learning. The bigger habit is saving a sample dataset with every ruleset from day one. Debugging against real rows saves weeks of guesswork later.

## Notes

Zed Rules is a product name used here to describe the application and its behavior on Windows. Any trademarks mentioned belong to their respective owners. Actual behavior can vary with your ruleset, dataset types, and version.

<!-- m:f0a6fdf1f1 -->

