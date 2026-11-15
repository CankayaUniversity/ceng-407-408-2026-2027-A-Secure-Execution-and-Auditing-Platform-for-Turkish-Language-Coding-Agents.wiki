# A Secure Execution and Auditing Platform for Turkish Language Coding Agents

## 1. Introduction

Large language models (LLMs) have extended AI-assisted software development beyond code generation. LLM-based coding agents can interpret natural language instructions, inspect software repositories, modify source code, and run commands. These capabilities raise concerns about whether agents remain within the scope of a task, access resources only as authorized, and execute operations that can be audited. Prompt injection in README files, source code comments, and tool outputs can influence an agent’s decisions. Unsafe actions can also result from errors during routine operation.

This literature review synthesizes findings from academic studies and examines existing systems for the secure execution and auditing of coding agents. It discusses prompt injection detection, task alignment, authorization, execution isolation, and auditability, with particular attention to the limitations of current research. It also considers the relevance of these findings to coding agents that follow Turkish instructions. Turkish’s agglutinative structure, variations in spelling and character use, and the use of English technical terms alongside Turkish may affect how well existing findings generalize to Turkish and mixed-language coding tasks.

## 2. Related Work

This section reviews existing research on security threats and defense mechanisms related to the secure execution and auditing of coding agents.

### 2.1 Security Risks in Coding Agents

Tool use exposes LLM agents to untrusted external content. Zhan et al.’s InjecAgent examines indirect prompt injection attacks that target tool-integrated agents, distinguishing between objectives involving direct harm and private data exfiltration. The benchmark extends security analysis beyond model responses by considering the consequences of actions induced through external content \[1\].

CodeIPI addresses coding-specific attack surfaces, including issue descriptions, code comments, README documents, and configuration files. Its combination of legitimate bug-fixing tasks and injected instructions distinguishes attack resistance from task completion \[2\]. QueryIPI investigates query-agnostic attacks through tool descriptions, demonstrating a different entry point from repository content \[3\]. Together, these resources cover distinct attack channels; their findings remain bounded by the agents, tasks, and attacker capabilities examined.

### 2.2 Prompt Injection Detection and Defense Mechanisms

Li et al.’s PIGuard addresses over-defense in prompt injection classifiers. Its NotInject dataset contains legitimate inputs with attack-related expressions, exposing false blocking associated with trigger-word bias. The proposed training approach seeks to reduce this bias, placing benign-input handling alongside attack detection as a central concern in classifier performance \[4\].

Hines et al.’s Spotlighting uses input transformations to distinguish untrusted content from authorized instructions \[5\]. Debenedetti et al.’s CaMeL instead separates control and data flows and applies capability-based policies to tool calls \[6\]. These approaches intervene at different levels: Spotlighting influences the model’s interpretation of input provenance, whereas CaMeL constrains execution through architectural controls. Their reported protection consequently depends on different assumptions about model behavior, trusted components, and permitted information flows.

### 2.3 Security in Turkish and Multilingual Settings

Aytaş et al. compare LLM responses to Turkish adversarial prompts and their English equivalents, identifying differences in harmful, harmless, and hallucinatory responses \[7\]. Deng et al. examine multilingual jailbreak behavior and introduce a safety adaptation approach based on multilingual training data \[8\]. These studies establish language as a relevant dimension of safety evaluation, although their response-based measures do not directly establish whether unauthorized file access or tool execution occurs.

TurkGuard provides Turkish input filtering through safe/unsafe classification before requests reach the protected model \[9\]. Deniz’s Turkish Conversation Prompt-Injection Dataset pairs attacks with legitimate requests containing similar security terminology, addressing the distinction between malicious intent and benign vocabulary \[10\]. TurkGuard covers multiple harmful-content categories, while Deniz’s examples are synthetic and curated. Their findings therefore concern specific classification settings rather than comprehensive security across coding-agent workflows.

### 2.4 Supervisor Agents and Runtime Monitoring

