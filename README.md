<h1 align="center">Pearai Editor - Open Source AI Code Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0891b2?style=flat" alt="Version 2026"></p>
​
<p align="center"><i>Pearai Editor, AI code editor, Windows code editor, inline chat, multi-model refactoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pearai Editor on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://erdog1991.github.io/pearai-editor/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance C# developer who maintains several small WPF apps and contract web services, about a year into Pearai Editor for client work: refactoring legacy handlers, wiring API integrations, and reviewing pull requests from across the team.

## Opening question

> Q: What does a normal day in Pearai Editor look like for you?

The morning is mostly inline chat: I highlight a method, ask the model why a null check keeps sneaking past, and it explains before touching anything. Afternoons I run multi-model assistance on the same file to compare suggestions, then accept whichever diff reads cleanest.
​
## On the workflow

> Q: How do you start a project in Pearai Editor?

I open the folder directly rather than cloning through the GUI, let the indexer finish, then grab the assistant pane and ask for a map of the solution. One prompt about the entry points saves me twenty minutes of clicking through class files before I start anything.

> Q: What does the middle of a session look like?

Heavy refactoring. I keep the inline chat anchored to a selection and ask for a rename across the file. When I am unsure, I switch models on the same prompt and compare diffs side by side before accepting. The diff view is where I actually work.

> Q: How do you finish and hand work off?

I run a last pass with the chat pane asking for anything I missed in the changed files, then commit through the Git panel. Anything I want to flag for a reviewer goes into the commit message directly. No separate export step, just a clean commit.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Multi-model | worth it, not a gimmick |
| Inline chat | the whole point |
| Agent mode | overrated for small fixes |
| Keyboard shortcuts | worth learning early |
| Auto-accept | never do it |

## Closing question
​
> Q: What would you tell someone starting with Pearai Editor today?

Turn off auto-accept on the first day. Read every diff before it lands. Once you trust the model's edits blindly, you stop knowing your own codebase. Keep the inline chat selection-based, review suggestions honestly, and the tool earns its place fast.

## Notes

Pearai Editor is developed by the open source Pearai team. Windows is a trademark of Microsoft Corporation. The views above are one practitioner's honest take, not an endorsement or an official statement from the vendor.

<!-- m:f44d212388 -->
