---
title: "best-open-source-ai-automation-tools-2026"
description: "Curated list of the best open source AI automation tools for 2026, covering self-hosted agents, workflow builders, MCP servers, DevOps, and agentic projects."
icon: 📋
category: developer-tools
---

# Best Open Source AI Automation Tools for 2026

[![Awesome](https://cdn.jsdelivr.net/gh/sindresorhus/awesome@main/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Topics](https://img.shields.io/github/stars/GagnDeep/awesome-best-open-source-ai-automation-tools-2026?style=social)

> This curated list covers the best open source AI automation tools for 2026 with a strict focus on public GitHub repositories, self-hosted or code-first workflows, and transparent licensing. It is designed for builders comparing agent frameworks, MCP servers, workflow engines, and AI-powered automation stacks without relying on proprietary SaaS products.

## Table of Contents
- [TL;DR](#tldr)
- [Why This List](#why-this-list)
- [Open Source Tools](#open-source-tools)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## TL;DR
- `apify/apify-mcp-server`, `connery-io/connery-sdk`, and `yepcode/mcp-server-js` are strong picks when you need tool exposure and agent integrations through MCP-style interfaces.
- `buildship-ai/buildship`, `EDEAI/OpenFlux`, and `vmDeshpande/ai-agent-automation` fit teams that want visual or code-driven workflow orchestration with AI in the loop.
- `codescan-ai/codescan`, `marcusquinn/aidevops`, and `ops0-ai/ops0-cli` are better aligned with engineering and DevOps automation.
- `obsei/obsei`, `BetaStreetOmnis/xhs_ai_publisher`, and `takeshy/obsidian-gemini-helper` show that AI automation is also practical for content, knowledge, and social workflows.
- Commit activity is shown with live GitHub badges because the exported research dataset contained stars, languages, and licenses, but not point-in-time commit dates.

## Why This List
The best open source AI automation tools matter because teams increasingly want automation that is inspectable, self-hostable, forkable, and adaptable to their own data, infrastructure, and governance rules. A useful list should not mix in closed SaaS products or vague “AI tools” that lack a public codebase. This repository only includes projects that resolve to public `github.com` URLs and organizes them by practical use case so developers, operators, and technical founders can evaluate real open source options faster.

## Open Source Tools

### Workflow Automation and Agent Orchestration

#### [CodeMachine-CLI](https://github.com/moazbuilds/CodeMachine-CLI)
> **Description:** CodeMachine-CLI positions itself as an AI-first automation and coding assistant for terminal-driven workflows. Its GitHub materials emphasize command-line execution, project scaffolding, and automating repetitive engineering tasks through a TypeScript-based interface. That makes it relevant for teams that want agentic actions without depending on a browser-only product. The repository is Apache-2.0 licensed, written primarily in TypeScript, and has a strong star count for a newer automation-oriented CLI. It is best treated as a developer-centric automation layer rather than a no-code business workflow tool.

- **GitHub:** [github.com/moazbuilds/CodeMachine-CLI](https://github.com/moazbuilds/CodeMachine-CLI)
- **Stars:** 2408 ⭐
- **Language:** TypeScript
- **License:** Apache-2.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/moazbuilds/CodeMachine-CLI)
- **Category:** workflow automation, cli agents
- **Best for:** terminal-native AI task execution and developer automation

---

#### [buildship](https://github.com/buildship-ai/buildship)
> **Description:** BuildShip is an open source automation platform centered on assembling backend workflows, APIs, and AI-powered actions with a low-friction builder. The repository messaging focuses on connecting services, defining logic, and deploying automations quickly, which makes it useful for teams bridging traditional automation with LLM features. Its primary language is TypeScript and the repository uses the MIT license, which is attractive for commercial experimentation. Among the projects in this list, BuildShip is one of the clearest choices for API-driven workflow automation that still keeps source code visible and customizable.

- **GitHub:** [github.com/buildship-ai/buildship](https://github.com/buildship-ai/buildship)
- **Stars:** 599 ⭐
- **Language:** TypeScript
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/buildship-ai/buildship)
- **Category:** workflow builder, backend automation
- **Best for:** API workflows, AI backends, and automation prototypes

---

#### [OpenFlux](https://github.com/EDEAI/OpenFlux)
> **Description:** OpenFlux is framed as an open AI workflow and automation environment, with repository positioning around chaining steps, services, and agents into repeatable flows. Its TypeScript codebase and MIT license make it approachable for teams that want a self-hosted starting point for AI-centric business or developer workflows. The project is smaller than the best-known orchestration stacks, but it is directly aligned with the list’s theme: open source automation built around AI. It is especially relevant when you want a modifiable codebase instead of a closed hosted workflow builder.

- **GitHub:** [github.com/EDEAI/OpenFlux](https://github.com/EDEAI/OpenFlux)
- **Stars:** 206 ⭐
- **Language:** TypeScript
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/EDEAI/OpenFlux)
- **Category:** workflow orchestration, self-hosted ai
- **Best for:** lightweight AI workflow orchestration in TypeScript stacks

---

#### [ai-agent-automation](https://github.com/vmDeshpande/ai-agent-automation)
> **Description:** ai-agent-automation is explicitly scoped to AI agent workflows and automation, which makes it a good fit for this repository’s core topic. The repo is Apache-2.0 licensed and primarily TypeScript-based, indicating a modern JavaScript ecosystem orientation. Its GitHub positioning suggests a focus on coordinating autonomous or semi-autonomous actions rather than offering a simple prompt wrapper. Teams exploring agent-driven process automation, especially with custom integrations, may find it a useful reference implementation or starting point for internal tooling and self-hosted experiments.

- **GitHub:** [github.com/vmDeshpande/ai-agent-automation](https://github.com/vmDeshpande/ai-agent-automation)
- **Stars:** 123 ⭐
- **Language:** TypeScript
- **License:** Apache-2.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/vmDeshpande/ai-agent-automation)
- **Category:** ai agents, workflow automation
- **Best for:** experimenting with custom agent pipelines and automated task flows

---

#### [harbor](https://github.com/av/harbor)
> **Description:** Harbor presents a self-hosted automation environment that appears geared toward integrating AI capabilities into local or controlled deployments. The repository is Apache-2.0 licensed, TypeScript-based, and has one of the stronger star counts among newer self-hosted AI automation projects in the supplied research set. Its value is less about no-code convenience and more about creating a programmable platform where automations, services, and AI features can live together. That makes it attractive for technical teams that care about deployment control and extension over turnkey hosted UX.

- **GitHub:** [github.com/av/harbor](https://github.com/av/harbor)
- **Stars:** 2547 ⭐
- **Language:** TypeScript
- **License:** Apache-2.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/av/harbor)
- **Category:** self-hosted, workflow platform
- **Best for:** self-hosted AI automation stacks with deployment control

---

#### [langmanus](https://github.com/Darwin-lfl/langmanus)
> **Description:** Langmanus is an MIT-licensed project positioned around AI agent execution and orchestration. While the research export did not include a primary language, the repository’s theme is clear: coordinate LLM-powered tasks in a structured way instead of relying on ad hoc scripts. It belongs in an awesome list like this because it represents the emerging class of open agent workflow projects that sit between a framework and a full application. If you want an inspectable agent automation codebase with active community interest, Langmanus is a reasonable candidate to evaluate.

- **GitHub:** [github.com/Darwin-lfl/langmanus](https://github.com/Darwin-lfl/langmanus)
- **Stars:** 1313 ⭐
- **Language:** Unknown
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/Darwin-lfl/langmanus)
- **Category:** agent orchestration, llm automation
- **Best for:** open agent workflow experiments and extensible task coordination

---

#### [allama](https://github.com/digitranslab/allama)
> **Description:** Allama is a Python project under AGPL-3.0 that shows up repeatedly in self-hosted AI automation searches, which suggests it is squarely aimed at open deployment scenarios rather than hosted SaaS. Its repository positioning indicates an AI automation layer for managing or orchestrating tasks locally, making it relevant for privacy-sensitive and homelab-style users. The AGPL license is important here: it supports open source use, but teams should review copyleft implications before embedding it in a commercial hosted service. It is best for operators who explicitly prefer community-governed, self-hostable tooling.

- **GitHub:** [github.com/digitranslab/allama](https://github.com/digitranslab/allama)
- **Stars:** 90 ⭐
- **Language:** Python
- **License:** AGPL-3.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/digitranslab/allama)
- **Category:** self-hosted ai, local automation
- **Best for:** privacy-first AI automation and homelab deployments

---

#### [OmniMind](https://github.com/Techiral/OmniMind)
> **Description:** OmniMind is a smaller Python project, but it is explicitly framed around AI workflow automation and has an MIT license that lowers adoption friction. In a market full of proprietary assistants, repositories like this are useful because they expose the actual mechanics of task sequencing, logic, and integrations. OmniMind is best viewed as an early-stage automation stack or reference build rather than a category leader. Still, for users who want a compact codebase to fork, understand, and adapt, it is easier to reason about than many heavier platforms.

- **GitHub:** [github.com/Techiral/OmniMind](https://github.com/Techiral/OmniMind)
- **Stars:** 36 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/Techiral/OmniMind)
- **Category:** automation stack, python agents
- **Best for:** forking a smaller AI automation starter project

---

#### [NeoMundi community node for n8n](https://github.com/neomundi-io/n8n-nodes-neomundi)
> **Description:** Checks model token usage locally inside n8n workflows and can optionally submit a measurement.

- **GitHub:** [github.com/neomundi-io/n8n-nodes-neomundi](https://github.com/neomundi-io/n8n-nodes-neomundi)
- **Stars:** 0 ⭐
- **Language:** TypeScript
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/neomundi-io/n8n-nodes-neomundi)
- **Category:** Workflow Automation and Agent Orchestration
- **Best for:** Checking local token usage in an automated workflow.

### MCP Servers, Tool Use, and Integration Layers

#### [apify-mcp-server](https://github.com/apify/apify-mcp-server)
> **Description:** Apify MCP Server exposes Apify’s scraping and automation ecosystem to AI assistants through the Model Context Protocol. The GitHub README highlights dynamic tool discovery, access to actors for web extraction, and compatibility with MCP clients such as Claude and VS Code. It is MIT licensed and primarily written in TypeScript, making it one of the strongest open integration projects for giving agents real operational capabilities. For teams that want an AI system to browse, scrape, and automate web tasks through a standardized protocol, this is a high-signal repository to evaluate.

- **GitHub:** [github.com/apify/apify-mcp-server](https://github.com/apify/apify-mcp-server)
- **Stars:** 981 ⭐
- **Language:** TypeScript
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/apify/apify-mcp-server)
- **Category:** mcp server, web automation
- **Best for:** giving AI agents broad web data extraction and automation tools

---

#### [connery-sdk](https://github.com/connery-io/connery-sdk)
> **Description:** Connery SDK is an Apache-2.0 TypeScript project built around connecting AI agents to actions and external tools in a structured way. Its repository messaging centers on turning integrations into reusable capabilities that an agent can call, which aligns directly with practical automation. It is not a full business workflow builder; instead, it is more of an enablement layer for action-driven agents. That distinction matters because teams choosing Connery are usually optimizing for developer-controlled integrations, typed interfaces, and portability across LLM applications.

- **GitHub:** [github.com/connery-io/connery-sdk](https://github.com/connery-io/connery-sdk)
- **Stars:** 296 ⭐
- **Language:** TypeScript
- **License:** Apache-2.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/connery-io/connery-sdk)
- **Category:** sdk, agent actions
- **Best for:** building reusable tool/action layers for AI agents

---

#### [mcp-server-excel](https://github.com/sbroenne/mcp-server-excel)
> **Description:** mcp-server-excel is a specialized MCP server that lets AI workflows operate on spreadsheet data through a structured protocol interface. The repository is MIT licensed and written primarily in C#, which makes it notable in a space dominated by JavaScript and Python. It belongs in this list because automation often breaks down at the point where agents need to read, edit, or reason over office documents; this project directly targets that gap. It is best for Excel-heavy operational teams that want local tool access instead of manual copy-paste between chat windows and spreadsheets.

- **GitHub:** [github.com/sbroenne/mcp-server-excel](https://github.com/sbroenne/mcp-server-excel)
- **Stars:** 96 ⭐
- **Language:** C#
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/sbroenne/mcp-server-excel)
- **Category:** mcp server, spreadsheet automation
- **Best for:** AI assistants that need structured Excel operations

---

#### [mcp-server-js](https://github.com/yepcode/mcp-server-js)
> **Description:** mcp-server-js is a lightweight JavaScript and TypeScript-oriented implementation for exposing tools over MCP. The repository’s appeal is its focus on simplicity: it gives developers a direct path to package internal functions, APIs, or scripts into agent-consumable tools. Licensed under MIT, it is a solid building block when you do not need an entire orchestration platform and instead want a small, hackable integration surface. This is especially useful for developers adding AI automation to an existing codebase one tool at a time.

- **GitHub:** [github.com/yepcode/mcp-server-js](https://github.com/yepcode/mcp-server-js)
- **Stars:** 42 ⭐
- **Language:** TypeScript
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/yepcode/mcp-server-js)
- **Category:** mcp server, javascript tooling
- **Best for:** wrapping internal scripts and APIs as MCP tools

---

#### [codebase-mcp](https://github.com/danyQe/codebase-mcp)
> **Description:** codebase-mcp is a Python project that brings source-code and repository context into MCP-style agent workflows. The Apache-2.0 license and narrow scope make it attractive for engineering teams that want AI automation tied to code understanding, navigation, or repository operations. Rather than acting as a general no-code platform, it targets the developer use case directly: give an AI agent structured access to codebase information so it can analyze, assist, and automate more effectively. It is best for internal tooling around coding assistants and engineering knowledge workflows.

- **GitHub:** [github.com/danyQe/codebase-mcp](https://github.com/danyQe/codebase-mcp)
- **Stars:** 37 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/danyQe/codebase-mcp)
- **Category:** mcp server, code intelligence
- **Best for:** code-aware agent workflows and repository context injection

---

#### [lyra-tool-discovery](https://github.com/nirholas/lyra-tool-discovery)
> **Description:** lyra-tool-discovery focuses on helping agent systems discover the right tools for the right task instead of hard-coding every capability up front. That matters for AI automation because the tool-selection problem becomes a bottleneck as workflows grow. The repo is MIT licensed and TypeScript-based, which makes it easy to integrate into JavaScript agent stacks. While smaller than the largest MCP projects, its specialization is useful: it addresses the operational layer between “many tools exist” and “the agent actually chooses one that fits.”

- **GitHub:** [github.com/nirholas/lyra-tool-discovery](https://github.com/nirholas/lyra-tool-discovery)
- **Stars:** 21 ⭐
- **Language:** TypeScript
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/nirholas/lyra-tool-discovery)
- **Category:** tool discovery, agent planning
- **Best for:** dynamic tool selection inside agent automation systems

---

#### [MCP-Context-Provider](https://github.com/doobidoo/MCP-Context-Provider)
> **Description:** MCP-Context-Provider is an Apache-2.0 TypeScript project aimed at giving models and agents better structured context through MCP. In practical automation terms, that means reducing prompt glue and exposing more stable external state to the agent runtime. It is a useful category member because effective automation depends not only on callable tools but also on clean context packaging. Teams working on custom assistants, copilots, or multi-step automations may prefer a focused utility like this over a larger orchestration platform when their main challenge is context access rather than workflow UX.

- **GitHub:** [github.com/doobidoo/MCP-Context-Provider](https://github.com/doobidoo/MCP-Context-Provider)
- **Stars:** 28 ⭐
- **Language:** TypeScript
- **License:** Apache-2.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/doobidoo/MCP-Context-Provider)
- **Category:** mcp utilities, context management
- **Best for:** feeding richer structured context into agent workflows

---

#### [Unified-MCP-Tool-Graph](https://github.com/pratikjadhav2726/Unified-MCP-Tool-Graph)
> **Description:** Unified-MCP-Tool-Graph explores the idea of representing tools and their relationships as a graph that an agent can traverse. That is a compelling fit for AI automation because many real workflows require chaining capabilities, deciding prerequisites, and selecting next actions under constraints. The repository is MIT licensed, Python-based, and still relatively small, but the concept is useful for builders interested in multi-tool coordination. It is best treated as an exploratory but relevant project in the MCP ecosystem rather than a mature enterprise platform.

- **GitHub:** [github.com/pratikjadhav2726/Unified-MCP-Tool-Graph](https://github.com/pratikjadhav2726/Unified-MCP-Tool-Graph)
- **Stars:** 27 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/pratikjadhav2726/Unified-MCP-Tool-Graph)
- **Category:** tool graph, multi-step agents
- **Best for:** research-oriented multi-tool agent routing and composition

---

#### [opnsense-mcp-server](https://github.com/Pixelworlds/opnsense-mcp-server)
> **Description:** opnsense-mcp-server connects AI assistants to OPNsense administrative surfaces through MCP, bringing infrastructure operations into the same tool-use model as application workflows. It is MIT licensed and primarily JavaScript, making it accessible to teams already working in Node-based automation stacks. This is a specialized project, but it demonstrates an important pattern for 2026: agents are increasingly useful when they can perform bounded, auditable actions against infrastructure systems. It is best for homelab, network, and operations environments where firewall or appliance context should be reachable from an AI automation layer.

- **GitHub:** [github.com/Pixelworlds/opnsense-mcp-server](https://github.com/Pixelworlds/opnsense-mcp-server)
- **Stars:** 31 ⭐
- **Language:** JavaScript
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/Pixelworlds/opnsense-mcp-server)
- **Category:** infrastructure automation, mcp server
- **Best for:** exposing OPNsense operations safely to AI assistants

---

### Engineering, Ops, and Developer Automation

#### [codescan](https://github.com/codescan-ai/codescan)
> **Description:** CodeScan is a Python project under MIT license that focuses on automated code analysis and engineering workflows with AI in the loop. It repeatedly appears in the supplied research under self-hosted and automation-oriented searches, which suggests it is closely tied to practical developer automation rather than generic chat UX. Repositories like this are useful when teams want AI to review, inspect, or reason about code at scale while keeping the implementation visible. CodeScan is best suited for code-quality pipelines, repository analysis, and internal developer tooling where automation needs to remain scriptable and auditable.

- **GitHub:** [github.com/codescan-ai/codescan](https://github.com/codescan-ai/codescan)
- **Stars:** 52 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/codescan-ai/codescan)
- **Category:** code analysis, developer tooling
- **Best for:** AI-assisted repository scanning and engineering workflows

---

#### [aidevops](https://github.com/marcusquinn/aidevops)
> **Description:** aidevops is a shell-heavy project that clearly targets the overlap between AI assistants and DevOps execution. The MIT license makes it easy to inspect and adapt, and its appearance in multiple search clusters reinforces its relevance for open infrastructure automation. Rather than packaging everything behind a GUI, it leans into scripts and operational workflows, which is often the right choice for teams already managing CI/CD, servers, and production systems. It is a practical fit when you want AI assistance in the loop but still prefer command-line control and infrastructure transparency.

- **GitHub:** [github.com/marcusquinn/aidevops](https://github.com/marcusquinn/aidevops)
- **Stars:** 68 ⭐
- **Language:** Shell
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/marcusquinn/aidevops)
- **Category:** devops automation, shell tooling
- **Best for:** scriptable AI workflows for ops and CI/CD

---

#### [reviewcerberus](https://github.com/Kirill89/reviewcerberus)
> **Description:** reviewcerberus is a smaller MIT-licensed Python repository focused on review automation. In the context of AI automation, that likely means codifying checks, assessments, or structured feedback loops that would otherwise stay manual. It earns a place here because software teams often get the highest ROI from automating repetitive review and gatekeeping steps before they attempt broader business process automation. If you want a narrower project that can be read end to end and extended for code review or quality-control scenarios, reviewcerberus is a useful candidate.

- **GitHub:** [github.com/Kirill89/reviewcerberus](https://github.com/Kirill89/reviewcerberus)
- **Stars:** 25 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/Kirill89/reviewcerberus)
- **Category:** review automation, code quality
- **Best for:** automating review-style checks in engineering pipelines

---

#### [ops0-cli](https://github.com/ops0-ai/ops0-cli)
> **Description:** ops0-cli is a Go-based operational assistant licensed under AGPL-3.0 and tailored to infrastructure or operations workflows. The command-line emphasis matters: this is the kind of repository you consider when AI automation needs to integrate with real runbooks, environments, and operator tooling rather than just produce text. Its copyleft license should be reviewed carefully, but the project is still relevant for teams prioritizing open deployment and direct systems interaction. It is best for operator-facing automation where auditability, local execution, and workflow scripting are more important than polished no-code UX.

- **GitHub:** [github.com/ops0-ai/ops0-cli](https://github.com/ops0-ai/ops0-cli)
- **Stars:** 63 ⭐
- **Language:** Go
- **License:** AGPL-3.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/ops0-ai/ops0-cli)
- **Category:** operations tooling, cli automation
- **Best for:** infrastructure runbooks and operator-centered AI execution

---

#### [watchtower](https://github.com/fzn0x/watchtower)
> **Description:** watchtower appears in the workflow automation search set as a Python automation tool with an MIT license. The name and positioning suggest monitoring or watch-driven actions, which are common building blocks in operational automation systems. It is not one of the largest repos in this list, but it fills a useful niche: event-oriented automation that can trigger AI-assisted responses or downstream tasks. Smaller focused repos like this are often easier to embed into existing internal systems than heavier platforms. It is best for alert-triggered or state-aware automation flows.

- **GitHub:** [github.com/fzn0x/watchtower](https://github.com/fzn0x/watchtower)
- **Stars:** 52 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/fzn0x/watchtower)
- **Category:** monitoring automation, event workflows
- **Best for:** trigger-based automations that react to system or workflow state

---

#### [qwen_cli_coder](https://github.com/dinoanderson/qwen_cli_coder)
> **Description:** qwen_cli_coder sits in the category of code-generation and coding-task automation from the terminal. It is Apache-2.0 licensed and primarily TypeScript, which makes it easy to inspect and extend in common developer environments. While not a complete workflow orchestration suite, it belongs in this list because coding assistance is increasingly an automation primitive: generate files, refactor code, apply routines, and integrate those actions into repeatable pipelines. It is best for developers who want an open coding agent CLI rather than relying on a proprietary IDE extension.

- **GitHub:** [github.com/dinoanderson/qwen_cli_coder](https://github.com/dinoanderson/qwen_cli_coder)
- **Stars:** 57 ⭐
- **Language:** TypeScript
- **License:** Apache-2.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/dinoanderson/qwen_cli_coder)
- **Category:** coding agents, cli automation
- **Best for:** open source code generation and coding-task automation

---

#### [HEC-Commander](https://github.com/gpt-cmdr/HEC-Commander)
> **Description:** HEC-Commander is an MIT-licensed project built around command execution and AI-guided task handling, with a notebook-oriented presentation in the research export. That makes it interesting as a bridge between experiment and production: it can help users understand how an autonomous or semi-autonomous command workflow is assembled before they repackage it into a service. Its smaller size means it is better suited for exploration and learning than for immediate enterprise rollout. Still, it is a legitimate open repository for command-centered AI automation.

- **GitHub:** [github.com/gpt-cmdr/HEC-Commander](https://github.com/gpt-cmdr/HEC-Commander)
- **Stars:** 128 ⭐
- **Language:** Jupyter Notebook
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/gpt-cmdr/HEC-Commander)
- **Category:** command automation, autonomous execution
- **Best for:** experimenting with command-driven AI automation patterns

---

### Content, Knowledge, and Vertical AI Automation

#### [xhs_ai_publisher](https://github.com/BetaStreetOmnis/xhs_ai_publisher)
> **Description:** xhs_ai_publisher is a high-star Python repository aimed at AI-assisted content publishing workflows, with a strong orientation toward social distribution. It is Apache-2.0 licensed, which lowers friction for teams adapting it to their own publishing or growth operations. This project is a good reminder that AI automation is not limited to engineering tasks; content pipelines, drafting, post formatting, and channel-specific publishing are also highly automatable. It is best for marketers, operators, and indie teams that want repeatable content workflows anchored in a visible codebase.

- **GitHub:** [github.com/BetaStreetOmnis/xhs_ai_publisher](https://github.com/BetaStreetOmnis/xhs_ai_publisher)
- **Stars:** 1902 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/BetaStreetOmnis/xhs_ai_publisher)
- **Category:** content automation, social publishing
- **Best for:** AI-assisted publishing pipelines and social content operations

---

#### [obsei](https://github.com/obsei/obsei)
> **Description:** Obsei is one of the more established Python projects in this list, licensed under Apache-2.0 and geared toward automation around text processing, analysis, and downstream actions. It is commonly used in workflows that collect feedback or content, analyze it with NLP or AI methods, and route the results into alerts or systems. That makes it a practical automation building block rather than just another model wrapper. For teams dealing with customer feedback, social listening, moderation, or text-heavy operational streams, Obsei remains a useful open source option.

- **GitHub:** [github.com/obsei/obsei](https://github.com/obsei/obsei)
- **Stars:** 1385 ⭐
- **Language:** Python
- **License:** Apache-2.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/obsei/obsei)
- **Category:** text automation, analytics workflows
- **Best for:** automating classification and action pipelines over text streams

---

#### [Blender-MCP-Server](https://github.com/poly-mcp/Blender-MCP-Server)
> **Description:** Blender-MCP-Server brings MCP-based tool access to Blender, which opens an interesting vertical: AI automation for 3D content workflows. It is MIT licensed and Python-based, aligning well with both Blender scripting and agent tool integrations. This is not a general-purpose workflow platform, but that is precisely why it is useful in an awesome list: it proves that open source AI automation is moving into specialized domains where agents can act on real software environments. It is best for teams experimenting with AI-assisted asset generation, scene manipulation, or creative pipeline automation.

- **GitHub:** [github.com/poly-mcp/Blender-MCP-Server](https://github.com/poly-mcp/Blender-MCP-Server)
- **Stars:** 31 ⭐
- **Language:** Python
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/poly-mcp/Blender-MCP-Server)
- **Category:** creative automation, mcp server
- **Best for:** connecting AI assistants to Blender and 3D workflows

---

#### [slackcli](https://github.com/shaharia-lab/slackcli)
> **Description:** slackcli is a TypeScript project under MIT license that centers on Slack automation through a command-line interface. In AI automation terms, that makes it a strong integration endpoint: agents can prepare summaries, trigger workflows, or send operational updates into team communication channels. It is smaller than the largest workflow stacks, but it fills an important real-world need because many automations become useful only when they can post, notify, or interact in Slack. It is best for developers who want a simple open source bridge between AI workflows and chat-based team operations.

- **GitHub:** [github.com/shaharia-lab/slackcli](https://github.com/shaharia-lab/slackcli)
- **Stars:** 40 ⭐
- **Language:** TypeScript
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/shaharia-lab/slackcli)
- **Category:** chatops, slack automation
- **Best for:** integrating AI workflows with Slack-based team operations

---

#### [obsidian-gemini-helper](https://github.com/takeshy/obsidian-gemini-helper)
> **Description:** obsidian-gemini-helper is a practical example of AI automation inside knowledge-management workflows. The MIT-licensed TypeScript repository is targeted at Obsidian users who want AI assistance embedded in note-taking, summarization, and related content tasks. It fits this awesome list because knowledge work is a major automation surface in 2026, and open plugins let users inspect exactly how prompts, file access, and actions are wired. It is best for personal knowledge management, research workflows, and lightweight content generation in local-first note systems.

- **GitHub:** [github.com/takeshy/obsidian-gemini-helper](https://github.com/takeshy/obsidian-gemini-helper)
- **Stars:** 78 ⭐
- **Language:** TypeScript
- **License:** MIT
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/takeshy/obsidian-gemini-helper)
- **Category:** knowledge automation, note-taking
- **Best for:** AI-assisted research and note workflows in Obsidian

---

#### [AgentCrew](https://github.com/qingni/AgentCrew)
> **Description:** AgentCrew is an Apache-2.0 Swift project that stands out by targeting Apple-platform workflows with a collaborative agent framing. Its presence in workflow-automation searches indicates that it is more than a simple UI wrapper; the repository is oriented toward coordinating AI-driven actions or structured task handling. The fact that it is written in Swift also broadens the list beyond the usual Python and TypeScript monoculture. It is best for developers exploring native Apple integrations, desktop workflows, or Swift-first experiments in multi-agent automation.

- **GitHub:** [github.com/qingni/AgentCrew](https://github.com/qingni/AgentCrew)
- **Stars:** 49 ⭐
- **Language:** Swift
- **License:** Apache-2.0
- **Last Commit:** ![GitHub last commit](https://img.shields.io/github/last-commit/qingni/AgentCrew)
- **Category:** native apps, multi-agent workflows
- **Best for:** Swift-first AI automation and native Apple workflow experiments

---

### Thin Categories and Current Gaps

The supplied research dataset also surfaced some categories with fewer than five strong public GitHub candidates. Rather than padding the list with weak matches, these are documented as gaps:

- **Database-centric AI automation:** only one clear match surfaced in the provided research export, and it overlaps with [buildship](https://github.com/buildship-ai/buildship) already listed above.
- **Installer-only or docs-only repos:** projects like `n8n-install` or `n8n-docs` appeared in search results, but they are not product repositories for open source AI automation tools themselves, so they were excluded.
- **Automation-adjacent awesome lists:** repositories such as `awesome-ai-tools` and `awesome-claude-skills` are directories of resources, not the tools being compared here.

## FAQ

### What are the best open source AI automation tools for self-hosting in 2026?
Projects like `harbor`, `OpenFlux`, `allama`, `buildship`, and `ai-agent-automation` are among the clearer self-hostable options in this list. The right choice depends on whether you want a workflow builder, a code-first stack, or a local operations-focused tool.

### Which open source AI automation tools are best for MCP and agent tool use?
If you need MCP support or tool exposure for AI assistants, start with `apify-mcp-server`, `connery-sdk`, `mcp-server-js`, `mcp-server-excel`, and `codebase-mcp`. These are more integration-oriented than end-user workflow platforms.

### Are there open source alternatives to proprietary AI workflow automation SaaS?
Yes. This list intentionally avoids proprietary SaaS tools and only includes public GitHub repositories. `buildship`, `OpenFlux`, `harbor`, and `langmanus` are examples of code-visible alternatives for teams that want more control.

### Which GitHub repositories here are most relevant for developer automation?
For engineering teams, `codescan`, `aidevops`, `ops0-cli`, `qwen_cli_coder`, and `reviewcerberus` are the strongest fits. They align with code analysis, DevOps execution, command automation, and review workflows.

### How do I evaluate an open source AI automation tool before adopting it?
Check the license, last commit activity, issue responsiveness, documentation depth, and whether the repo’s architecture matches your environment. For this reason, each entry includes stars, language, license, and a live last-commit badge.

### Why are some popular AI projects missing from this awesome list?
Because this repository is intentionally narrow. If a project did not resolve to a public GitHub repository, looked like a docs-only repo, or was not clearly an AI automation tool, it was excluded.

### What if a category has very few open source GitHub repos?
That is useful market information. This README documents thin categories honestly instead of filling them with marginal or off-topic repositories.

## GitHub Search Queries Used

The following search patterns were used in the supplied research export:

```bash
gh search repos "open source ai automation tools stars:>20"
gh search repos "self-hosted ai automation tools stars:>20"
gh search repos "free ai automation tools github stars:>20"
gh search repos "ai automation tools MIT license stars:>20"
gh search repos "ai automation tools API stars:>20"
gh search repos "ai automation tools database stars:>20"
gh search repos "ai automation tools alternative stars:>20"
gh search repos "ai automation tools workflow automation stars:>20"
```

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request.

Minimum submission rules:

- Every submission must include a public `github.com` repository URL.
- No proprietary SaaS listings.
- Include stars, primary language, detected license, and a short explanation of why the repo is an AI automation tool.
- If a repo is docs-only, install-only, archived, or not clearly relevant, expect it to be rejected.

## License

This repository is released under the MIT License. See [LICENSE](./LICENSE).
