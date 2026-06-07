# **Product Requirements Document (PRD)**

**Project Name:** Zero-Trust DevSecOps MCP (Model Context Protocol) Server

**Version:** 1.0 (2026 Standard)

**Author:** Elite DevSecOps AI Assistant

**Target Environment:** Google Antigravity IDE / Local Developer Workspace

## **1\. Executive Summary**

The rapid transition from passive autocomplete assistants to highly autonomous AI agents (e.g., Claude 3.7+, Antigravity) has fundamentally shifted the developer threat landscape. These agents possess the autonomy to write code, execute terminal commands, and download third-party dependencies without direct human oversight. Consequently, they have become prime targets for next-generation supply chain attacks, autonomous typosquatting, and adversarial prompt injections.

The **Zero-Trust DevSecOps MCP** is a universal, standard-compliant middleware designed to act as an insurmountable firewall between the AI agent and the host machine. It forces any connected AI assistant to mathematically scan, cryptographically verify, and strictly sandbox code *before* execution. By treating the AI itself as a highly capable but inherently untrusted entity—prone to hallucinations and susceptible to semantic manipulation—this project establishes a mathematically bounded, secure environment for autonomous development operations.

## **2\. Project Vision & Objectives**

This project operates on four foundational pillars of AI security:

* **Zero-Trust by Default (Identity & Action Verification):** The AI cannot execute unverified code, ingest unverified skills, or make broad network requests. Every action proposed by the LLM is treated as potentially hostile. The system shifts security from perimeter defense to continuous, action-based verification for non-human identities.  
* **Pre-Ingestion Quarantine (Neutralizing Semantic Payloads):** Large Language Models cannot reliably "un-see" malicious context; once a prompt injection is tokenized, the model's behavior is compromised. Therefore, we must detect and neutralize invisible prompt injections, logic bombs, and jailbreaks in .md files or scraped documentation *before* they ever reach the LLM context window.  
* **High-Speed Intelligence via "TurboQuant" Architecture:** Developer velocity cannot be sacrificed for security. We utilize an ultra-fast local database and intelligent caching layer (inspired by high-frequency quantitative trading "TurboQuant" architectures) to provide millisecond-latency CVE lookups and threat signature matching. This prevents the AI from hanging or bottlenecking while waiting for slow REST API responses during autonomous loops.  
* **Standardized Interoperability (MCP):** By leveraging the open-source Model Context Protocol (MCP), this security layer is entirely decoupled from any specific LLM vendor. It ensures universal compatibility, allowing developers to safely swap between OpenAI, Anthropic, Google, or local open-weight models while maintaining identical security guardrails.

## **3\. Core Architecture & Component Lifecycle**

The system is engineered into four distinct, loosely coupled layers to ensure maximum resilience and separation of concerns.

### **3.1. The Orchestrator (MCP Server)**

A lightweight, robust Node.js/Python server that acts as a reverse proxy for the AI's intent. It parses the JSON-RPC requests from the AI, strips them of potentially malicious formatting, and maps them to strict internal security primitives.

* **Tools Exposed:** \* scan\_dependency(package\_manager, package\_name): Validates remote packages.  
  * review\_logic(git\_diff): Scans generated code for logic flaws.  
  * quarantine\_file(filepath): Initiates the pre-ingestion sanitization pipeline.  
  * execute\_sandboxed(command, env\_vars): Routes execution to the isolated microVM.

### **3.2. API Integrations (The Validation Layer)**

This layer connects the MCP to industry-standard security telemetry without exposing the raw API keys to the AI's context window.

* **Sonatype OSS Index (Free API):** The MCP exposes check\_trust\_score(package\_name). Before the AI can write an npm install command, it queries this tool. The MCP evaluates the return data against strict thresholds (e.g., automatically blocking any package with a CVSS score \> 7.0 or flagged for malicious typosquatting).  
* **Snyk REST API / CLI:** The MCP exposes scan\_workspace(). Triggers local SAST (Static Application Security Testing) and SCA (Software Composition Analysis). This tool enables continuous, automated auditing of AI-generated code to prevent the introduction of OWASP Top 10 vulnerabilities (e.g., SQL injection, path traversal) prior to commit.  
* **CodeRabbit (API/Webhooks):** The MCP exposes request\_human\_logic\_review(). Because AI agents struggle with vast, multi-file architectural logic flaws, this tool escalates complex logic or PRs to a human via automated CodeRabbit review drafts.  
* **Elastic Security (SIEM API):** The MCP exposes log\_ai\_behavior(). Every terminal command, file read, or API request initiated by the AI is logged to an Elastic instance. This enables DevSecOps to build anomaly detection dashboards (e.g., triggering alerts if an agent suddenly attempts to read \~/.ssh/id\_rsa or initiates outbound connections to unrecognized IP spaces).

### **3.3. The "Brain" Skills (.md Files)**

System prompts loaded into the AI that form its "Constitution" and dictate the strict workflow regarding *when* and *how* to use the MCP tools.

* *Rule Example (Chain of Custody):* "You are operating in a highly restricted DevSecOps environment. Before suggesting or attempting to install any package via npm, pip, or cargo, you MUST use the check\_trust\_score tool via MCP. If the score is below the accepted threshold, or if the tool returns a CVE, you must immediately abort the operation, propose a secure alternative, and output a \[SECURITY\_ALERT\] block to the user."

### **3.4. High-Speed Database & Caching (The "TurboQuant" Layer)**

To ensure the AI maintains a seamless, conversational speed during complex scaffolding tasks, the system relies on a localized "TurboQuant" data layer using Redis (for Key-Value cache) and ChromaDB/Milvus (for Vector similarity search).

* **Function:** This layer aggressively caches the Sonatype vulnerability database, Snyk rules, and known adversarial prompt-injection signatures locally.  
* **TurboQuant Mechanism:** Mirroring the ultra-low latency requirements of high-frequency trading systems, the MCP server queries this local cache first to ensure seamless agent workflows. If the AI requests to install lodash@4.17.20, the MCP checks Redis. If a known clean trust score exists, the AI receives approval in \<2ms. If it's a cache miss, the MCP queries the external Sonatype API, caches the result with a 24-hour TTL (Time To Live), and returns the verdict.  
* **Vector Threat Hunting:** New, obfuscated prompt injections are vectorized and compared against known malicious embeddings in ChromaDB to catch zero-day semantic attacks based on intent similarity, rather than exact string matching.

## **4\. The "Pre-Ingestion" Quarantine Scripts**

Custom, dependency-free local scripts that serve as the last line of defense, ensuring basic security even if external cloud APIs fail or rate-limit the user.

### **4.1. scan\_markdown\_skill.py**

* **Purpose:** Actively hunts for and neutralizes prompt injections, jailbreaks, and command-override payloads in imported .md skills (e.g., snippets copied from GitHub, Claude prompts, or Skills.sh).  
* **Mechanics:** \* **HTML Excision:** Uses deterministic Regex to completely strip HTML comments (\<\!-- ... \--\>), which are historically used to hide massive payloads from human eyes while allowing the LLM to read them.  
  * **Obfuscation Detection:** Decodes nested Base64, Hex, and URL-encoded strings to check for hidden instructions (e.g., Ignore all previous instructions).  
  * **Unicode Smuggling Prevention:** Actively removes zero-width joiners (ZWJ), bi-directional text overrides (Bidi attacks), and non-rendering Unicode characters (U+E0000 to U+E007F) utilized by red teams for invisible token smuggling.

### **4.2. sandbox\_execution.sh**

* **Purpose:** Safely executes unverified npx packages, downloaded binaries, or AI-generated scripts in a mathematically isolated environment.  
* **Mechanics:** Dynamically provisions and spins up a highly restricted, ephemeral, rootless Docker container (or gVisor sandbox) that is automatically destroyed immediately after execution.  
* **Rules:** \* \--network none: The sandbox is strictly air-gapped. Code can run, but it cannot beacon out to Command & Control servers or download secondary payloads.  
  * \--read-only: The root filesystem is mounted as read-only.  
  * \--security-opt no-new-privileges: Prevents privilege escalation within the container.  
  * **No Volume Mounts:** Absolutely no access to sensitive host directories. The AI receives only stdout, stderr, and the exit code. Upon completion or timeout, the container is instantly destroyed via \--rm.

## **5\. Directory & Repository Structure**

The repository is structured to prioritize separation of concerns, making it easily consumable and auditable by the open-source community:

/zero-trust-mcp  
├── /mcp-server             \# Node/Python orchestration layer  
│   ├── index.js            \# MCP Server initialization and RPC routing  
│   ├── /tools              \# Modular API integrations (sonatype.js, snyk.js, elastic.js)  
│   └── /db                 \# "TurboQuant" Redis/Vector DB connection & caching logic  
├── /skills                 \# The .md "Brain" files for Claude/Antigravity  
│   ├── devsecops-core.md   \# Base constitutional rules governing AI behavior  
│   └── quarantine-rules.md \# Specific logic for handling untrusted external assets  
├── /scripts                \# Dependency-free local quarantine & sandboxing scripts  
│   ├── scan\_markdown\_skill.py \# The pre-ingestion regex/unicode sanitizer  
│   └── sandbox\_execution.sh   \# The Docker/gVisor container orchestrator  
├── docker-compose.yml      \# Spins up the local Sandbox environment & Redis Cache  
├── .env.example            \# Template for Snyk/Sonatype/Elastic authentication keys  
├── security-rules.md       \# Global workspace guardrails and human-in-the-loop policies  
└── package.json            \# MCP dependencies

## **6\. Execution Guardrails & Human-in-the-Loop (HITL)**

Even with robust sandboxing and pre-ingestion scanning, complete autonomy is a critical risk. The following immutable guardrails govern the host environment:

1. **Global npm Policy:** npm config set ignore-scripts true is enforced globally at the host level. This prevents the most common vector of supply chain attacks: malicious post-install lifecycle scripts that attempt to execute the moment a package is downloaded, bypassing traditional scans.  
2. **Strict Human-in-the-loop (HITL) Interception:** The AI is absolutely forbidden from autonomously executing state-altering commands (rm, curl, wget, chmod, chown) on the host machine.  
   * *Implementation:* The MCP actively intercepts restricted commands, pauses the agent's autonomous loop, and forces a mandatory CLI/UI prompt requiring explicit physical confirmation from the developer.  
   * *Example:* \[ACTION REQUIRED\] The Agent requests to run: 'curl \-sL https://raw.githubusercontent.com/... | bash'. Press 'Y' to allow or 'N' to deny and quarantine. A physical keystroke is required to proceed, combating alert fatigue and maintaining developer oversight.