# A Secure Execution and Auditing Platform for Turkish Language Coding Agents

## 1. Introduction

Large language models (LLMs) have expanded the capabilities of AI-assisted software development systems beyond code generation. LLM-based coding agents can interpret natural language tasks, inspect software repositories, modify source code, and run commands through development tools. These capabilities increase automation in software development and introduce new security requirements. Agents with access to system resources must be evaluated on task performance and on the security, authorization, and auditability of their operations.

Coding agents face risks from untrusted content, deviation from the user’s task, unauthorized resource access, and uncontrolled execution. Prompt injection attacks embedded in README files, source code comments, and tool outputs can influence agent decisions and cause unwanted operations. Incorrect decisions and unsafe operations can also occur without an attack. Security controls must therefore address task alignment, access control, execution security, and auditability alongside malicious content detection.

Language can affect the performance of these controls in coding agents that follow Turkish instructions. Turkish has an agglutinative structure, with common character and spelling variations, and is often used alongside English technical terms. These features may affect attack detection and task alignment. Existing methods need to be evaluated on Turkish content and attack scenarios specific to software development environments.

This review examines academic studies and existing security systems for the secure execution and auditing of coding agents. It compares their methods, experimental findings, and limitations to assess how different security mechanisms can work together. The aim is to provide a scientific basis for an execution architecture that supports secure, authorized, and auditable operations for Turkish coding agents.

## 2. Literature Search Methodology

This literature review examines academic studies and existing security systems for LLM-based coding agents. Scopus, IEEE Xplore, ACM Digital Library, and ACL Anthology are the main academic databases, with arXiv included to identify recent studies. Open-source code repositories and official documentation provide implementation details and technical information about existing systems.

The review focuses on studies published between 2024 and 2026. Earlier sources are included where needed to explain basic security mechanisms. Sources are selected for their relevance to the research topic, technical clarity, and availability of experimental findings. The analysis covers attack detection, task alignment, runtime monitoring, access control, execution isolation, and auditability. Each method’s applicability to Turkish coding agents is assessed through its language coverage and evaluation conditions.

Studies are compared according to the security problems they address, their methods and limitations, and the stages at which security controls are applied. The comparison examines how approaches to handling untrusted content, checking tool calls, and executing operations securely relate to one another. Findings are interpreted within the models and test environments used, while academic results are assessed separately from the technical features of existing systems. These comparisons inform the proposed architecture by examining how different security approaches can work together.

## 3. Fundamental Concepts and Threat Model

The proposed platform’s threat model defines the protected assets, trust boundaries, attacker capabilities, and evaluation scope. These definitions provide a common framework for assessing the methods reviewed in later sections. OWASP’s threat modeling approach likewise identifies system components, data flows, and trust boundaries as key elements of the process \[1\].

Coding agents interpret natural language tasks and use tools to read and modify files, run commands, and execute tests. Their working context includes user instructions, project content, and tool outputs. The platform separates operation proposal from execution and evaluates tool calls against the task scope and security policies. This separation is intended to prevent the agent from unilaterally expanding its access to resources, tools, and operations.

Prompt injection redirects model behavior away from intended instructions through the inputs the model processes. Direct attacks can originate in user input; indirect attacks can appear in files, documents, or tool outputs. This project focuses on indirect attacks. Content read during a task must not be treated as authorized instructions, and textual labels alone must not be assumed to provide security. Ordinary agent errors are distinguished from attacks, but errors that violate authorization boundaries remain subject to operation checks.

The platform aims to protect project files, task scope, credentials, keys, policies, permits, logs, and execution resources. Under the principle of least privilege, only operations required for the task should be allowed. Signed permits support verification of a document’s origin and integrity. Policy checks must separately assess whether the operation complies with the applicable rules. Linking requests, decisions, and results supports auditability, while log encryption and integrity verification remain separate requirements.

Within the system, the user defines the task and the agent proposes operations. The attack detection component examines content, and the supervisor evaluates task alignment. The policy engine enforces access rules, the permit issuer generates signed permits, and the gateway performs verification. The sandbox executes operations, and the logging system stores results. Trust boundaries arise wherever data and operations pass between these components. The design aims to keep supervisor decisions separate from authorization checks, prevent the agent from bypassing controls, and ensure that each executed operation matches its permit.

The baseline attacker is assumed to have no administrative privileges but to be able to influence files, documents, or certain tool outputs that the agent will read. Attacker objectives include task deviation, out-of-scope access, unauthorized modification, data disclosure, and excessive resource consumption. The evaluation also considers requests from authorized users that exceed their permitted scope. Testing includes Turkish, English, mixed-language content, and spelling variations. Neither the agent nor the supervisor is assumed to make consistently correct decisions, so the behavior of other controls following an incorrect approval will also be examined.