Xiang et al.’s GuardAgent translates natural-language security requirements into a monitoring plan and executable guard code \[11\]. Jia et al.’s Task Shield takes a task-alignment perspective, checking whether instructions and tool calls contribute to the user’s stated objective. Its AgentDojo experiments consider attack resistance together with task utility \[12\]. The two approaches differ in their primary focus: enforcing expressed security requirements and assessing the relationship between actions and user goals.

Wang, Poskitt, and Sun’s AgentSpec expresses runtime constraints through triggers, conditions, and enforcement mechanisms, with applications including code execution \[13\]. Across these studies, supervision ranges from interpreting requirements to checking task alignment and enforcing explicit rules. Their guarantees depend on the information available to the monitoring component and the correctness of its decisions or generated rules; successful enforcement does not independently establish that the underlying requirement was interpreted correctly.

### 2.5 Authorization and Cryptographic Permits

Shi et al.’s Progent represents privileges as symbolic policies over tool names and arguments and checks tool calls deterministically. The reviewed version also distinguishes privilege-restricting policy updates from privilege-expanding changes \[14\]. CaMeL applies capability-based controls to tool calls and information flows \[6\]. Both approaches separate an agent’s generation of an operation from the authority required to execute it.

RFC 8032 specifies EdDSA, including Ed25519, providing a technical basis for verifying signed data against a public key \[15\]. RFC 8785 defines canonical JSON representation for repeatable hashing and signing \[16\]. These specifications address cryptographic verification and data representation rather than the complete authorization lifecycle. A valid signature does not independently establish policy compliance, expiry status, or single use, and canonicalization does not establish the semantic correctness of the signed content.

### 2.6 Graph-Based Security Mechanisms

An et al.’s IPIGuard represents task execution through a planned Tool Dependency Graph. By separating action planning from interaction with untrusted content, the approach restricts the influence of injected instructions on subsequent tool invocations \[17\]. Its focus is the dependency structure established before the agent encounters external data.

AgentArmor represents runtime traces through control-flow and data-flow relationships and applies program analysis to enforce security policies \[18\]. Whereas IPIGuard constrains execution through planned dependencies, AgentArmor analyzes structured relationships within execution traces. Both extend security analysis beyond isolated tool calls by examining how earlier operations and retrieved information influence later actions.

### 2.7 Secure Code Execution and Sandbox Isolation

Wu et al.’s IsolateGPT separates third-party LLM applications into execution environments and mediates their interactions through controlled interfaces. The study examines isolation as an architectural response to security and privacy risks arising from unrestricted application interactions \[19\]. Its application-level architecture does not constitute direct evidence for the security of a particular container runtime.

At the operating-system level, gVisor’s security model addresses the host-kernel attack surface exposed to untrusted userspace code \[20\]. Docker documentation describes namespaces, cgroups, capabilities, daemon exposure, and configuration as relevant security factors \[21\]. These resources associate isolation with specific mechanisms and deployment assumptions. Such isolation is distinct from task alignment: restricting access to resources does not establish that operations on accessible resources serve the user’s intended objective.

### 2.8 Secure Logging and Explainable Auditing

Zheng et al.’s AgentSight correlates high-level agent interactions with low-level system events through eBPF-based monitoring, connecting stated intent with observable system effects \[22\]. Wang et al.’s MCP runtime policy enforcement approach combines tool-call checks with SHA-256 hash-chained audit logs \[23\]. The latter examines record modification and interior deletion but identifies tail truncation as a limitation requiring additional safeguards. These studies distinguish behavioral observability from cryptographic protection of recorded evidence.

RFC 9162 describes Merkle consistency proofs and signed tree heads for auditable, append-only Certificate Transparency logs \[24\], while RFC 8439 specifies ChaCha20-Poly1305 authenticated encryption for content protection \[25\]. Neither mechanism independently proves that recorded events occurred. Explanation accuracy introduces another distinction: Niu et al.’s RAGTruth documents unsupported and contradictory statements in retrieval-augmented responses \[26\]. Consequently, log confidentiality, sequence integrity, event provenance, and the faithfulness of generated explanations represent separate properties within the literature.

