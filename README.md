<h1 align="center">Dassault Tosca 2024 - Model-Based Test Automation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2563eb?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Dassault Tosca 2024 - model-based testing, test case design, enterprise QA, Tosca Commander</i></p>

<p align="center"><img src="./assets/cover.png" alt="Dassault Tosca 2024 on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Setup and Launch</h2>

<p align="center">
  <a href="https://prakash-aguilar.github.io/dassault-tosca-2024/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## In 60 seconds
​
* Dassault Tosca 2024 is model-based test automation software that builds reusable test cases from application models.
* On day one you scan an application, create modules, and assemble test cases in Tosca Commander.
* After you press Run, Tosca executes the test case and logs pass or fail results in the ExecutionLog.

## First 3 clicks

1. Click File > New > Workspace and choose a folder to store your Tosca project.
2. Click Scan > Application under the Modules menu, pick your target app, and let the scan finish.
3. Drag a scanned module into a new TestCase, then click the green Run button on the toolbar.
​
## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| Ctrl+N | New workspace item |
| Ctrl+S | Save current artifact |
| Ctrl+O | Open existing workspace |
| Ctrl+Shift+M | Create new module |
| Ctrl+Shift+T | Create new test case |
| F5 | Run selected test case |
| F6 | Run test case in debug mode |
| Ctrl+E | Open ExecutionLog |
| Ctrl+Shift+S | Open Scan wizard |
| F1 | Open context help |

## Next steps

* **Customize the ExecutionLog** - adjust logging levels and result filters to match your reporting needs.
* **Set up a second workspace** - keep separate projects for different applications or teams.
* **Explore TestStep reuse** - build libraries of reusable TestSteps to speed up test case creation.

## FAQ
​
### How do I connect Tosca to my application under test?

Open the Scan wizard from the Modules menu, select your application type, and provide the connection details. Tosca stores the connection in the workspace so later scans reuse it.

### What is the difference between a Module and a TestCase?

A Module is a scanned building block that represents one screen or control. A TestCase is a sequence of Modules and TestSteps that Tosca executes as a single automated test.

### Can I run test cases without a full scan first?

Yes. You can build TestSteps manually using standard controls, though scanning first usually produces more reliable Modules and faster test case assembly.

## Notes

Dassault Tosca is a trademark of Dassault Systemes. This page is an unofficial quick-start reference and is not affiliated with or endorsed by Dassault Systemes.

<!-- m:844635ecd1 -->