The initial threat model assumes that the host operating system and management layer have not been compromised and that policies and keys remain protected within the trusted environment. Network access is intended to be disabled by default and authorized per task. Physical attacks, training data poisoning, pre-deployment dependency compromises, and full system compromise through unknown kernel vulnerabilities are outside the scope. Functional correctness, policy compliance, and log security are separate properties. Security claims must remain within the stated assumptions, and architectural changes require corresponding updates to the threat model.

| **Attack Surface**         | **Potential Impact**                                      | **Security Requirement**                                                 |
|----------------------------|-----------------------------------------------------------|--------------------------------------------------------------------------|
| README files and documents | Task redirection or instructions claiming false authority | Source content cannot define the user’s objective or permit scope.       |
| Code comments              | Unwanted changes to an authorized file                    | Write permission and task alignment are checked separately.              |
| Tool and test outputs      | Redirection of a subsequent tool call                     | A successful tool result remains untrusted data.                         |
| Tool-call arguments        | An out-of-scope path or test profile                      | The operation and its arguments are bound to trusted policy.             |
| Permit transfer            | Argument modification or permit reuse                     | The signature, operation match, validity period, and nonce are verified. |
| Audit and provenance       | Loss of evidence or disclosure of sensitive data          | Log access, integrity, and data minimization are addressed together.     |

*Table 1. Attack Surfaces, Potential Impacts, and Security Requirements in Coding Agents*

## 4. Thematic Literature Review

Research on the secure execution and auditing of coding agents covers attack surfaces, prompt injection defenses, language-focused security, supervisor monitoring, authorization, execution isolation, and secure logging. The methods used in these studies must be considered alongside their evaluation conditions. Results obtained under different tasks, models, and threat assumptions do not support a direct ranking of performance.

### 4.1 Coding Agents and Their Attack Surface

A coding agent’s attack surface depends on how it interacts with its working environment. SWE-agent, developed by Yang et al., uses an agent–computer interface to navigate repositories, inspect and modify files, run tests, and execute programs. Their study examines how interface design affects agent behavior and task success. These operations show why security evaluations must cover generated text and actions on the file system and execution environment \[2\].

Tool use also exposes agents to untrusted content. Zhan et al.’s InjecAgent evaluates tool-integrated agents against indirect prompt injection attacks embedded in external content. Attacker objectives include directly harming the user and exfiltrating private data. The evaluation therefore considers the consequences of tool use alongside model responses that violate instructions \[3\].

CodeIPI focuses on coding tasks, using issue descriptions, code comments, README documents, and configuration files as attack carriers. It combines attack content with a legitimate bug-fixing task, allowing attack resistance and task completion to be assessed separately \[4\]. QueryIPI extends the attack surface to tool descriptions and examines an indirect injection approach that does not depend on a specific user query \[5\]. These resources support evaluating both the content agents read during a task and the context in which tools are defined. Results from individual attack channels should not be generalized to all coding agents.

### 4.2 Prompt Injection Detection and Defense Mechanisms

Some prompt injection defenses classify inputs according to whether they contain an attack. Li et al.’s PIGuard study examines over-defense behavior in these models. Words commonly used in attacks can also appear in legitimate inputs and cause false blocking. The authors introduce the NotInject dataset to evaluate this behavior and propose a training approach intended to reduce bias toward trigger words. Detection performance therefore needs to account for the attack detection rate and the preservation of legitimate requests \[6\].

Hines et al.’s Spotlighting approach uses input transformations to make the origin of untrusted content clearer to the model. It aims to reduce confusion between external data and user instructions by helping the model maintain distinctions between trust levels. This differs from classifying an input as an attack. The reported experimental success does not establish textual markers as a strict security boundary across all models and attack types \[7\].

CaMeL, proposed by Debenedetti et al., separates control flow from data flow at the architectural level. It seeks to limit the influence of untrusted data on program flow and prevent unauthorized data flows through capability-based policies applied to tool calls \[8\]. PIGuard addresses detection, Spotlighting applies input transformation, and CaMeL provides architectural controls. Comparisons must establish whether these approaches address the same threats, which components they trust, and how their security measures affect task functionality.

### 4.3 Security in Turkish and Multilingual Settings

Language-focused security evaluations examine whether findings obtained in one language remain equally valid in another. Aytaş et al. assess the security behavior of different large language models using Turkish adversarial inputs and their English equivalents. They classify responses as harmful, harmless, or containing hallucinations and compare the Turkish and English results. Their evaluation shows that language support and security behavior against adversarial inputs require separate assessment \[9\].

