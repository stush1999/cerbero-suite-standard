<h1 align="center">Cerbero Suite Standard - file format and malware analysis toolkit for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat" alt="Version 2026"></p>
​
<p align="center"><i>Cerbero Suite Standard - hex editing, PE inspection, archive extraction, embedded scripting</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cerbero Suite Standard on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Install on Windows 10/11</h2>

<p align="center">
  <a href="https://stush1999.github.io/cerbero-suite-standard/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A DFIR analyst who has spent eight years pulling apart suspicious binaries and malformed archives for incident response and monthly irs, and who has leaned on Cerbero Suite Standard for the last three of them.

## Opening question

> Q: What does a normal working day with Cerbero Suite Standard look like for you?

Most mornings start with a ticket and a file I know nothing about. I drop it into Cerbero Suite Standard, let the format detection tell me what I am actually holding, and work from there. The hex editor stays open the entire day, usually next to a PE or Mach-O view.

## On the workflow

> Q: How do you start a project in Cerbero Suite Standard?

Usually a single drag and drop. The file tree panel gives me the top-level format before I commit to anything, which is the main reason I stopped opening a separate hex tool first. From there I expand what looks worth chasing and ignore the rest.

> Q: What tools are you living in during the middle of a session?

The hex editor and the structure view, side by side. I annotate offsets with bookmarks so I can get back to the interesting bytes after a detour through an embedded resource. When an archive turns up inside a sample, I extract it in place and keep working in the same tab.

> Q: How do you finish and hand off your findings?

I export the workspace and write the key offsets and carved objects into my notes before closing. If a colleague needs to re-check something, I hand them the saved project rather than a loose file. For scripts I reuse, the embedded Python console does the repetitive carving and I paste the output straight into the report.
​
## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Hex editor | worth learning early |
| Format auto-detection | best kept at defaults |
| Embedded scripting | worth learning early |
| Resource extraction | overrated until you need it |
| PE parsing | trust the structure view |

## Closing question

> Q: What would you tell someone starting with Cerbero Suite Standard today?

Turn on the annotation bookmarks from day one and mark every offset you touch, even ones you think are obvious. Six months later you will be rerunning the same sample and those marks will save you an hour of rediscovery. Everything else can be learned on the fly.

## Notes

Cerbero Suite Standard is a product of Cerbero LLC. Windows is a trademark of Microsoft Corporation. Feature behavior and supported formats may change between releases, and no affiliation with other tools mentioned is implied.

<!-- m:413de4758f -->
