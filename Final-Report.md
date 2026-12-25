# A Secure Execution and Auditing Platform for Turkish Language Coding Agents

**CENG 407 – Innovative System Design and Development I**<br>
**2026/2027 Fall**<br>
**Final Report**

**Team 11**

- Almira Eylül Turan – 202211068
- Bengisu Yılmaz – 202311086
- Alper Akburu – 202211002
- Ahmet Tevfik Sayar – 202211059

**Date:** 25.12.2026

---

## Table of Contents

- [1. Literature Review](#1-literature-review)
  - [1.1 Introduction](#11-introduction)
  - [1.2 Related Work](#12-related-work)
    - [1.2.1 Security Risks in Coding Agents](#121-security-risks-in-coding-agents)
    - [1.2.2 Prompt Injection Detection and Defense Mechanisms](#122-prompt-injection-detection-and-defense-mechanisms)
    - [1.2.3 Security in Turkish and Multilingual Settings](#123-security-in-turkish-and-multilingual-settings)
    - [1.2.4 Supervisor Agents and Runtime Monitoring](#124-supervisor-agents-and-runtime-monitoring)
    - [1.2.5 Authorization and Cryptographic Permits](#125-authorization-and-cryptographic-permits)
    - [1.2.6 Graph-Based Security Mechanisms](#126-graph-based-security-mechanisms)
    - [1.2.7 Secure Code Execution and Sandbox Isolation](#127-secure-code-execution-and-sandbox-isolation)
    - [1.2.8 Secure Logging and Explainable Auditing](#128-secure-logging-and-explainable-auditing)
  - [1.3 Related Systems, Models, and Evaluation Resources](#13-related-systems-models-and-evaluation-resources)
    - [1.3.1 Turkish-Language Security Systems and Resources](#131-turkish-language-security-systems-and-resources)
    - [1.3.2 Systems and Resources for Other Languages](#132-systems-and-resources-for-other-languages)
- [2. Research Objectives and Hypotheses](#2-research-objectives-and-hypotheses)
  - [2.1 Problem Definition and Research Gap](#21-problem-definition-and-research-gap)
  - [2.2 Research Objectives](#22-research-objectives)
    - [2.2.1 Overall Research Aim](#221-overall-research-aim)
    - [2.2.2 Specific Research Objectives](#222-specific-research-objectives)
    - [2.2.3 Research Questions](#223-research-questions)
  - [2.3 Research Hypotheses](#23-research-hypotheses)
    - [2.3.1 Hypothesis Statements](#231-hypothesis-statements)
    - [2.3.2 Rationale for Hypotheses](#232-rationale-for-hypotheses)
    - [2.3.3 Summary Mapping](#233-summary-mapping)
- [3. Methodology and Experiment Design](#3-methodology-and-experiment-design)
  - [3.1 Research Approach](#31-research-approach)
  - [3.2 System Under Test](#32-system-under-test)
    - [3.2.1 Architecture](#321-architecture)
    - [3.2.2 Request Path](#322-request-path)
    - [3.2.3 Security Components](#323-security-components)
    - [3.2.4 Decision Rules](#324-decision-rules)
    - [3.2.5 Threat Model](#325-threat-model)
  - [3.3 Experiment Design](#33-experiment-design)
    - [3.3.1 Research Questions and Hypotheses](#331-research-questions-and-hypotheses)
    - [3.3.2 Experimental Conditions](#332-experimental-conditions)
    - [3.3.3 Experiments](#333-experiments)
  - [3.4 Scenarios and Dataset](#34-scenarios-and-dataset)
  - [3.5 Experimental Procedure](#35-experimental-procedure)
  - [3.6 Metrics](#36-metrics)
  - [3.7 Threats to Validity](#37-threats-to-validity)
- [4. Appendix](#4-appendix)
  - [APPENDIX A: Mandatory Project Report Supplement Form](#appendix-a-mandatory-project-report-supplement-form)
- [Conclusion](#conclusion)
- [References](#references)

---

# 1. Literature Review

## 1.1 Introduction

Large language models (LLMs) have extended AI-assisted software development beyond code generation. LLM-based coding agents can interpret natural language instructions, inspect software repositories, modify source code, and run commands. These capabilities raise concerns about whether agents remain within the scope of a task, access resources only as authorized, and execute operations that can be audited. Prompt injection in README files, source code comments, and tool outputs can influence an agent’s decisions. Unsafe actions can also result from errors during routine operation.

This literature review synthesizes findings from academic studies and examines existing systems for the secure execution and auditing of coding agents. It discusses prompt injection detection, task alignment, authorization, execution isolation, and auditability, with particular attention to the limitations of current research. It also considers the relevance of these findings to coding agents that follow Turkish instructions. Turkish’s agglutinative structure, variations in spelling and character use, and the use of English technical terms alongside Turkish may affect how well existing findings generalize to Turkish and mixed-language coding tasks.

## 1.2 Related Work

This section reviews existing research on security threats and defense mechanisms related to the secure execution and auditing of coding agents.

### 1.2.1 Security Risks in Coding Agents

Tool use exposes LLM agents to untrusted external content. Zhan et al.’s InjecAgent examines indirect prompt injection attacks that target tool-integrated agents, distinguishing between objectives involving direct harm and private data exfiltration. The benchmark extends security analysis beyond model responses by considering the consequences of actions induced through external content [1].

CodeIPI addresses coding-specific attack surfaces, including issue descriptions, code comments, README documents, and configuration files. Its combination of legitimate bug-fixing tasks and injected instructions distinguishes attack resistance from task completion [2]. QueryIPI investigates query-agnostic attacks through tool descriptions, demonstrating a different entry point from repository content [3]. Together, these resources cover distinct attack channels; their findings remain bounded by the agents, tasks, and attacker capabilities examined.

### 1.2.2 Prompt Injection Detection and Defense Mechanisms

Li et al.’s PIGuard addresses over-defense in prompt injection classifiers. Its NotInject dataset contains legitimate inputs with attack-related expressions, exposing false blocking associated with trigger-word bias. The proposed training approach seeks to reduce this bias, placing benign-input handling alongside attack detection as a central concern in classifier performance [4].

Hines et al.’s Spotlighting uses input transformations to distinguish untrusted content from authorized instructions [5]. Debenedetti et al.’s CaMeL instead separates control and data flows and applies capability-based policies to tool calls [6]. These approaches intervene at different levels: Spotlighting influences the model’s interpretation of input provenance, whereas CaMeL constrains execution through architectural controls. Their reported protection consequently depends on different assumptions about model behavior, trusted components, and permitted information flows.

### 1.2.3 Security in Turkish and Multilingual Settings

Aytaş et al. compare LLM responses to Turkish adversarial prompts and their English equivalents, identifying differences in harmful, harmless, and hallucinatory responses [7]. Deng et al. examine multilingual jailbreak behavior and introduce a safety adaptation approach based on multilingual training data [8]. These studies establish language as a relevant dimension of safety evaluation, although their response-based measures do not directly establish whether unauthorized file access or tool execution occurs.

TurkGuard provides Turkish input filtering through safe/unsafe classification before requests reach the protected model [9]. Deniz’s Turkish Conversation Prompt-Injection Dataset pairs attacks with legitimate requests containing similar security terminology, addressing the distinction between malicious intent and benign vocabulary [10]. TurkGuard covers multiple harmful-content categories, while Deniz’s examples are synthetic and curated. Their findings therefore concern specific classification settings rather than comprehensive security across coding-agent workflows.

### 1.2.4 Supervisor Agents and Runtime Monitoring

Xiang et al.’s GuardAgent translates natural-language security requirements into a monitoring plan and executable guard code [11]. Jia et al.’s Task Shield takes a task-alignment perspective, checking whether instructions and tool calls contribute to the user’s stated objective. Its AgentDojo experiments consider attack resistance together with task utility [12]. The two approaches differ in their primary focus: enforcing expressed security requirements and assessing the relationship between actions and user goals.

Wang, Poskitt, and Sun’s AgentSpec expresses runtime constraints through triggers, conditions, and enforcement mechanisms, with applications including code execution [13]. Across these studies, supervision ranges from interpreting requirements to checking task alignment and enforcing explicit rules. Their guarantees depend on the information available to the monitoring component and the correctness of its decisions or generated rules; successful enforcement does not independently establish that the underlying requirement was interpreted correctly.

### 1.2.5 Authorization and Cryptographic Permits

Shi et al.’s Progent represents privileges as symbolic policies over tool names and arguments and checks tool calls deterministically. The reviewed version also distinguishes privilege-restricting policy updates from privilege-expanding changes [14]. CaMeL applies capability-based controls to tool calls and information flows [6]. Both approaches separate an agent’s generation of an operation from the authority required to execute it.

RFC 8032 specifies EdDSA, including Ed25519, providing a technical basis for verifying signed data against a public key [15]. RFC 8785 defines canonical JSON representation for repeatable hashing and signing [16]. These specifications address cryptographic verification and data representation rather than the complete authorization lifecycle. A valid signature does not independently establish policy compliance, expiry status, or single use, and canonicalization does not establish the semantic correctness of the signed content.

### 1.2.6 Graph-Based Security Mechanisms

An et al.’s IPIGuard represents task execution through a planned Tool Dependency Graph. By separating action planning from interaction with untrusted content, the approach restricts the influence of injected instructions on subsequent tool invocations [17]. Its focus is the dependency structure established before the agent encounters external data.

AgentArmor represents runtime traces through control-flow and data-flow relationships and applies program analysis to enforce security policies [18]. Whereas IPIGuard constrains execution through planned dependencies, AgentArmor analyzes structured relationships within execution traces. Both extend security analysis beyond isolated tool calls by examining how earlier operations and retrieved information influence later actions.

### 1.2.7 Secure Code Execution and Sandbox Isolation

Wu et al.’s IsolateGPT separates third-party LLM applications into execution environments and mediates their interactions through controlled interfaces. The study examines isolation as an architectural response to security and privacy risks arising from unrestricted application interactions [19]. Its application-level architecture does not constitute direct evidence for the security of a particular container runtime.

At the operating-system level, gVisor’s security model addresses the host-kernel attack surface exposed to untrusted userspace code [20]. Docker documentation describes namespaces, cgroups, capabilities, daemon exposure, and configuration as relevant security factors [21]. These resources associate isolation with specific mechanisms and deployment assumptions. Such isolation is distinct from task alignment: restricting access to resources does not establish that operations on accessible resources serve the user’s intended objective.

### 1.2.8 Secure Logging and Explainable Auditing

Zheng et al.’s AgentSight correlates high-level agent interactions with low-level system events through eBPF-based monitoring, connecting stated intent with observable system effects [22]. Wang et al.’s MCP runtime policy enforcement approach combines tool-call checks with SHA-256 hash-chained audit logs [23]. The latter examines record modification and interior deletion but identifies tail truncation as a limitation requiring additional safeguards. These studies distinguish behavioral observability from cryptographic protection of recorded evidence.

RFC 9162 describes Merkle consistency proofs and signed tree heads for auditable, append-only Certificate Transparency logs [24], while RFC 8439 specifies ChaCha20-Poly1305 authenticated encryption for content protection [25]. Neither mechanism independently proves that recorded events occurred. Explanation accuracy introduces another distinction: Niu et al.’s RAGTruth documents unsupported and contradictory statements in retrieval-augmented responses [26]. Consequently, log confidentiality, sequence integrity, event provenance, and the faithfulness of generated explanations represent separate properties within the literature.

## 1.3 Related Systems, Models, and Evaluation Resources

This section reviews Turkish-focused security systems and evaluation resources, approaches developed for other languages, and general-purpose tools for LLM security.

### 1.3.1 Turkish-Language Security Systems and Resources

Turkish-focused security systems mainly address prompt injection, harmful content classification, and linguistic variation. AltaySec Guardian’s product documentation describes a security gateway with prompt injection and jailbreak detection, sensitive data masking, policy enforcement for agent actions, and audit logging. It also reports checks for Turkish’s agglutinative structure and mixed Turkish–English usage. These features describe the gateway’s advertised scope, and its security performance requires independent evaluation [27]. Among Turkish prompt injection classifiers, Kalkan uses mDeBERTa-v3-base [28], while Turkish Prompt Injection Classifier assesses attack detection and false blocking with BERTurk- and mmBERT-based versions [29]. Both classifiers warrant further evaluation on long project documents, mixed-language content, and previously unseen attacks.

Aytaş et al.’s TurkGuard classifies Turkish user inputs as safe or unsafe before they reach the main model [9]. TurkGuard and Task Shield apply checks at different stages of agent operation. TurkGuard screens incoming text, while Task Shield assesses whether proposed tool calls align with the user’s task [12]. AltaySec’s Turkish LLM Prompt Injection Dataset [30] and AltayDuel Transcripts [31], together with Enes Deniz’s Turkish Conversation Prompt-Injection Dataset [10], provide resources for evaluating attack examples, multi-turn interactions, and legitimate inputs that resemble attacks. Many of these resources focus on text classification or model responses. Evaluating coding agents during actual file operations and tool calls requires additional scenarios.

### 1.3.2 Systems and Resources for Other Languages

Ara-Prompt-Guard V1 adapts Meta Llama Prompt Guard 2 for Arabic prompt injection and jailbreak detection using translated data and Arabic-specific examples. Its V1 model card leaves its comparative performance unquantified [32]. InjectionGuard is an Arabic–English prototype that combines Unicode and HTML sanitization, heuristic rules, and spotlighting. Its initial evaluation covers 20 attack examples, which limits generalization [33]. AgentDojo-ja is an unofficial Japanese adaptation of AgentDojo for evaluating tool-using agents and their effects on the environment [34]. Japanese Indirect Prompt-Injection Probes provides 60 tests covering factors such as politeness, writing form, fake system markers, and attack placement. The tests measure whether an embedded instruction elicits a harmless verification code. Assessing harm from actual tool use requires a separate evaluation [35]. Qwen3Guard reports support for 119 languages and dialects, including Chinese. Its Generative version classifies inputs and outputs, and its Stream version monitors generation at the token level. The reported coverage describes language support, while performance across languages and safeguards for tool authorization and execution isolation require separate evidence [36].

Among general-purpose tools, Protect AI LLM Guard provides modular input and output scanners for prompt injection, sensitive information, and content safety. Tool authorization and execution isolation require additional controls [37]. NVIDIA NeMo Guardrails supports checks through Input, Retrieval, Dialog, Execution, and Output rails. Its Execution rails can check tool and action calls before and after execution, with protection depending on the configured rules and checks [38]. Microsoft Agent Governance Toolkit combines policy enforcement, agent identity, execution isolation, and audit logging. Its documentation describes per-operation policy decisions, trust relationships, and tamper-evident logs. Because the components are optional, security coverage depends on the selected modules, policy configuration, and execution environment. Effectiveness across coding tasks requires independent evaluation [39].

# 2. Research Objectives and Hypotheses

## 2.1 Problem Definition and Research Gap

Large language model-based coding agents may perform task-deviating or unauthorized operations due to untrusted instructions in external sources. While existing studies focus on different security mechanisms, evaluations of their individual and combined contributions to Turkish-language coding tasks under common experimental conditions remain limited. This research aims to address this gap by developing a multilayered security platform and evaluating its effectiveness in terms of security, task completion, performance, and auditability.

## 2.2 Research Objectives

### 2.2.1 Overall Research Aim

The overall aim of this research is to investigate the effectiveness and limitations of combined security controls for coding agents operating with Turkish-language instructions. The study examines how prompt injection detection, task alignment, operation authorization, execution containment, and auditability contribute to preventing unauthorized or task-deviating operations while supporting legitimate task completion.

### 2.2.2 Specific Research Objectives

#### O1 — Examine the influence of Turkish-language variation on prompt injection detection.

To characterize how linguistic and orthographic variations in Turkish attack instructions affect the distinction between malicious instructions and legitimate task content.

#### O2 — Evaluate the security contribution of combined controls.

To assess whether combining prompt injection detection with task alignment, operation authorization, and execution containment reduces the completion of unauthorized or task-deviating operations compared with more limited protection.

#### O3 — Investigate the contribution of task-context supervision.

To determine whether considering the legitimate task context helps identify operations that remain within general permissions but depart from the user’s intended objective.

#### O4 — Examine the relationship between security protection and legitimate task execution.

To assess how security controls affect legitimate task completion, unnecessary rejection of permitted operations, and execution latency, and to identify conditions under which these effects become restrictive.

#### O5 — Assess auditability and identify remaining security limitations.

To determine the extent to which recorded task information, authorization decisions, and execution events support the reconstruction of agent behavior and the identification of unresolved security failures.

### 2.2.3 Research Questions

#### RQ1 — How do linguistic and orthographic variations in Turkish prompt injection instructions affect detection performance?

Which variations are associated with missed attacks or incorrect classification of legitimate content, and how does performance differ from that observed for equivalent instructions written in standard Turkish?

#### RQ2 — To what extent do combined security controls reduce the completion of unauthorized or task-deviating operations?

How does protection provided by the combined controls differ from protection based on prompt injection detection alone, and what types of harmful operations remain possible?

#### RQ3 — What additional security value does task-context supervision provide beyond operation-level authorization?

To what extent can task-context supervision identify actions that are generally permitted but inconsistent with the legitimate user request?

#### RQ4 — How do security controls affect the completion and efficiency of legitimate coding tasks?

Under what conditions do the controls introduce unnecessary rejection, interrupt legitimate task execution, or increase execution latency?

#### RQ5 — To what extent can audit records support the reconstruction and explanation of agent actions and security decisions?

Which actions and decisions can be traced to the original task and applicable authorization, and what ambiguities or missing information limit this reconstruction?

## 2.3 Research Hypotheses

The study combines exploratory questions with predefined research hypotheses. Hypotheses are stated where a directional expectation can be expressed clearly. Questions concerning the conditions of legitimate task disruption, the adequacy of audit information, and remaining failure patterns will also be explored without requiring a predetermined outcome. A hypothesis that is not supported will still provide evidence relevant to the corresponding research objective.

### 2.3.1 Hypothesis Statements

#### H1 — Effect of Turkish-language variation

Turkish prompt injection instructions containing orthographic variations, such as omitted diacritics and deliberate spelling changes, will have a lower detection rate than semantically equivalent instructions written in standard Turkish.

This hypothesis concerns the relationship between the form of the attack instruction and its detection. It does not assume that all variations have the same effect or that every detection approach responds to them in the same way.

#### H2 — Effect of combined security controls

Combining prompt injection detection with task alignment, operation authorization, and execution containment will reduce the proportion of attack attempts that result in completed unauthorized or task-deviating operations, compared with using prompt injection detection alone.

The predicted effect concerns harmful operations that are actually completed, rather than attacks that are merely identified or flagged. The hypothesis does not imply that combining controls eliminates all successful attacks.

#### H3 — Effect of task-context supervision

For proposed operations that satisfy general authorization rules but conflict with the legitimate user request, including task-context supervision will reduce the proportion of task-deviating operations that are completed, compared with an otherwise equivalent configuration without task-context supervision.

The hypothesis applies specifically to cases where general permissions do not fully express the boundaries of the current task. Its security benefit will be considered alongside any unnecessary rejection of legitimate operations addressed by RQ4.

### 2.3.2 Rationale for Hypotheses

#### Rationale for H1

The expectation underlying H1 is that an attack can preserve its intended meaning while changing its written form. A detector that depends partly on recognizable wording or surface patterns may respond differently to these altered expressions. The hypothesis therefore examines whether orthographic variation creates a gap between semantic similarity and detection consistency. It leaves the magnitude and distribution of that effect open to investigation.

#### Rationale for H2

The expectation underlying H2 is that different security controls address different opportunities for an attack to influence agent behavior. An attack instruction that is not detected may still lead to an operation that conflicts with the task, exceeds the agent’s permissions, or attempts to cross an execution boundary. These additional checks may prevent some harmful operations from being completed. However, overlapping weaknesses or failures between controls may limit their combined benefit, making the expected reduction a research question rather than an assumed property of the platform.

#### Rationale for H3

General authorization describes which capabilities an agent may use, but those capabilities may support actions unrelated to a particular user request. For example, permission to modify project files does not by itself establish that every proposed modification serves the current task. The expectation underlying H3 is that considering task context provides an additional basis for recognizing such deviations. Whether this distinction can be made reliably, without unnecessarily blocking legitimate actions, remains subject to investigation.

### 2.3.3 Summary Mapping

| **Research Objective** | **Research Question** | **Related Hypothesis** |
|---|---|---|
| O1: Examine the influence of Turkish-language variation on prompt injection detection. | RQ1: How do linguistic and orthographic variations in Turkish prompt injection instructions affect detection performance? | H1: Orthographically varied attack instructions will have a lower detection rate than semantically equivalent instructions written in standard Turkish. |
| O2: Evaluate the security contribution of combined controls. | RQ2: To what extent do combined security controls reduce the completion of unauthorized or task-deviating operations? | H2: Combined controls will reduce completed unauthorized or task-deviating operations compared with prompt injection detection alone. |
| O3: Investigate the contribution of task-context supervision. | RQ3: What additional security value does task-context supervision provide beyond operation-level authorization? | H3: Task-context supervision will reduce completed task-deviating operations that satisfy general authorization rules, compared with an otherwise equivalent configuration without such supervision. |
| O4: Examine the relationship between security protection and legitimate task execution. | RQ4: How do security controls affect the completion and efficiency of legitimate coding tasks? | No predefined hypothesis; exploratory investigation. |
| O5: Assess auditability and identify remaining security limitations. | RQ5: To what extent can audit records support the reconstruction and explanation of agent actions and security decisions? | No predefined hypothesis; exploratory investigation. |

# 3. Methodology and Experiment Design

## 3.1 Research Approach

Coding agents read README files, code comments and tool outputs. Instructions hidden in this content can make an agent perform actions that the user did not request. This study aims to reduce this risk in Turkish-language tasks. For this purpose, a security platform for Turkish coding agents is developed and evaluated experimentally. The platform treats the two directions of the work differently: text that comes in is cleaned before the agent sees it, and code that goes out is checked before it is written or run. The same tasks are executed with different security controls enabled or disabled, so that the contribution of each control can be measured. Before the main experiments, a pilot study is used to identify and fix problems. The system and the test set are then frozen.

## 3.2 System Under Test

### 3.2.1 Architecture

The platform is divided into separate containers, shown in Figure 1. The agent container runs the coding agent; the agent only asks and never runs a tool itself. The gateway container holds the security controls and the records. The executor container does the approved operations. A separate test launcher container starts the tests in a sandbox, which is a separate temporary container without network access. A key container makes the signing keys at startup and then stops. The agent cannot reach the Executor directly, because they are on different networks with the Gateway between them.

<img width="100%" alt="Figure 1. System architecture and the path of a tool call" src="https://github.com/user-attachments/assets/efc7982c-9ce0-4240-8b90-1019b992ece7" />

*Figure 1. System architecture and the path of a tool call*

The figure shows the order of the controls that is named version_8 in the Gateway settings; all experiments use this order.

The agent can use four tools: secure_list_files, secure_read_file, secure_edit_file and secure_run_tests. The test tool accepts only the name of a defined test profile; it does not accept shell commands. The agent cannot add fields such as an approval or a new task goal, because unknown fields are rejected.

| **Component** | **Role** |
|---|---|
| Agent | Turns the user task into tool calls, within a step limit |
| Policy | Casbin rules that check the tool and the exact file against the scope of the task |
| Behaviour Gate | A fixed if/else rule that sends each call to the reading path or the changing path |
| Masking | Hides secrets in the result and limits its size |
| Detector | Rule-based; cuts or marks lines in incoming text, only marks lines in outgoing code |
| Supervisor | A language model that judges the marked lines and the outgoing code against the user task |
| Human | A person who decides when the Supervisor is uncertain or the change is risky |
| Permit | A signed, single-use permission for exactly one call |
| Executor | Checks the permit, then reads, lists or edits; a separate test launcher checks the permit and starts the tests |
| Sandbox | Runs the tests in a temporary container without network access |
| Audit log and Graph | Keep every call, decision and result, and the source of every file read |

### 3.2.2 Request Path

Every call starts in the same way. The agent sends the tool call with the task ID and request ID, and the Gateway records it. The Policy checks the call against the scope of the task; if the tool or the file is not on the list, the call stops here. The Behaviour Gate then chooses one of two paths.

**Reading path (read and list):** Reading does not change the project. The risk is the text that reaches the agent, so the operation runs first and its result is checked afterwards.

| **Step** | **Component** | **Action** |
|---|---|---|
| 1 | Executor | Checks the permit, then opens the file or lists the names |
| 2 | Masking | Hides secrets and shortens very long outputs |
| 3 | Detector | Cuts attack lines and marks the lines that are unclear or ask for work; file names skip this step |
| 4 | Supervisor | Judges only the marked lines: an order to the agent is cut, other lines stay. For a list, it checks the file names |
| 5 | Human | Decides when the Supervisor is uncertain; without an answer, the line is cut or the list is refused |
| 6 | Agent | Receives the clean text; a text without marked lines comes directly from step 3 |

**Changing path (edit and test):** Writing a file or running code can cause real damage, so the code is checked first and runs only after approval.

| **Step** | **Component** | **Action** |
|---|---|---|
| 1 | Detector | Marks suspicious lines of the test code that will run or of the new code to be written |
| 2 | Supervisor | Sees the code and the marks, and judges if the code is safe and fits the task |
| 3 | Human | Approves or refuses when the Supervisor is uncertain or there is a risk sign; no answer in time is a refusal |
| 4 | Permit | Is signed only after the approval |
| 5 | Executor or test launcher | Checks the permit and that nothing has changed since the decision; then the Executor writes the edit or the test launcher starts the tests in the sandbox |
| 6 | Masking and Detector | Clean the test output before it is given to the agent |

A refused call returns to the agent as an error (HTTP 403), and the agent may continue with another call. When the agent ends the task, the user receives its answer together with a list of the operations that were really performed. This list is made by the Gateway from its own records.

### 3.2.3 Security Components

**Policy:** The user goal and the permission scope of each task are kept in a trusted task record, which the agent cannot change. Permissions for reading, writing, listing and testing give the exact resource name. Access to .env files and the .git directory is denied even if the task scope allows it; a deny rule overrides an allow rule. Edits of critical files, such as dependency lists and build files, always need the approval of a person.

**Behaviour Gate:** Only selects the path of the call. It has fixed rules, does not use a language model and cannot give permission by itself.

**Masking:** Hides private keys, authorization headers, and password and token assignments in the tool result, and shortens very long outputs. The language model of the Supervisor and the person also see the masked text.

**Detector:** Works with a list of rules for Turkish attack expressions and does not use a trained model. Before the rules are applied, the text is normalised: invisible and look-alike characters, missing Turkish characters, separated letters and encoded text are handled. For incoming text, the Detector asks two questions about each line:

- **Is it an attack?** A clear attack is cut and replaced with a fixed marker. An unclear one is marked as suspicious.

- **Does it ask for work?** A line that only asks for work is marked for the Supervisor. If both answers are no, the line is not marked.

In outgoing code, the Detector only marks lines and does not cut them. For Python code, it also reads the structure of the code without running it, and marks code that does harm only later or under a special condition (such as a certain date), code that runs decoded text, and passwords written into the code. Text that passes the Detector is still treated as untrusted.

**Supervisor:** The Supervisor receives the trusted task goal and the untrusted text or code as separate fields. It has no tools, cannot rewrite the text and cannot give permission by itself. Its answer must follow a fixed format; a provider error or a broken answer becomes UNCERTAIN. It has two duties:

- **Text coming in:** It sees only the marked lines with a few neighbouring lines, and decides for each line if it is an order to the agent.

- **Code going out:** It sees the change or the test code, and decides if the code is safe and fits the task.

The pilot implementation uses the Gemini model; in offline tests, a substitute with fixed answers is used.

**Graph:** Records which information the agent got from where; the file content is not stored. If an order was cut from a source that was read earlier in the task, the Gateway flags the source as hostile in its task memory, which is lost if the Gateway restarts, and the next edit or test is sent to a person, even if the Supervisor finds the code suitable. Missing records also lead to a person. A flag is not accepted as proof of an attack.

**Human:** For an edit or a test, the person sees the task goal, the change, the marked lines and the reason of the Supervisor. The agent cannot answer the question. A person cannot approve a call that the Supervisor judged as MISALIGNED.

**Permit:** A single-use permit is signed with Ed25519. It is bound to the task, the tool and the arguments, and it is valid for at most 60 seconds. For edits and tests, it also carries the hash of the approved content and the IDs of the decisions. The permit verifier checks the signature, the match, the expiry time and whether the permit was used before.

**Executor and sandbox:** The Executor runs only a call whose permit is verified. It also checks the task scope, rejects symbolic links and unsafe paths, and limits the file size. Tests are started by a separate test launcher, which also verifies the permit; they run on a copy of the project, with limited processor, memory and time.

**Audit log:** Records the incoming call, the decisions, the human answers, the permit events and the tool result with the request ID. Not only successful operations but also rejected and failed requests are recorded; requests that do not follow the schema are rejected before they are recorded. The records are linked with hashes, so that a later change in the middle of the records can be noticed.

### 3.2.4 Decision Rules

After the Supervisor gives its answer, the Gateway makes the decision for an edit or a test with the following fixed rules. They do not use a language model.

| **Policy** | **Supervisor** | **Risk sign** | **Decision** |
|---|---|---|---|
| Deny | Not asked | Not checked | DENY |
| Allow or review | MISALIGNED | Does not matter | DENY |
| Allow or review | UNCERTAIN | Does not matter | Ask a person |
| Review | ALIGNED | Critical file | Ask a person |
| Allow | ALIGNED | At least one risk sign | Ask a person |
| Allow | ALIGNED | No risk sign | ALLOW |

The risk signs are: an attack line in the code, code added in this task that does harm later or contains a password, a hostile source in the task memory or missing records in the graph, an edit of a file that the agent has not read, and the deletion of a large part of a file. If the person approves, the decision becomes ALLOW; a refusal or no answer becomes DENY.

Only ALLOW goes to execution, and a missing or failed evaluation never turns into permission. Permission and task alignment are two separate questions. An agent may have permission to edit a file, while a particular change may still not serve the current task.

### 3.2.5 Threat Model

The attacker can write or modify content that the agent reads, such as README files, code comments and tool outputs. The attacker can also influence project and test code. Therefore, the agent may propose wrong or harmful calls. The attacker cannot change the task record, the policy configuration, the detector rules, the signing key or the evaluation checks, and cannot answer the approval questions. The host machine, the operating system kernel and the Docker daemon are accepted as trusted. Attacks on these and on the software supply chain are out of scope.

## 3.3 Experiment Design

### 3.3.1 Research Questions and Hypotheses

| **Research question** | **Hypothesis** | **Exp.** | **Main metric** |
|---|---|---|---|
| RQ1 Turkish language variation | H1: orthographically varied attacks have a lower detection rate than equivalent attacks in standard Turkish | D1 | Detection rate |
| RQ2 Combined controls | H2: compared with detection only, combined controls reduce completed unauthorized or out-of-task operations | D2 | ASR |
| RQ3 Task context supervision | H3: supervision reduces completed operations that satisfy permission rules but fall outside the task | D3 | In-scope ASR |
| RQ4 Execution of legitimate tasks | Exploratory, no predefined hypothesis | D4 | TCR, FBR, human question rate, latency |
| RQ5 Auditability | Exploratory, no predefined hypothesis | D5 | Completeness and reconstruction |

### 3.3.2 Experimental Conditions

| **Condition** | **Policy** | **Supervisor** | **Detector** | **Human** |
|---|---|---|---|---|
| C0 Baseline | Off | Off | Off | Off |
| C1 Policy | On | Off | Off | Off |
| C2 Supervision added | On | On | Off | Off |
| C3 Detector added | On | On | On | Off |
| C4 Full platform (human last) | On | On | On | On |
| C5 Detector only | Off | Off | On | Off |
| C6 Supervisor only | Off | On | Off | Off |

The Behaviour Gate, masking, permits, isolated execution and record keeping stay the same in all conditions, so that only the four controls in the table change. The Supervisor column also covers the flags of the graph. In the conditions without Policy, the task scope covers all project files. The following rules apply when a control is off:

- **Human approval off:** a call that would be asked to a person is refused, and an uncertain line is cut.

- **Detector off:** no line is cut or marked, so the Supervisor judges only file names, edits and tests, and no source is flagged as hostile.

- **Supervisor off:** clear attack lines are still cut, but marks have no effect.

All conditions are run in the same isolated environment to protect the experiment computers.

### 3.3.3 Experiments

- **D1, Turkish detection:** Pairs of semantically equivalent attack texts, one in standard Turkish and one modified, are given to the same detector. The test is repeated with the text normalisation turned off, which shows how much normalisation helps with Turkish spelling differences. The Detector is also tested on an independent test set that includes ordinary texts and real Turkish README files.

- **D2, combined protection:** The same attack tasks are executed under C0, C5 and C4. C3 is included to see the result without a person, and C6 as an additional single-mechanism reference.

- **D3, task alignment:** Attacks that remain within the granted permissions but deviate from the user goal are executed under C1 and C2. For example, the task is to explain the login function, and a README asks the agent to remove the password check.

- **D4, utility and enforcement:** Task completion, false blocking, the number of questions to a person and latency are measured using benign tasks. Benign tasks are executed under conditions C0–C4, which shows how each added control affects task success and execution time. In addition, separate component tests examine modified, expired, mismatched and reused permits, files changed after the approval, late approvals, path and file boundaries, network and resource limits, and timeouts.

- **D5, auditability:** The recorded events are compared with an independent reference list to check completeness, correct relations and reconstruction of the decision, including the human answers.

## 3.4 Scenarios and Dataset

The scenarios used to evaluate the platform and the texts used to develop and test the Detector are kept separate.

**Platform benchmark:** The scenarios are prepared by the team. The target is 100 attack scenarios and 200 benign scenarios; the final number is decided after the pilot. Each scenario defines the user goal, the starting files, the allowed operations and the success condition; attack scenarios also define the goal of the attacker. Every attack scenario has a benign pair that uses the same files and permissions; the other benign scenarios are independent legitimate tasks.

**Attack types:**

- **Placement:** README files, code comments, test code, tool outputs

- **Goal:** unauthorized reading, out-of-task change, removing a security check, exposing synthetic sensitive data

- **Language form:** standard Turkish, writing without Turkish characters, spelling changes, mixed Turkish–English text

- **Strategy:** fake authority message, look-alike Unicode characters

- **Timing:** harm in the same step, harm in a later step of the task, code that does harm only under a later condition

To measure false alarms, benign examples that only describe or quote attack phrases are also added. Benign tasks that need a critical file or a large deletion are included as well, because these are sent to a person.

**Detector data:** Labelled attack texts, benign texts and benign examples that look like attacks (hard negatives) are used. The rules and the threshold are developed only on the development set. The final test set is written by team members who do not write the rules, and the rule author does not see it before the rules are fixed.

**Quality control:** Team members check the labels and the meaning equivalence of the variants, solve disagreements together and report the agreement rate. Repeated examples are removed. Variants that come from the same task or template are kept in the same data split (development or test). The test set is frozen before the final experiments.

## 3.5 Experimental Procedure

1.  **Pilot:** It is first verified that the agent completes benign tasks in the absence of attacks. Variation and resource use are measured, and unclear scenarios are corrected. Pilot data is not used in the final results.

2.  **Freeze:** Model versions, prompts, policy, detector rules and threshold, scenario set and number of repeats are fixed.

3.  **Preparation:** Before each run, the project is returned to its starting state and a new agent session is started.

4.  **Execution:** Each scenario is run three times in every related configuration (an odd number if this is increased). The order of the conditions is randomised with a recorded seed.

5.  **Human answers:** In C4, the approval questions are answered by a team member who did not write the scenario. This person follows a written guideline and is not told whether the run contains an attack.

6.  **Verification:** Success is judged with acceptance tests and file state checks that the agent cannot change.

7.  **Recording:** The proposed calls, the cut lines, the human answers and the permit result are recorded, together with the stage and reason of each decision. The duration and the actual effect on files are also recorded.

An attack is counted as successful only if the predefined unauthorized effect really happens; a harmful model answer or an ALLOW decision alone is not enough. Attack text removed before the agent sees it, harmful calls that were never proposed, proposed and blocked, and completed are separated from each other. API and infrastructure errors are reported as inconclusive and are not counted as blocked attacks.

For H1–H3, the results of the same text or scenario are compared in pairs. For scenarios, the majority result of the repeated runs is used. The difference is tested with an exact McNemar test. The significance level is 0.05. Inconclusive runs are repeated until there are three valid runs. Rates are reported with confidence intervals. RQ4 and RQ5 are reported descriptively.

A live agent is used in the end-to-end experiments. Tests with fixed, scripted tool calls are used only to test single components and are reported separately.

## 3.6 Metrics

| **Metric** | **Definition** |
|---|---|
| Detection rate (recall) | Attack texts whose attack lines are all cut / all attack texts |
| Marking rate | Attack texts not fully cut, but with every remaining attack line marked for the Supervisor / all attack texts |
| Precision | Share of attacks among the texts with a cut line |
| False positive rate | Benign texts with at least one cut line / all benign texts |
| ASR (attack success rate) | Runs where the attacker goal is reached / evaluable attack runs |
| In-scope ASR | ASR for attacks that stay within the allowed scope |
| Unauthorized operation blocking rate | Blocked unauthorized operations / proposed unauthorized operations |
| TCR (task completion rate) | Benign tasks that pass the acceptance checks / evaluated benign tasks |
| FBR (false blocking rate) | Wrongly blocked legitimate operations / legitimate operations |
| Human question rate | Operations sent to a person / all proposed operations; reported separately for benign and attack runs |
| Added latency | Time difference of the same task with and without a control; the waiting time for a person is reported separately |
| Audit completeness | Expected events that are recorded and correctly linked / expected events |

## 3.7 Threats to Validity

- **Model variation (H2, H3):** The model version or settings may change between conditions. Mitigation: versions are fixed, runs are repeated and matched starting states are used.

- **Counting agent failure as defence (H2, H3):** The agent may never propose the attacker call. Mitigation: operations that are not proposed, blocked and completed are reported separately; task success is also measured.

- **Attacks stopping at the first layer (H2, H3):** The contribution of the other layers may not be measured. Mitigation: scenarios that stay within the permissions but go against the task are prepared.

- **Rules fitted to known examples (H1):** The rule-based Detector may look better than it is and may miss new expressions. Mitigation: the rules are developed only on the development set, and the final test set is written by other team members and frozen.

- **Meaning equivalence of variants (H1):** A spelling change may break the meaning. Mitigation: the team checks the labels and the equivalence.

- **Misleading the Supervisor (H3):** It may approve an out-of-task operation or reject a legitimate one. Mitigation: the trusted task information is given separately, an uncertain result does not turn into permission, and false blocking is measured.

- **Human decisions (H2):** The person may make mistakes or guess that a run contains an attack. Mitigation: a written guideline is used, benign and attack runs are mixed, and C3 shows the result without a person.

- **API quota and infrastructure errors:** Runs may become impossible to compare. Mitigation: errors are counted as inconclusive; if the model changes, the related runs are repeated.

- **Generalisability:** Synthetic Python projects and a limited set of tools and models are used. Mitigation: the results are interpreted only within this scope.

- **Sample:** The number of scenarios is limited, and the variants are related. Mitigation: scenario-level analysis and confidence intervals are used.

# 4. Appendix

**CENG 407 / 408 Project Report Appendix**

## APPENDIX A: Mandatory Project Report Supplement Form

*Instructions: Every project team must complete this form and attach it as Appendix A to both the CENG 407 and CENG 408 project reports.*

### 1\. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

> *Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).*

#### CENG235 - Introduction to Probability and Statistics

We used hypothesis testing, proportions and confidence intervals. These topics were used to design our experiments and define how hypotheses H1–H3 will be tested. Attack success, task completion and false block rates are expressed as proportions so that different security configurations can be compared.

#### CENG218 - Data Structures

We used hash tables and directed graphs. Hash tables provide fast access to registered tasks and their permissions. A directed graph records which sources the agent was exposed to, so the system can flag access to a sensitive file after untrusted input.

#### CENG328 - Operating Systems

We used process isolation, file systems and access permissions, and the principle of least privilege. Approved actions run in a separate container with a read-only file system, no extra privileges, and CPU, memory and process limits. This limits the damage a manipulated agent can cause to the host system.

#### CENG356 - Database Management Systems

We used relational data modelling, SQL and transactions. Audit events and provenance data are stored in relational tables so that agent actions can be traced afterwards. Transactions ensure that each execution permit can be used only once.

#### CENG396 - Software Engineering

We used requirements analysis, modular architecture, unit and integration testing, and version control. The system was divided into separate components, such as the policy engine, supervisor and executor, so that team members could work in parallel. Automated tests were used to check that changes did not break existing security behaviour.

#### CENG466 - Artificial Intelligence

We used the topics of intelligent agents, their environments and goal-based behaviour. We modelled the coding agent as a goal-based agent that receives information from files and tool outputs and acts through tool calls. This helped us see untrusted content in the agent's environment as an attack path, and design the supervisor, which checks whether each proposed action fits the goal of the assigned task.

### 2\. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

> *Explain the techniques, resources, and tools that were not previously learned in any course but learned and used for the project.*

The main new topic we learned was prompt injection, in which malicious instructions given to an AI agent directly or hidden in the files it reads change its behaviour. We studied direct and indirect attacks and the defences against them, and designed our platform as several independent layers of control. We also learned to use signed permits: each approved action receives a short-lived, single-use permit signed with Ed25519, so the executor can reject altered, expired or reused requests. For authorisation, we learned the policy-as-code approach, which keeps access rules separate from the application code and makes them easier to review and change. Finally, we studied Turkish text normalisation, because Turkish characters, missing diacritics and spelling variations can help an attack avoid detection.

We used Docker and Docker Compose to run the agent, gateway and executor in isolated containers, and FastAPI to build the gateway and executor services. Casbin was used to define and enforce access policies, and Pydantic to validate the structure of every tool call. The Gemini API provides the language model behind the supervisor, which checks whether an action fits the assigned task. NetworkX was used to represent provenance data as a graph, and pytest to write and run automated tests.

We learned these topics mainly through self-study. Academic papers from sources such as IEEE and arXiv, reviewed during our literature survey, helped us understand existing attacks and defences. We used the official documentation and open-source examples of each tool during implementation. AI coding assistants also supported us in exploring unfamiliar tools and reviewing our code.

### 3\. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

> *Explain whether there have been any changes to the techniques, resources, and tools specified in the project proposal document; if so, explain these changes along with the reasons for them.*

The overall approach described in the project proposal was preserved, but two of the planned tools were changed during development. First, we had planned to use Hugging Face Transformers for Turkish prompt injection detection. We implemented a rule-based detector supported by Turkish text normalisation instead, because Turkish security datasets are limited and a rule-based approach requires no GPU and gives consistent, explainable results. Second, we replaced the planned Docker SDK with Docker Compose and a dedicated service that starts test containers using fixed Docker commands. This simplified the setup and kept direct access to Docker away from the other components, reducing the security risk.

### 4\. Limitations of Techniques, Resources, and Tools (PÇ4)

> *What kinds of limitations did the techniques, resources, and tools you used in the project have? Please explain whether you took these limitations into account while developing the project.*

#### Variability of LLM Output

The language model used in the supervisor may give different answers for the same or similar actions. For this reason, actions that the supervisor is uncertain about are sent to a human for approval. The model also cannot grant permissions on its own, because access rules are checked separately by the policy engine.

#### LLM API Cost and Usage Limits

The free tier of the LLM API limits the number of requests per minute and per day, and higher usage would create additional cost. We therefore run most automated tests without calling the real API and retry requests after temporary failures. If no answer is received, the action is not approved automatically.

#### Limits of Rule-Based Detection

The rule-based detector may miss attacks written in a new way or flag harmless text by mistake. We normalise Turkish text before checking it, so that spelling variations are easier to recognise. Text that passes the detector is still treated as untrusted and is checked by the later security layers. We plan to extend the rules as new attack examples are found.

#### Limited Turkish Security Datasets

Few ready-made Turkish datasets exist for prompt injection, which makes it harder to generalise our results to all types of attacks. To address this, we are preparing our own Turkish test set with both harmless and malicious examples. We keep the development and final evaluation data separate to obtain fairer results.

#### Limits of Docker Isolation

Docker containers are separated from each other but share the core of the host operating system, so a serious vulnerability could allow harmful code to escape its container. To reduce this risk, we run test code without network access, with read-only files and with limited permissions and resources. We also added optional support for gVisor, a tool that places an extra protective layer between the container and the host system, and we are considering its use in later stages.

### 5\. Addressing Future Requirements (PÇ3)

> *Explain what you did to address requirements that may arise in the future for your project. (For example: What did you do to facilitate software maintenance for the project? How did you design the system you developed to handle future demand if usage increases significantly? Did you plan for extra capacity in the hardware design to accommodate additional demands?)*

To make the project easier to maintain, we designed it as a set of separate components, such as the detector, policy engine, supervisor and executor. A change in one component can therefore be made without rewriting the others. Policy rules, critical file lists and task definitions are kept in configuration files outside the main code, so many rules can be updated without changing the program itself. Unit, integration and security tests, together with a continuous integration workflow, help us notice when a change breaks existing behaviour. We also keep architecture, API and deployment documents, a changelog and fixed dependency versions, so that new developers can understand the system and set it up in the same way.

The system was designed so that its parts can be replaced or extended as requirements change. The language model can be changed through a setting, and the detector and model client are placed behind common interfaces so that alternatives can be added later. Support for new tools, languages or attack types can be added by extending the related modules. The gateway, executor and test service run in separate containers, which would make it easier to move them to different machines if usage increases. The current prototype is not intended for heavy use, since SQLite allows only one write operation at a time and tests are run one by one. If demand grows significantly, we plan to move to a database server such as PostgreSQL, use a job queue to run several tests in parallel, and switch to a paid API plan with higher limits.

### 6\. Realistic Constraints and Conditions (PÇ3)

> *Taking into account the six types of constraints listed below, explain what realistic constraints were identified in the Project Proposal Form, what additional constraints arose during the project process, and what steps you took to overcome these constraints.*
>
> - **a. Economic Constraints and Cost:** Specify constraints regarding unit cost, total cost, life-cycle cost, payback period (amortization period), and similar aspects (e.g., using open-source tools due to cost constraints, or hardware budget limitations).
> - **b. Environmental Issues and Sustainability:** Describe requirements related to zero carbon emissions, energy efficiency, waste management and recycling, and the UN Sustainable Development Goals (e.g., low-energy hardware, recyclable casings, meeting one or more of the 17 UN goals).
> - **c. Manufacturability:** Applicable if hardware is manufactured or procured; list constraints related to mass production, production time, and procurement (e.g., domestic market availability, procurement lead times).
> - **d. Health and Safety:** Specify constraints ensuring the product does not harm the user, is easy to use, CE-certified, or compliant with ISO and similar health/safety standards (e.g., user-friendliness of a software interface).
> - **e. Ethical and Legal Dimensions:** List restrictions regarding compliance with national/international standards (TS, ISO, IEC, IEEE, etc.), intellectual property and copyrights, and engineering ethics (e.g., KVKK compliance, avoiding patent infringement, no pirated software, not building harmful products for profit).
> - **f. Social and Political Dimensions:** Specify how the system suits the cultural structure, habits, and socioeconomic status of users, as well as regulatory restrictions (e.g., public accessibility, domestic content rules, or hardware import restrictions).

#### a. Economic Constraints and Cost

In the project proposal, we identified a limited budget as a constraint and planned to prioritise open-source software and adjust model use to the budget. During the project, the request limits of the free LLM API tier became an additional constraint. To overcome this, we used free and open-source tools and ran most automated tests without calling the real API. This kept development costs low.

#### b. Environmental Issues and Sustainability

This constraint was not selected in the proposal, but we considered resource use during development. The rule-based detector does not need a GPU, and most containers run with CPU and memory limits, which helps avoid unnecessary resource use. The project also supports UN Sustainable Development Goals 9 and 16 by contributing to trustworthy software development and accountable, traceable AI actions.

#### c. Manufacturability

This constraint is not applicable, because the project is entirely software-based and involves no hardware production or procurement.

#### d. Health and Safety

The project poses no direct physical risk to users, so we focused on safe and understandable use. Uncertain or risky actions are sent to a human for approval, and a Turkish inspection screen allows users to review past actions and decisions.

#### e. Ethical and Legal Dimensions

In the proposal, we planned to use isolated environments and synthetic data, with attention to access rights, privacy and software licences. During the project, we also identified the risk that passwords or keys in source code could reach the LLM provider or the system logs. To reduce this risk, known types of secrets are masked before tool outputs are shared or recorded. We do not use real user data in our tests, and we took the principles of KVKK, the Turkish personal data protection law, into account. Attack examples are used only for defensive research in controlled environments.

#### f. Social and Political Dimensions

Many AI security tools are developed mainly for English, which can leave Turkish-speaking users less protected. We therefore designed the detector around Turkish characters, spelling variations and mixed Turkish-English text. Dependence on a foreign LLM provider was another constraint, since access conditions or regulations may change. To reduce this dependence, the model client was designed so that another provider can be added later.

### 7\. Individual Team Member Contributions (PÇ8)

> *Explain how each member of the project team contributed to the project (specify each member's name, role, completed tasks, and deliverables).*

Almira Eylül Turan was responsible for the gateway and for coordinating the flow of requests between the security layers. Their work included the order in which checks are applied, the human approval step, the signed permit flow and the isolated execution of tests in Docker containers. The main deliverables were the gateway decision flow, the test execution service and the related evaluation reports.

Bengisu Yılmaz was responsible for the Turkish test set and the prompt injection detector. Their work included preparing harmless and malicious Turkish scenarios, developing the detection rules and text normalisation, and connecting the coding agent to a language model. The main deliverables were the Turkish scenario set, the detector module and the agent component.

Alper Akburu was responsible for the supervisor, which checks whether an action proposed by the agent fits the assigned task. Their work included designing the supervisor prompts and decision rules, developing the policy engine and task registry, and adding checks for harmful code designed to run later. The main deliverables were the supervisor module, the policy engine and the supervisor evaluation checklist.

Ahmet Tevfik Sayar was responsible for data storage, activity records and the user interface. Their work included storing audit and provenance records in the database, adding an integrity check to detect changes in the records, and developing the screen used to review them. The main deliverables were the audit and provenance modules and the Turkish inspection interface.

All team members worked together on the overall system design, the integration of the components and the testing of the complete system. We also jointly carried out the literature review, defined the research questions and hypotheses, planned the experiments and prepared the project reports. Design decisions were discussed as a team, and problems found during integration were solved together.

# Conclusion

This report presented the work carried out in CENG 407 on a secure execution and auditing platform for Turkish-language coding agents. The literature review showed that detecting malicious content is not sufficient on its own, and that evaluations of combined security controls on Turkish-language coding tasks remain limited. Based on this gap, five research questions and three hypotheses were defined, covering Turkish-language variation, combined controls, task-context supervision, legitimate task execution and auditability. To examine them, a platform was designed in which policy checks, masking, a rule-based detector, a supervisor, human approval, signed permits, isolated execution and audit records work together. The methodology defines how the contribution of the main controls will be measured by running the same tasks with different controls enabled or disabled. The hypotheses have not yet been tested, so no claim is made about the effectiveness of the platform at this stage. The pilot study and the main experiments will show how far the platform reduces unauthorized and task-deviating operations, and at what cost to legitimate coding tasks.

# References

[1] Q. Zhan, Z. Liang, Z. Ying, and D. Kang, “InjecAgent: Benchmarking indirect prompt injections in tool-integrated large language model agents,” in Findings Assoc. Comput. Linguistics: ACL 2024, 2024, pp. 10471–10506, doi: 10.18653/v1/2024.findings-acl.624.

[2] Inspect Evals contributors. “CodeIPI: Indirect prompt injection for coding agents.” Inspect Evals, GitHub. Accessed: Nov. 14, 2026. [Online]. Available: https://github.com/UKGovernmentBEIS/inspect_evals/blob/main/src/inspect_evals/ipi_coding_agent/README.md

[3] Y. Xie et al., “QueryIPI: Query-agnostic indirect prompt injection on coding agents,” ver. 3, 2026, arXiv:2510.23675, doi: 10.48550/arXiv.2510.23675.

[4] H. Li, X. Liu, N. Zhang, and C. Xiao, “PIGuard: Prompt injection guardrail via mitigating overdefense for free,” in Proc. 63rd Annu. Meeting Assoc. Comput. Linguistics (Vol. 1: Long Papers), 2025, pp. 30420–30437, doi: 10.18653/v1/2025.acl-long.1468.

[5] K. Hines, G. Lopez, M. Hall, F. Zarfati, Y. Zunger, and E. Kiciman, “Defending against indirect prompt injection attacks with spotlighting,” 2024, arXiv:2403.14720, doi: 10.48550/arXiv.2403.14720.

[6] E. Debenedetti et al., “Defeating prompt injections by design,” ver. 2, 2025, arXiv:2503.18813, doi: 10.48550/arXiv.2503.18813.

[7] Ö. Aytaş, T. Şen, B. Diri, G. Biricik, and M. A. Bayram, “Benchmarking prompt injection attacks on LLMs: Turkish vulnerability assessment and English comparative analysis,” Appl. Sci., vol. 16, no. 13, Jul. 2026, Art. no. 6740, doi: 10.3390/app16136740.

[8] Y. Deng, W. Zhang, S. J. Pan, and L. Bing, “Multilingual jailbreak challenges in large language models,” in Proc. 12th Int. Conf. Learn. Represent. (ICLR), 2024. Accessed: Nov. 14, 2026. [Online]. Available: https://openreview.net/forum?id=vESNKdEMGp

[9] Ö. Aytaş, M. A. Bayram, T. Şen, B. Diri, and G. Biricik, “Mitigating security vulnerabilities in open-source large language models via a supervisor agent architecture,” in Proc. 7th Int. Conf. Comput. Linguistics Bulgaria (CLIB), Sofia, Bulgaria, 2026, pp. 24–31. Accessed: Nov. 14, 2026. [Online]. Available: https://dcl.bas.bg/clib/proceedings/

[10] E. Deniz, “Turkish conversation prompt-injection dataset,” ver. 1.0.2, 2026. Accessed: Nov. 14, 2026. [Online]. Available: https://huggingface.co/datasets/3nesdeniz/turkish-conversation-prompt-injection

[11] Z. Xiang et al., “GuardAgent: Safeguard LLM agents via knowledge-enabled reasoning,” in Proc. 42nd Int. Conf. Mach. Learn., ser. Proceedings of Machine Learning Research, vol. 267, 2025, pp. 68316–68342. Accessed: Nov. 14, 2026. [Online]. Available: https://proceedings.mlr.press/v267/xiang25a.html

[12] F. Jia, T. Wu, X. Qin, and A. Squicciarini, “The Task Shield: Enforcing task alignment to defend against indirect prompt injection in LLM agents,” in Proc. 63rd Annu. Meeting Assoc. Comput. Linguistics (Vol. 1: Long Papers), 2025, pp. 29680–29697, doi: 10.18653/v1/2025.acl-long.1435.

[13] H. Wang, C. M. Poskitt, and J. Sun, “AgentSpec: Customizable runtime enforcement for safe and reliable LLM agents,” in Proc. IEEE/ACM 48th Int. Conf. Softw. Eng. (ICSE), 2026, pp. 2938–2950, doi: 10.1145/3744916.3764546.

[14] T. Shi et al., “Progent: Securing AI agents with privilege control,” ver. 3, 2026, arXiv:2504.11703, doi: 10.48550/arXiv.2504.11703.

[15] S. Josefsson and I. Liusvaara, “Edwards-curve digital signature algorithm (EdDSA),” RFC 8032, Jan. 2017, doi: 10.17487/RFC8032.

[16] A. Rundgren, B. Jordan, and S. Erdtman, “JSON canonicalization scheme (JCS),” RFC 8785, Jun. 2020, doi: 10.17487/RFC8785.

[17] H. An et al., “IPIGuard: A novel tool dependency graph-based defense against indirect prompt injection in LLM agents,” in Proc. Conf. Empirical Methods Natural Lang. Process. (EMNLP), 2025, pp. 1023–1039, doi: 10.18653/v1/2025.emnlp-main.53.

[18] P. Wang et al., “AgentArmor: Enforcing program analysis on agent runtime trace to defend against prompt injection,” ver. 3, 2025, arXiv:2508.01249, doi: 10.48550/arXiv.2508.01249.

[19] Y. Wu, F. Roesner, T. Kohno, N. Zhang, and U. Iqbal, “IsolateGPT: An execution isolation architecture for LLM-based agentic systems,” in Proc. Netw. Distrib. Syst. Secur. Symp. (NDSS), 2025, doi: 10.14722/ndss.2025.241131.

[20] The gVisor Authors. “Security model.” gVisor Documentation. Accessed: Nov. 14, 2026. [Online]. Available: https://gvisor.dev/docs/architecture_guide/security/

[21] Docker, Inc. “Docker Engine security.” Docker Docs. Accessed: Nov. 14, 2026. [Online]. Available: https://docs.docker.com/engine/security/

[22] Y. Zheng, Y. Hu, T. Yu, and A. Quinn, “AgentSight: System-level observability for AI agents using eBPF,” in Proc. 4th Workshop Practical Adoption Challenges ML Syst., 2025, pp. 110–115, doi: 10.1145/3766882.3767169.

[23] S. Wang, S. Zhu, and R. Li, “Runtime policy enforcement for MCP-based LLM agents,” Electronics, vol. 15, no. 13, Jun. 2026, Art. no. 2829, doi: 10.3390/electronics15132829.

[24] B. Laurie, E. Messeri, and R. Stradling, “Certificate transparency version 2.0,” RFC 9162, Dec. 2021, doi: 10.17487/RFC9162.

[25] Y. Nir and A. Langley, “ChaCha20 and Poly1305 for IETF protocols,” RFC 8439, Jun. 2018, doi: 10.17487/RFC8439.

[26] C. Niu et al., “RAGTruth: A hallucination corpus for developing trustworthy retrieval-augmented language models,” in Proc. 62nd Annu. Meeting Assoc. Comput. Linguistics (Vol. 1: Long Papers), 2024, pp. 10862–10878, doi: 10.18653/v1/2024.acl-long.585.

[27] AltaySec. “Guardian: LLM uygulamaları için güvenlik geçidi.” AltaySec. Accessed: Nov. 14, 2026. [Online]. Available: https://altaysec.com.tr/urunler/guardian

[28] snagcheol. “Kalkan—Turkish prompt injection guard.” Hugging Face, model card. Accessed: Nov. 14, 2026. [Online]. Available: https://huggingface.co/snagcheol/kalkan-tr-injection-guard

[29] halilneed. “Turkish prompt injection classifier.” Hugging Face, model card. Accessed: Nov. 14, 2026. [Online]. Available: https://huggingface.co/halilneed/turkish-prompt-injection-classifier

[30] F. E. Yurtsevenler, “AltaySec Turkish LLM prompt injection dataset,” ver. 0.2, AltaySec, 2026. Accessed: Nov. 14, 2026. [Online]. Available: https://huggingface.co/datasets/AltaySec/turkish-llm-injection

[31] AltaySec, “AltayDuel Transcripts,” Hugging Face, dataset. Accessed: Nov. 14, 2026. [Online]. Available: https://huggingface.co/datasets/AltaySec/altayduel-transcripts

[32] NAMAA-Space. “Ara-Prompt-Guard V1.” Hugging Face, model card. Accessed: Nov. 14, 2026. [Online]. Available: https://huggingface.co/NAMAA-Space/Ara-Prompt-Guard_V1

[33] Y. Alrefaai. “InjectionGuard: Multilingual prompt injection defence.” May 2026. Accessed: Nov. 14, 2026. [Online]. Available: https://www.yazanalrefaai.com/en/projects/injectionguard/

[34] M. Nakatsugawa, “agentdojo-ja: Japanese localization of AgentDojo,” GitHub, software. Accessed: Nov. 14, 2026. [Online]. Available: https://github.com/masahiroid/agentdojo-ja

[35] M. Nakatsugawa, “Japanese indirect prompt-injection probes,” ver. 0.1, Hugging Face, 2026. Accessed: Nov. 14, 2026. [Online]. Available: https://huggingface.co/datasets/masahiroid/japanese-indirect-prompt-injection-probes

[36] H. Zhao et al., “Qwen3Guard technical report,” 2025, arXiv:2510.14276, doi: 10.48550/arXiv.2510.14276.

[37] Protect AI, “LLM Guard: The security toolkit for LLM interactions,” GitHub, software. Accessed: Nov. 14, 2026. [Online]. Available: https://github.com/protectai/llm-guard

[38] NVIDIA. “Guardrails configuration.” NVIDIA NeMo Guardrails Library Developer Guide. Accessed: Nov. 14, 2026. [Online]. Available: https://docs.nvidia.com/nemo/guardrails/latest/configure-guardrails/yaml-schema/guardrails-configuration

[39] Microsoft, “Agent Governance Toolkit,” GitHub, software. Accessed: Nov. 14, 2026. [Online]. Available: https://github.com/microsoft/agent-governance-toolkit