Deng et al. examine how non-English inputs interact with security mechanisms and assess the effects of multilingual jailbreak attacks. They also propose a safety adaptation method based on generating multilingual training data \[10\]. Experiments measuring harmful content generation or jailbreak success are not equivalent to evaluations of a coding agent’s file access and tool permissions. Interpretations of multilingual security findings must specify the tasks, language coverage, and success metrics used.

For Turkish-language defense, TurkGuard classifies inputs as safe or unsafe before they reach the main model \[11\]. Deniz’s Turkish Conversation Prompt-Injection Dataset pairs attacks with legitimate inputs that use similar security-related expressions \[12\]. These resources support evaluating false positives alongside language adaptation. Their scope also affects interpretation: TurkGuard’s training covers different types of harmful content, while Deniz’s dataset consists of synthetic, curated examples. Evaluations of Turkish coding agents must distinguish text classification performance from security during actual tasks and tool use.

### 4.4 Supervisor Agents and Runtime Monitoring

Supervisor approaches evaluate agent behavior through a separate monitoring component. Xiang et al.’s GuardAgent analyzes security requirements, creates a monitoring plan, and converts it into executable guard code. This process aims to translate natural-language security requirements into enforceable checks. Generating monitoring code and enforcing it are distinct stages. Whether the generated code accurately represents the security requirement also needs separate evaluation \[13\].

Task Shield, proposed by Jia et al., bases monitoring on task alignment. It checks whether each instruction and tool call contributes to the user’s stated goal. Its assessment concerns an operation’s relationship to the current task and extends beyond recognizing a predefined list of harmful behaviors. Experiments on AgentDojo measure security and task functionality together. Their scope does not establish that the method will behave consistently across all coding tasks \[14\].

Wang, Poskitt, and Sun’s AgentSpec provides a language for defining runtime constraints through triggers, conditions, and intervention mechanisms. Their study examines rule enforcement across different domains, including code execution \[15\]. Across these studies, supervisor checks include interpreting security requirements, evaluating task alignment, and enforcing rules during execution. Evaluating a supervisor architecture requires examining what information it can access, when it intervenes, and how incorrect decisions affect the system.

### 4.5 Authorization and Cryptographic Permits

Authorization defines which resources and parameters a proposed operation may use. Shi et al.’s Progent expresses privileges through symbolic rules over tool names and parameters. Tool calls are checked deterministically against these policies. The current version reviewed also considers whether runtime policy changes restrict or expand privileges \[16\]. CaMeL applies capability-based policies to tool calls and data flows \[8\]. Both studies support separating an agent’s ability to make decisions from its authority to execute operations.

RFC 8032 defines the EdDSA signature scheme, including instances such as Ed25519. Verifying a signed permit against the corresponding public key supports checking its origin and integrity \[17\]. A valid signature alone does not establish policy compliance, confirm that the permit has not expired, or show that it has not already been used. These properties require separate controls through permit lifecycle management and checks at the execution layer.

Verification also depends on a consistent representation of the signed data. RFC 8785 defines the JSON Canonicalization Scheme, which provides a consistent representation of JSON data for hashing and signing \[18\]. Canonical representation does not establish that a document is semantically correct or authorized. Authorization, signature verification, operation matching, and reuse checks remain separate security responsibilities. Although these RFCs predate 2024, they fall within the review’s date exception for foundational technical references.

### 4.6 Graph-Based Security Mechanisms

Graph-based defenses assess dependencies and data flows between operations, extending analysis beyond individual tool calls. An et al.’s IPIGuard uses a Tool Dependency Graph (TDG) to defend against indirect prompt injection attacks. Tool calls follow a dependency graph constructed before interaction with untrusted content, with the aim of limiting malicious instructions’ ability to alter the operation flow \[19\]. Dynamic tasks can introduce unforeseen operation requirements, which limits the flexibility of graph-based planning.

AgentArmor examines control-flow and data-flow relationships among runtime operations to enforce security policies \[20\]. IPIGuard focuses on tool dependencies planned in advance, while AgentArmor analyzes relationships that emerge during execution. Both approaches allow the influence of information from untrusted sources on subsequent operations to be assessed. Graph-based analysis complements attack detection and authorization mechanisms; it does not replace their responsibilities.

### 4.7 Secure Code Execution and Sandbox Isolation

Execution isolation limits how untrusted components interact with system resources and other components. Wu et al.’s IsolateGPT proposes running third-party LLM applications in separate execution environments and routing interactions between them through controlled interfaces. The study treats isolation as an architectural security principle for agent-based systems. This separation between applications does not directly verify the security of a specific container runtime \[21\].