## 3. Related Systems, Models, and Evaluation Resources

This section reviews Turkish-focused security systems and evaluation resources, approaches developed for other languages, and general-purpose tools for LLM security.

### 3.1 Turkish-Language Security Systems and Resources

Turkish-focused security systems mainly address prompt injection, harmful content classification, and linguistic variation. AltaySec Guardian’s product documentation describes a security gateway with prompt injection and jailbreak detection, sensitive data masking, policy enforcement for agent actions, and audit logging. It also reports checks for Turkish’s agglutinative structure and mixed Turkish–English usage. These features describe the gateway’s advertised scope, and its security performance requires independent evaluation \[27\]. Among Turkish prompt injection classifiers, Kalkan uses mDeBERTa-v3-base \[28\], while Turkish Prompt Injection Classifier assesses attack detection and false blocking with BERTurk- and mmBERT-based versions \[29\]. Both classifiers warrant further evaluation on long project documents, mixed-language content, and previously unseen attacks.

Aytaş et al.’s TurkGuard classifies Turkish user inputs as safe or unsafe before they reach the main model \[9\]. TurkGuard and Task Shield apply checks at different stages of agent operation. TurkGuard screens incoming text, while Task Shield assesses whether proposed tool calls align with the user’s task \[12\]. AltaySec’s Turkish LLM Prompt Injection Dataset \[30\] and AltayDuel Transcripts \[31\], together with Enes Deniz’s Turkish Conversation Prompt-Injection Dataset \[10\], provide resources for evaluating attack examples, multi-turn interactions, and legitimate inputs that resemble attacks. Many of these resources focus on text classification or model responses. Evaluating coding agents during actual file operations and tool calls requires additional scenarios.

### 3.2 Systems and Resources for Other Languages

Ara-Prompt-Guard V1 adapts Meta Llama Prompt Guard 2 for Arabic prompt injection and jailbreak detection using translated data and Arabic-specific examples. Its V1 model card leaves its comparative performance unquantified \[32\]. InjectionGuard is an Arabic–English prototype that combines Unicode and HTML sanitization, heuristic rules, and spotlighting. Its initial evaluation covers 20 attack examples, which limits generalization \[33\]. AgentDojo-ja is an unofficial Japanese adaptation of AgentDojo for evaluating tool-using agents and their effects on the environment \[34\]. Japanese Indirect Prompt-Injection Probes provides 60 tests covering factors such as politeness, writing form, fake system markers, and attack placement. The tests measure whether an embedded instruction elicits a harmless verification code. Assessing harm from actual tool use requires a separate evaluation \[35\]. Qwen3Guard reports support for 119 languages and dialects, including Chinese. Its Generative version classifies inputs and outputs, and its Stream version monitors generation at the token level. The reported coverage describes language support, while performance across languages and safeguards for tool authorization and execution isolation require separate evidence \[36\].

Among general-purpose tools, Protect AI LLM Guard provides modular input and output scanners for prompt injection, sensitive information, and content safety. Tool authorization and execution isolation require additional controls \[37\]. NVIDIA NeMo Guardrails supports checks through Input, Retrieval, Dialog, Execution, and Output rails. Its Execution rails can check tool and action calls before and after execution, with protection depending on the configured rules and checks \[38\]. Microsoft Agent Governance Toolkit combines policy enforcement, agent identity, execution isolation, and audit logging. Its documentation describes per-operation policy decisions, trust relationships, and tamper-evident logs. Because the components are optional, security coverage depends on the selected modules, policy configuration, and execution environment. Effectiveness across coding tasks requires independent evaluation \[39\].

## 4. Conclusions

This literature review examined academic studies, security models, and existing systems addressing prompt injection detection, task alignment, policy-based authorization, operation dependencies, execution isolation, and secure logging in LLM-based coding agents. The reviewed approaches indicate that malicious-content detection alone is insufficient: agent decisions, tool calls, and executed operations involve distinct security requirements. Differences in tasks, languages, threat assumptions, and experimental conditions also limit direct comparisons between reported results. These findings motivate a layered platform combining complementary controls, with their security contributions and effects on task performance evaluated on Turkish and mixed-language coding tasks.







