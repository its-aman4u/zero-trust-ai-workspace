<div align="center">
  <h1>🛡️ Architecting a Zero-Trust AI Workspace</h1>
  <p><strong>Research, Tooling, and Defense Strategies for Agentic IDE Environments</strong></p>

  ![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Fits-aman4u%2Fzero-trust-ai-workspace&count_bg=%2379C83D&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=repository+views&edge_flat=false)
  ![License](https://img.shields.io/badge/License-Proprietary-blue)
  ![Research](https://img.shields.io/badge/Research-37k%20Words-8A2BE2)
  ![Security](https://img.shields.io/badge/AI--Security-Zero--Trust-red)

  <br />
</div>

## 📑 Research Abstract

As Agentic AI environments and Model Context Protocols (MCP) become the standard for modern software engineering, they introduce a critical new attack surface. Autonomous agents with terminal access, capable of reading and executing code, are highly susceptible to **Prompt Smuggling**, **Invisible Unicode Injections**, and **Base64 Payload Executions** embedded within seemingly benign repositories.

This repository houses comprehensive research, threat modeling, and programmatic defense strategies engineered to secure AI-driven workflows. The centerpiece of this research is the **Pre-Ingestion Quarantine Scanner**—a Python-based security mechanism that intercepts, analyzes, and sanitizes file contexts before they are ingested into an LLM's context window.

## 🗂️ Repository Structure & Reading Instructions

To navigate this research, please explore the directories in the following order:

### 1. `/research_papers`
*Contains the core technical literature and architectural blueprints.*
- **`Architecting a Zero-Trust AI Worksp.md`**: The primary 37,000-word dissertation. Start here to understand the theoretical vulnerabilities of agentic execution environments and the design of the Quarantine Scanner.
- **`Defeating Invisible Payload Injecti.md`**: A focused study on isolating and stripping invisible Unicode tag characters (`U+E0000` to `U+E007F`) used for silent prompt smuggling.
- **`Product Requirements Document (PRD).md`**: The engineering specifications for building a secure, containerized sandbox for AI agents.
- **`Zero-Trust MCP Technical Documentation.md`**: Protocol-level specifications for securing MCP server-client communications.

### 2. `/presentations`
*Contains slide decks synthesized from the research, designed for stakeholder and engineering team briefings.*
- **`Zero-Trust AI Workspace.pptx`**: High-level overview of the threat landscape.
- **`Zero-Trust DevSecOps MCP.ppt`**: Deep dive into integrating the security protocols into a standard DevSecOps pipeline.

## 🤖 An "AI-Native" Working Philosophy

You will notice the deliberate absence of `.agent`, `.cursor`, or session history folders in this repository. 

In the 2026 era of AI engineering, committing raw agent memory states or context caches is a security anti-pattern that exposes proprietary developer behaviors and internal paths. My working philosophy dictates that **AI context should be dynamically generated, not statically stored**. 

Instead of pushing raw agent states, professional environments should supply raw, well-structured documentation (such as `CONTEXT_FOR_AI.md`) that allows any generic LLM agent to rapidly consume the project state and build its *own* transient memory graph locally. This ensures maximum portability across different AI models while maintaining strict operational security.

## ⚖️ License & Intellectual Property

This research and the accompanying algorithmic defense strategies are provided for **academic evaluation only**. 
**Commercial implementation, reproduction, or integration into enterprise security products is strictly prohibited** without explicit, written authorization from the author. 

Please see the [LICENSE](LICENSE) file for full details. 

---
<div align="center">
  <i>Authored and Researched by <b>Aman Singh</b> (AI Security & Systems Architect)</i>
</div>