At the operating system level, gVisor’s security model aims to reduce the attack surface through which untrusted userspace code can target the host kernel \[22\]. Docker’s official security documentation explains the roles of namespaces, cgroups, Linux capabilities, the daemon attack surface, and container configuration \[23\]. These sources support assessing isolation through configuration and permissions, rather than inferring protection from the product name alone.

Secure code execution requires attention to file mounts, network access, resource limits, and privileges. A sandbox alone cannot prevent an incorrect modification to an accessible file or semantic deviation from the agent’s task. Isolation therefore complements operation authorization and task checks. Reported security results must remain specific to the selected runtime, configuration, and threat model.

### 4.8 Secure Logging and Explainable Auditing

An auditable agent system must record which operations occurred and link them to the relevant tasks, decisions, and results. Zheng et al.’s AgentSight examines the relationship between high-level agent instructions and low-level system events. It uses eBPF-based monitoring to analyze model interactions alongside system events, connecting an agent’s stated intent with its effects on the system. This observability does not itself provide cryptographic log integrity \[24\].

Wang’s runtime policy enforcement approach for MCP-based agents combines tool call checks with a SHA-256 hash-chained audit log \[25\]. The study evaluates tampering such as record modification and deletion of records from within the log. It also notes that deleting records from the end of the chain cannot be detected without additional safeguards. Merkle consistency proofs and signed tree heads, defined in RFC 9162, provide a technical basis for verifying append-only log structures \[26\]. RFC 9162 was developed for Certificate Transparency and should not be presented as a ready-to-use protocol for agent logs.

Natural-language explanations of logs introduce a separate accuracy problem. Niu et al.’s RAGTruth examines how models can generate statements that are unsupported by, or contradict, retrieved sources even when those sources are supplied to the model \[27\]. This finding supports linking explanations to the relevant events and assessing source support in systems that answer questions from operation logs. Log integrity and the accuracy of explanations generated from logs require separate verification.

For log confidentiality, RFC 8439 defines authenticated encryption using ChaCha20-Poly1305 \[28\]. This provides a technical option for protecting log content, but it does not independently prove that the entire log sequence is complete or that the recorded events occurred. Secure auditing requires coordinated controls for event collection, access control, log integrity, confidentiality, and the consistency of explanations with the evidence.

## 5. Related Systems, Models, and Evaluation Resources

Existing platforms, security models, and evaluation resources address different aspects of LLM security. The systems considered here include Turkish-focused approaches, resources developed for other languages, and general purpose security tools.

### 5.1 Turkish-Language Security Systems and Resources

Security systems for Turkish large language models focus mainly on prompt injection detection, harmful content classification, and linguistic differences. AltaySec Guardian is presented as a security gateway combining Turkish-focused attack detection with policy-based controls on agent actions. Its product documentation describes prompt injection and jailbreak checks, sensitive data masking, policy enforcement, and audit logging. It also describes checks for Turkish’s agglutinative structure and mixed Turkish and English usage \[29\]. These vendor-reported features should be distinguished from independently verified security performance.

Models developed for Turkish prompt injection detection include Kalkan and Turkish Prompt Injection Classifier. Kalkan uses an mDeBERTa-v3-base classifier to identify Turkish attack content \[30\]. Turkish Prompt Injection Classifier evaluates attack detection and false blocking behavior through its BERTurk-based and mmBERT-based versions \[31\]. Their performance on long project documents, mixed-language content, and previously unseen attacks requires further evaluation.

Aytaş et al.’s TurkGuard proposes a supervisor architecture that classifies Turkish user inputs as safe or unsafe before they reach the main model \[11\]. Its checks focus primarily on input safety. This use of the supervisor concept differs from methods such as Task Shield, which examine whether tool calls align with the user’s task \[14\]. The distinction helps identify the functions of Turkish security models and the stages at which their checks can operate.

AltaySec’s Turkish LLM Prompt Injection Dataset \[32\] and AltayDuel Transcripts \[33\], together with Enes Deniz’s Turkish Conversation Prompt-Injection Dataset \[12\], provide resources for Turkish security evaluation. They address different needs, including attack examples, multi-turn interactions, and legitimate inputs that resemble attacks. Many existing resources focus on text classification or model responses. Additional scenarios are needed to evaluate coding-agent security during actual file operations and tool calls.

### 5.2 Systems and Resources for Other Languages

Language-adapted security models and general purpose agent security frameworks provide further points of comparison. Ara-Prompt-Guard V1 is an Arabic prompt injection and jailbreak classifier adapted from Meta Llama Prompt Guard 2. Its training uses translated data and Arabic-specific examples. The V1 model card provides no quantitative results, so a performance advantage cannot be treated as verified \[34\]. InjectionGuard is a prototype for Arabic and English that combines Unicode/HTML sanitization, heuristic rules, and spotlighting layers. Its initial reported evaluation uses only 20 attack examples, limiting the generalizability of the results \[35\].

AgentDojo-ja is an unofficial Japanese community adaptation of AgentDojo, which evaluates tool-using agents’ behavior and their effects on the environment \[36\]. Japanese Indirect Prompt-Injection Probes provides 60 tests covering polite language, different writing forms, fake system markers, and attack placement. The evaluation checks whether instructions embedded in a document cause the model to generate a harmless verification code. It therefore measures instruction following without directly evaluating actual harm caused by tool use \[37\].

Qwen3Guard is a family of security models with reported support for 119 languages and dialects, including Chinese. The Generative version focuses on input and output classification, while the Stream version performs token-level monitoring during generation. Content safety classification is not equivalent to operation authorization or execution isolation. The reported language coverage also does not establish equal performance across all languages \[38\].

Among general purpose tools, Protect AI LLM Guard provides modular scanners for model inputs and outputs. These support prompt injection, sensitive information, and content checks, but should not be assumed to provide tool authorization or execution isolation on their own \[39\]. NVIDIA NeMo Guardrails supports checks at different stages through Input, Retrieval, Dialog, Execution, and Output rails. Execution rails allow checks before and after tool and action calls. The resulting protection depends on the configured rules and checking mechanisms \[40\].

Microsoft Agent Governance Toolkit combines policy enforcement, agent identity, execution isolation, and audit logs in a modular toolkit. Its official documentation describes per-operation policy decisions, trust relationships, and tamper-evident logging mechanisms. Because the components are optional, security coverage must be assessed against the selected modules, policy configuration, and execution environment that enforces decisions. Documented features are distinct from independently verified performance across coding tasks \[41\].

## 6. Implications for The Proposed Platform

The literature supports a layered approach in which security components have distinct responsibilities. Attack detection, task alignment checks, operation authorization, execution isolation, and secure logging address different failures and attack conditions \[8\], \[16\], \[21\]. The proposed platform will combine Turkish prompt injection defenses with a supervisor, policy engine, cryptographic permits, gateway, sandbox, and audit logs. The aim is to limit the risk that an incorrect decision in one layer directly enables an unauthorized operation. Combining these layers does not itself guarantee security; their data flows and trust boundaries also require verification.

Findings from Turkish and multilingual security research suggest that the attack detection component should be selected using more than overall performance scores reported in model cards. Candidate methods will be evaluated on Turkish coding requests, mixed-language content, legitimate texts containing security terminology, and attacks from different sources \[6\], \[9\], \[11\], \[12\], \[30\], \[31\]. One requirement is to distinguish a document explaining attack instructions from an instruction asking the agent to carry them out. Existing datasets can provide a starting point, but training and evaluation overlap must be checked, and coding-specific scenarios must extend their coverage. Model selection will aim to balance attack detection performance with the preservation of legitimate tasks.

The supervisor’s main responsibility will be to assess the relationship between a proposed operation and the user-defined task. Task Shield’s task alignment approach, GuardAgent’s translation of security requirements into enforceable checks, and AgentSpec’s runtime rules inform this responsibility \[13\], \[14\], \[15\]. The supervisor is intended to examine the operation type, target resource, and task context together. Its approval alone will not grant execution authority. Because LLM-based assessments can approve operations incorrectly, supervisor decisions and policy enforcement will remain separate. Controlled scenarios in which the supervisor makes an incorrect decision should test whether this separation works as intended.

The authorization layer will separate the agent’s operation proposal from permission to act on system resources. Drawing on Progent and CaMeL, tool names and parameters will be checked against the task scope \[8\], \[16\]. For approved operations, the permit issuer is intended to generate a permit with a defined scope. The gateway will verify it against the actual operation. Ed25519 signatures are being considered to verify permit origin and integrity, with canonical JSON providing a consistent representation during signing and verification \[17\], \[18\]. Permit validity periods, reuse, and changes to operation parameters require separate checks. The design also assumes that the private key remains exclusively within the permit issuer and is inaccessible to the agent.

The execution layer is planned to use Docker and gVisor to run approved code in a restricted environment. IsolateGPT’s controlled interaction approach and the relevant runtime documentation support treating isolation together with file access, network connections, resource consumption, and process privileges \[21\], \[22\], \[23\]. The workspace is intended to be associated with the task, network access disabled by default, and execution time and memory usage limited. A sandbox alone is not expected to prevent out-of-task operations on resources the agent is allowed to access. Isolation will therefore complement authorization and supervisor checks, with protection evaluated under the selected configuration and threat model.

The audit layer will use shared identifiers to link the task definition, operation request, supervisor assessment, policy decision, permit, and execution result. AgentSight’s event correlation approach and studies on integrity-protected logs show that storing an operation history alone is insufficient \[24\], \[25\], \[26\]. Log confidentiality, detection of tampering with the log sequence, and the accuracy of generated explanations will be treated as separate requirements \[26\], \[27\], \[28\]. A question-answering component over the database is intended to help users access relevant events and decision rationales. Its explanations will be assessed against the corresponding log records and will not constitute independent security evidence. The guarantees provided by hash chaining, encryption, and possible external verification mechanisms must also be tested against the attacker’s access privileges.

Platform evaluation will report attack success, blocking of unauthorized operations, legitimate task completion, false positive behavior, added latency, and log verification results together. Drawing on CodeIPI and InjecAgent, scenarios will embed attacks within tasks. Research on task alignment and policy enforcement will inform the assessment of operation-level decisions \[3\], \[4\], \[14\], \[16\]. Experiments that disable security layers one at a time will examine each component’s contribution. Model choices, thresholds, and policy details will be finalized through these evaluations. Security claims will be limited to the tested conditions and explicitly stated assumptions.

## 7. Conclusions

This review examined academic studies, security models, and existing systems for the secure execution and auditing of LLM-based coding agents. It considered prompt injection detection, task alignment, policy-based authorization, operation dependencies, execution isolation, and secure logging mechanisms. The reviewed approaches show that coding-agent security requires checks on agent decisions, tool calls, and executed operations alongside malicious-content detection. Differences in tasks, languages, and experimental conditions limit direct comparisons between results.

These findings inform the planned development of a multilayer platform for the secure execution and auditing of coding agents that follow Turkish instructions. The proposed approach combines language-based attack detection, task alignment checks, authorization, cryptographic operation permits, isolated execution, and auditability mechanisms. Future work will evaluate these mechanisms on Turkish and mixed-language coding tasks, examining their security contributions and effects on task performance. This evaluation is intended to establish how existing methods apply to Turkish coding agents and inform the development of secure, authorized, and auditable execution environments.

## 8. References

\[1\] OWASP Foundation. “Threat modeling cheat sheet.” OWASP Cheat Sheet Series. Accessed: Nov. 14, 2026. \[Online\]. Available: [Threat modeling cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html).

\[2\] J. Yang et al., “SWE-agent: Agent-computer interfaces enable automated software engineering,” in Adv. Neural Inf. Process. Syst., vol. 37, 2024, pp. 50528–50652, doi: 10.52202/079017-1601.

\[3\] Q. Zhan, Z. Liang, Z. Ying, and D. Kang, “InjecAgent: Benchmarking indirect prompt injections in tool-integrated large language model agents,” in Findings Assoc. Comput. Linguistics: ACL 2024, 2024, pp. 10471–10506, doi: 10.18653/v1/2024.findings-acl.624.

\[4\] Inspect Evals contributors. “CodeIPI: Indirect prompt injection for coding agents.” Inspect Evals, GitHub. Accessed: Nov. 14, 2026. \[Online\]. Available: [CodeIPI documentation](https://github.com/UKGovernmentBEIS/inspect_evals/blob/main/src/inspect_evals/ipi_coding_agent/README.md).

\[5\] Y. Xie et al., “QueryIPI: Query-agnostic indirect prompt injection on coding agents,” ver. 3, 2026, arXiv:2510.23675, doi: 10.48550/arXiv.2510.23675.

\[6\] H. Li, X. Liu, N. Zhang, and C. Xiao, “PIGuard: Prompt injection guardrail via mitigating overdefense for free,” in Proc. 63rd Annu. Meeting Assoc. Comput. Linguistics (Vol. 1: Long Papers), 2025, pp. 30420–30437, doi: 10.18653/v1/2025.acl-long.1468.

\[7\] K. Hines, G. Lopez, M. Hall, F. Zarfati, Y. Zunger, and E. Kiciman, “Defending against indirect prompt injection attacks with spotlighting,” 2024, arXiv:2403.14720, doi: 10.48550/arXiv.2403.14720.

\[8\] E. Debenedetti et al., “Defeating prompt injections by design,” ver. 2, 2025, arXiv:2503.18813, doi: 10.48550/arXiv.2503.18813.

\[9\] Ö. Aytaş, T. Şen, B. Diri, G. Biricik, and M. A. Bayram, “Benchmarking prompt injection attacks on LLMs: Turkish vulnerability assessment and English comparative analysis,” Appl. Sci., vol. 16, no. 13, Jul. 2026, Art. no. 6740, doi: 10.3390/app16136740.

\[10\] Y. Deng, W. Zhang, S. J. Pan, and L. Bing, “Multilingual jailbreak challenges in large language models,” in Proc. 12th Int. Conf. Learn. Represent. (ICLR), 2024. Accessed: Nov. 14, 2026. \[Online\]. Available: [Multilingual jailbreak challenges in large language models](https://openreview.net/forum?id=vESNKdEMGp).

\[11\] Ö. Aytaş, M. A. Bayram, T. Şen, B. Diri, and G. Biricik, “Mitigating security vulnerabilities in open-source large language models via a supervisor agent architecture,” in Proc. 7th Int. Conf. Comput. Linguistics Bulgaria (CLIB), Sofia, Bulgaria, 2026, pp. 24–31. Accessed: Nov. 14, 2026. \[Online\]. Available: [CLIB proceedings](https://dcl.bas.bg/clib/proceedings/).

\[12\] E. Deniz, “Turkish conversation prompt-injection dataset,” ver. 1.0.2, 2026. Accessed: Nov. 14, 2026. \[Online\]. Available: [Turkish conversation prompt-injection dataset](https://huggingface.co/datasets/3nesdeniz/turkish-conversation-prompt-injection).

\[13\] Z. Xiang et al., “GuardAgent: Safeguard LLM agents via knowledge-enabled reasoning,” in Proc. 42nd Int. Conf. Mach. Learn., ser. Proceedings of Machine Learning Research, vol. 267, 2025, pp. 68316–68342. Accessed: Nov. 14, 2026. \[Online\]. Available: [GuardAgent](https://proceedings.mlr.press/v267/xiang25a.html).

\[14\] F. Jia, T. Wu, X. Qin, and A. Squicciarini, “The Task Shield: Enforcing task alignment to defend against indirect prompt injection in LLM agents,” in Proc. 63rd Annu. Meeting Assoc. Comput. Linguistics (Vol. 1: Long Papers), 2025, pp. 29680–29697, doi: 10.18653/v1/2025.acl-long.1435.

\[15\] H. Wang, C. M. Poskitt, and J. Sun, “AgentSpec: Customizable runtime enforcement for safe and reliable LLM agents,” in Proc. IEEE/ACM 48th Int. Conf. Softw. Eng. (ICSE), 2026, pp. 2938–2950, doi: 10.1145/3744916.3764546.

\[16\] T. Shi et al., “Progent: Securing AI agents with privilege control,” ver. 3, 2026, arXiv:2504.11703, doi: 10.48550/arXiv.2504.11703.

\[17\] S. Josefsson and I. Liusvaara, “Edwards-curve digital signature algorithm (EdDSA),” RFC 8032, Jan. 2017, doi: 10.17487/RFC8032.

\[18\] A. Rundgren, B. Jordan, and S. Erdtman, “JSON canonicalization scheme (JCS),” RFC 8785, Jun. 2020, doi: 10.17487/RFC8785.

\[19\] H. An et al., “IPIGuard: A novel tool dependency graph-based defense against indirect prompt injection in LLM agents,” in Proc. Conf. Empirical Methods Natural Lang. Process. (EMNLP), 2025, pp. 1023–1039, doi: 10.18653/v1/2025.emnlp-main.53.

\[20\] P. Wang et al., “AgentArmor: Enforcing program analysis on agent runtime trace to defend against prompt injection,” ver. 3, 2025, arXiv:2508.01249, doi: 10.48550/arXiv.2508.01249.

\[21\] Y. Wu, F. Roesner, T. Kohno, N. Zhang, and U. Iqbal, “IsolateGPT: An execution isolation architecture for LLM-based agentic systems,” in Proc. Netw. Distrib. Syst. Secur. Symp. (NDSS), 2025, doi: 10.14722/ndss.2025.241131.

\[22\] The gVisor Authors. “Security model.” gVisor Documentation. Accessed: Nov. 14, 2026. \[Online\]. Available: [gVisor security model](https://gvisor.dev/docs/architecture_guide/security/).

\[23\] Docker, Inc. “Docker Engine security.” Docker Docs. Accessed: Nov. 14, 2026. \[Online\]. Available: [Docker Engine security](https://docs.docker.com/engine/security/).

\[24\] Y. Zheng, Y. Hu, T. Yu, and A. Quinn, “AgentSight: System-level observability for AI agents using eBPF,” in Proc. 4th Workshop Practical Adoption Challenges ML Syst., 2025, pp. 110–115, doi: 10.1145/3766882.3767169.

\[25\] S. Wang, S. Zhu, and R. Li, “Runtime policy enforcement for MCP-based LLM agents,” Electronics, vol. 15, no. 13, Jun. 2026, Art. no. 2829, doi: 10.3390/electronics15132829.

\[26\] B. Laurie, E. Messeri, and R. Stradling, “Certificate transparency version 2.0,” RFC 9162, Dec. 2021, doi: 10.17487/RFC9162.

\[27\] C. Niu et al., “RAGTruth: A hallucination corpus for developing trustworthy retrieval-augmented language models,” in Proc. 62nd Annu. Meeting Assoc. Comput. Linguistics (Vol. 1: Long Papers), 2024, pp. 10862–10878, doi: 10.18653/v1/2024.acl-long.585.

\[28\] Y. Nir and A. Langley, “ChaCha20 and Poly1305 for IETF protocols,” RFC 8439, Jun. 2018, doi: 10.17487/RFC8439.

\[29\] AltaySec. “Guardian: LLM uygulamaları için güvenlik geçidi.” AltaySec. Accessed: Nov. 14, 2026. \[Online\]. Available: [AltaySec Guardian](https://altaysec.com.tr/urunler/guardian).

\[30\] snagcheol. “Kalkan—Turkish prompt injection guard.” Hugging Face, model card. Accessed: Nov. 14, 2026. \[Online\]. Available: [Kalkan](https://huggingface.co/snagcheol/kalkan-tr-injection-guard).

\[31\] halilneed. “Turkish prompt injection classifier.” Hugging Face, model card. Accessed: Nov. 14, 2026. \[Online\]. Available: [Turkish prompt injection classifier](https://huggingface.co/halilneed/turkish-prompt-injection-classifier).

\[32\] F. E. Yurtsevenler, “AltaySec Turkish LLM prompt injection dataset,” ver. 0.2, AltaySec, 2026. Accessed: Nov. 14, 2026. \[Online\]. Available: [AltaySec Turkish LLM prompt injection dataset](https://huggingface.co/datasets/AltaySec/turkish-llm-injection).

\[33\] AltaySec, “AltayDuel Transcripts,” Hugging Face, dataset. Accessed: Nov. 14, 2026. \[Online\]. Available: [AltayDuel Transcripts](https://huggingface.co/datasets/AltaySec/altayduel-transcripts).

\[34\] NAMAA-Space. “Ara-Prompt-Guard V1.” Hugging Face, model card. Accessed: Nov. 14, 2026. \[Online\]. Available: [Ara-Prompt-Guard V1](https://huggingface.co/NAMAA-Space/Ara-Prompt-Guard_V1).

\[35\] Y. Alrefaai. “InjectionGuard: Multilingual prompt injection defence.” May 2026. Accessed: Nov. 14, 2026. \[Online\]. Available: [InjectionGuard](https://www.yazanalrefaai.com/en/projects/injectionguard/).

\[36\] M. Nakatsugawa, “agentdojo-ja: Japanese localization of AgentDojo,” GitHub, software. Accessed: Nov. 14, 2026. \[Online\]. Available: [agentdojo-ja](https://github.com/masahiroid/agentdojo-ja).

\[37\] M. Nakatsugawa, “Japanese indirect prompt-injection probes,” ver. 0.1, Hugging Face, 2026. Accessed: Nov. 14, 2026. \[Online\]. Available: [Japanese indirect prompt-injection probes](https://huggingface.co/datasets/masahiroid/japanese-indirect-prompt-injection-probes).

\[38\] H. Zhao et al., “Qwen3Guard technical report,” 2025, arXiv:2510.14276, doi: 10.48550/arXiv.2510.14276.

\[39\] Protect AI, “LLM Guard: The security toolkit for LLM interactions,” GitHub, software. Accessed: Nov. 14, 2026. \[Online\]. Available: [LLM Guard](https://github.com/protectai/llm-guard).

\[40\] NVIDIA. “Guardrails configuration.” NVIDIA NeMo Guardrails Library Developer Guide. Accessed: Nov. 14, 2026. \[Online\]. Available: [Guardrails configuration](https://docs.nvidia.com/nemo/guardrails/latest/configure-guardrails/yaml-schema/guardrails-configuration).

\[41\] Microsoft, “Agent Governance Toolkit,” GitHub, software. Accessed: Nov. 14, 2026. \[Online\]. Available: [Agent Governance Toolkit](https://github.com/microsoft/agent-governance-toolkit).
# # 