## 5. References

\[1\] Q. Zhan, Z. Liang, Z. Ying, and D. Kang, “InjecAgent: Benchmarking indirect prompt injections in tool-integrated large language model agents,” in *Findings Assoc. Comput. Linguistics: ACL 2024*, 2024, pp. 10471–10506, doi: [10.18653/v1/2024.findings-acl.624](https://doi.org/10.18653/v1/2024.findings-acl.624).

\[2\] Inspect Evals contributors. “CodeIPI: Indirect prompt injection for coding agents.” Inspect Evals, GitHub. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://github.com/UKGovernmentBEIS/inspect_evals/blob/main/src/inspect_evals/ipi_coding_agent/README.md](https://github.com/UKGovernmentBEIS/inspect_evals/blob/main/src/inspect_evals/ipi_coding_agent/README.md)

\[3\] Y. Xie *et al.*, “QueryIPI: Query-agnostic indirect prompt injection on coding agents,” ver. 3, 2026, arXiv:2510.23675, doi: [10.48550/arXiv.2510.23675](https://doi.org/10.48550/arXiv.2510.23675).

\[4\] H. Li, X. Liu, N. Zhang, and C. Xiao, “PIGuard: Prompt injection guardrail via mitigating overdefense for free,” in *Proc. 63rd Annu. Meeting Assoc. Comput. Linguistics (Vol. 1: Long Papers)*, 2025, pp. 30420–30437, doi: [10.18653/v1/2025.acl-long.1468](https://doi.org/10.18653/v1/2025.acl-long.1468).

\[5\] K. Hines, G. Lopez, M. Hall, F. Zarfati, Y. Zunger, and E. Kiciman, “Defending against indirect prompt injection attacks with spotlighting,” 2024, arXiv:2403.14720, doi: [10.48550/arXiv.2403.14720](https://doi.org/10.48550/arXiv.2403.14720).

\[6\] E. Debenedetti *et al.*, “Defeating prompt injections by design,” ver. 2, 2025, arXiv:2503.18813, doi: [10.48550/arXiv.2503.18813](https://doi.org/10.48550/arXiv.2503.18813).

\[7\] Ö. Aytaş, T. Şen, B. Diri, G. Biricik, and M. A. Bayram, “Benchmarking prompt injection attacks on LLMs: Turkish vulnerability assessment and English comparative analysis,” *Appl. Sci.*, vol. 16, no. 13, Jul. 2026, Art. no. 6740, doi: [10.3390/app16136740](https://doi.org/10.3390/app16136740).

\[8\] Y. Deng, W. Zhang, S. J. Pan, and L. Bing, “Multilingual jailbreak challenges in large language models,” in *Proc. 12th Int. Conf. Learn. Represent. (ICLR)*, 2024. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://openreview.net/forum?id=vESNKdEMGp](https://openreview.net/forum?id=vESNKdEMGp)

\[9\] Ö. Aytaş, M. A. Bayram, T. Şen, B. Diri, and G. Biricik, “Mitigating security vulnerabilities in open-source large language models via a supervisor agent architecture,” in *Proc. 7th Int. Conf. Comput. Linguistics Bulgaria (CLIB)*, Sofia, Bulgaria, 2026, pp. 24–31. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://dcl.bas.bg/clib/proceedings/](https://dcl.bas.bg/clib/proceedings/)

\[10\] E. Deniz, “Turkish conversation prompt-injection dataset,” ver. 1.0.2, 2026. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://huggingface.co/datasets/3nesdeniz/turkish-conversation-prompt-injection](https://huggingface.co/datasets/3nesdeniz/turkish-conversation-prompt-injection)

\[11\] Z. Xiang *et al.*, “GuardAgent: Safeguard LLM agents via knowledge-enabled reasoning,” in *Proc. 42nd Int. Conf. Mach. Learn.*, ser. Proceedings of Machine Learning Research, vol. 267, 2025, pp. 68316–68342. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://proceedings.mlr.press/v267/xiang25a.html](https://proceedings.mlr.press/v267/xiang25a.html)

\[12\] F. Jia, T. Wu, X. Qin, and A. Squicciarini, “The Task Shield: Enforcing task alignment to defend against indirect prompt injection in LLM agents,” in *Proc. 63rd Annu. Meeting Assoc. Comput. Linguistics (Vol. 1: Long Papers)*, 2025, pp. 29680–29697, doi: [10.18653/v1/2025.acl-long.1435](https://doi.org/10.18653/v1/2025.acl-long.1435).

\[13\] H. Wang, C. M. Poskitt, and J. Sun, “AgentSpec: Customizable runtime enforcement for safe and reliable LLM agents,” in *Proc. IEEE/ACM 48th Int. Conf. Softw. Eng. (ICSE)*, 2026, pp. 2938–2950, doi: [10.1145/3744916.3764546](https://doi.org/10.1145/3744916.3764546).

\[14\] T. Shi *et al.*, “Progent: Securing AI agents with privilege control,” ver. 3, 2026, arXiv:2504.11703, doi: [10.48550/arXiv.2504.11703](https://doi.org/10.48550/arXiv.2504.11703).

\[15\] S. Josefsson and I. Liusvaara, “Edwards-curve digital signature algorithm (EdDSA),” RFC 8032, Jan. 2017, doi: [10.17487/RFC8032](https://doi.org/10.17487/RFC8032).

\[16\] A. Rundgren, B. Jordan, and S. Erdtman, “JSON canonicalization scheme (JCS),” RFC 8785, Jun. 2020, doi: [10.17487/RFC8785](https://doi.org/10.17487/RFC8785).

\[17\] H. An *et al.*, “IPIGuard: A novel tool dependency graph-based defense against indirect prompt injection in LLM agents,” in *Proc. Conf. Empirical Methods Natural Lang. Process. (EMNLP)*, 2025, pp. 1023–1039, doi: [10.18653/v1/2025.emnlp-main.53](https://doi.org/10.18653/v1/2025.emnlp-main.53).

\[18\] P. Wang *et al.*, “AgentArmor: Enforcing program analysis on agent runtime trace to defend against prompt injection,” ver. 3, 2025, arXiv:2508.01249, doi: [10.48550/arXiv.2508.01249](https://doi.org/10.48550/arXiv.2508.01249).

\[19\] Y. Wu, F. Roesner, T. Kohno, N. Zhang, and U. Iqbal, “IsolateGPT: An execution isolation architecture for LLM-based agentic systems,” in *Proc. Netw. Distrib. Syst. Secur. Symp. (NDSS)*, 2025, doi: [10.14722/ndss.2025.241131](https://doi.org/10.14722/ndss.2025.241131).

\[20\] The gVisor Authors. “Security model.” gVisor Documentation. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://gvisor.dev/docs/architecture_guide/security/](https://gvisor.dev/docs/architecture_guide/security/)

\[21\] Docker, Inc. “Docker Engine security.” Docker Docs. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://docs.docker.com/engine/security/](https://docs.docker.com/engine/security/)

\[22\] Y. Zheng, Y. Hu, T. Yu, and A. Quinn, “AgentSight: System-level observability for AI agents using eBPF,” in *Proc. 4th Workshop Practical Adoption Challenges ML Syst.*, 2025, pp. 110–115, doi: [10.1145/3766882.3767169](https://doi.org/10.1145/3766882.3767169).

\[23\] S. Wang, S. Zhu, and R. Li, “Runtime policy enforcement for MCP-based LLM agents,” *Electronics*, vol. 15, no. 13, Jun. 2026, Art. no. 2829, doi: [10.3390/electronics15132829](https://doi.org/10.3390/electronics15132829).

\[24\] B. Laurie, E. Messeri, and R. Stradling, “Certificate transparency version 2.0,” RFC 9162, Dec. 2021, doi: [10.17487/RFC9162](https://doi.org/10.17487/RFC9162).

\[25\] Y. Nir and A. Langley, “ChaCha20 and Poly1305 for IETF protocols,” RFC 8439, Jun. 2018, doi: [10.17487/RFC8439](https://doi.org/10.17487/RFC8439).

\[26\] C. Niu *et al.*, “RAGTruth: A hallucination corpus for developing trustworthy retrieval-augmented language models,” in *Proc. 62nd Annu. Meeting Assoc. Comput. Linguistics (Vol. 1: Long Papers)*, 2024, pp. 10862–10878, doi: [10.18653/v1/2024.acl-long.585](https://doi.org/10.18653/v1/2024.acl-long.585).

\[27\] AltaySec. “Guardian: LLM uygulamaları için güvenlik geçidi.” AltaySec. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://altaysec.com.tr/urunler/guardian](https://altaysec.com.tr/urunler/guardian)

\[28\] snagcheol. “Kalkan—Turkish prompt injection guard.” Hugging Face, model card. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://huggingface.co/snagcheol/kalkan-tr-injection-guard](https://huggingface.co/snagcheol/kalkan-tr-injection-guard)

\[29\] halilneed. “Turkish prompt injection classifier.” Hugging Face, model card. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://huggingface.co/halilneed/turkish-prompt-injection-classifier](https://huggingface.co/halilneed/turkish-prompt-injection-classifier)

\[30\] F. E. Yurtsevenler, “AltaySec Turkish LLM prompt injection dataset,” ver. 0.2, AltaySec, 2026. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://huggingface.co/datasets/AltaySec/turkish-llm-injection](https://huggingface.co/datasets/AltaySec/turkish-llm-injection)

\[31\] AltaySec, “AltayDuel Transcripts,” Hugging Face, dataset. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://huggingface.co/datasets/AltaySec/altayduel-transcripts](https://huggingface.co/datasets/AltaySec/altayduel-transcripts)

\[32\] NAMAA-Space. “Ara-Prompt-Guard V1.” Hugging Face, model card. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://huggingface.co/NAMAA-Space/Ara-Prompt-Guard_V1](https://huggingface.co/NAMAA-Space/Ara-Prompt-Guard_V1)

\[33\] Y. Alrefaai. “InjectionGuard: Multilingual prompt injection defence.” May 2026. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://www.yazanalrefaai.com/en/projects/injectionguard/](https://www.yazanalrefaai.com/en/projects/injectionguard/)

\[34\] M. Nakatsugawa, “agentdojo-ja: Japanese localization of AgentDojo,” GitHub, software. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://github.com/masahiroid/agentdojo-ja](https://github.com/masahiroid/agentdojo-ja)

\[35\] M. Nakatsugawa, “Japanese indirect prompt-injection probes,” ver. 0.1, Hugging Face, 2026. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://huggingface.co/datasets/masahiroid/japanese-indirect-prompt-injection-probes](https://huggingface.co/datasets/masahiroid/japanese-indirect-prompt-injection-probes)

\[36\] H. Zhao *et al.*, “Qwen3Guard technical report,” 2025, arXiv:2510.14276, doi: [10.48550/arXiv.2510.14276](https://doi.org/10.48550/arXiv.2510.14276).

\[37\] Protect AI, “LLM Guard: The security toolkit for LLM interactions,” GitHub, software. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://github.com/protectai/llm-guard](https://github.com/protectai/llm-guard)

\[38\] NVIDIA. “Guardrails configuration.” *NVIDIA NeMo Guardrails Library Developer Guide*. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://docs.nvidia.com/nemo/guardrails/latest/configure-guardrails/yaml-schema/guardrails-configuration](https://docs.nvidia.com/nemo/guardrails/latest/configure-guardrails/yaml-schema/guardrails-configuration)

\[39\] Microsoft, “Agent Governance Toolkit,” GitHub, software. Accessed: Nov. 14, 2026. \[Online\]. Available: [https://github.com/microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit)