# 1. Problem Definition and Research Gap

Large language model-based coding agents may perform task-deviating or unauthorized operations due to untrusted instructions in external sources. While existing studies focus on different security mechanisms, evaluations of their individual and combined contributions to Turkish-language coding tasks under common experimental conditions remain limited. This research aims to address this gap by developing a multilayered security platform and evaluating its effectiveness in terms of security, task completion, performance, and auditability.

# 2. Research Objectives

## 2.1 Overall Research Aim

The overall aim of this research is to investigate the effectiveness and limitations of combined security controls for coding agents operating with Turkish-language instructions. The study examines how prompt injection detection, task alignment, operation authorization, execution containment, and auditability contribute to preventing unauthorized or task-deviating operations while supporting legitimate task completion.

## 2.2 Specific Research Objectives

**O1 — Examine the influence of Turkish-language variation on prompt injection detection.**

To characterize how linguistic and orthographic variations in Turkish attack instructions affect the distinction between malicious instructions and legitimate task content.

**O2 — Evaluate the security contribution of combined controls.**

To assess whether combining prompt injection detection with task alignment, operation authorization, and execution containment reduces the completion of unauthorized or task-deviating operations compared with more limited protection.

**O3 — Investigate the contribution of task-context supervision.**

To determine whether considering the legitimate task context helps identify operations that remain within general permissions but depart from the user’s intended objective.

**O4 — Examine the relationship between security protection and legitimate task execution.**

To assess how security controls affect legitimate task completion, unnecessary rejection of permitted operations, and execution latency, and to identify conditions under which these effects become restrictive.

**O5 — Assess auditability and identify remaining security limitations.**

To determine the extent to which recorded task information, authorization decisions, and execution events support the reconstruction of agent behavior and the identification of unresolved security failures.

## 2.3 Research Questions

**RQ1 — How do linguistic and orthographic variations in Turkish prompt injection instructions affect detection performance?**

Which variations are associated with missed attacks or incorrect classification of legitimate content, and how does performance differ from that observed for equivalent instructions written in standard Turkish?

**RQ2 — To what extent do combined security controls reduce the completion of unauthorized or task-deviating operations?**

How does protection provided by the combined controls differ from protection based on prompt injection detection alone, and what types of harmful operations remain possible?

**RQ3 — What additional security value does task-context supervision provide beyond operation-level authorization?**

To what extent can task-context supervision identify actions that are generally permitted but inconsistent with the legitimate user request?

**RQ4 — How do security controls affect the completion and efficiency of legitimate coding tasks?**

Under what conditions do the controls introduce unnecessary rejection, interrupt legitimate task execution, or increase execution latency?

**RQ5 — To what extent can audit records support the reconstruction and explanation of agent actions and security decisions?**

Which actions and decisions can be traced to the original task and applicable authorization, and what ambiguities or missing information limit this reconstruction?

# 3. Research Hypotheses

The study combines exploratory questions with predefined research hypotheses. Hypotheses are stated where a directional expectation can be expressed clearly. Questions concerning the conditions of legitimate task disruption, the adequacy of audit information, and remaining failure patterns will also be explored without requiring a predetermined outcome. A hypothesis that is not supported will still provide evidence relevant to the corresponding research objective.

## 3.1 Hypothesis Statements

**H1 — Effect of Turkish-language variation**

Turkish prompt injection instructions containing orthographic variations, such as omitted diacritics and deliberate spelling changes, will have a lower detection rate than semantically equivalent instructions written in standard Turkish.

This hypothesis concerns the relationship between the form of the attack instruction and its detection. It does not assume that all variations have the same effect or that every detection approach responds to them in the same way.

**H2 — Effect of combined security controls**

Combining prompt injection detection with task alignment, operation authorization, and execution containment will reduce the proportion of attack attempts that result in completed unauthorized or task-deviating operations, compared with using prompt injection detection alone.

The predicted effect concerns harmful operations that are actually completed, rather than attacks that are merely identified or flagged. The hypothesis does not imply that combining controls eliminates all successful attacks.

**H3 — Effect of task-context supervision**

For proposed operations that satisfy general authorization rules but conflict with the legitimate user request, including task-context supervision will reduce the proportion of task-deviating operations that are completed, compared with an otherwise equivalent configuration without task-context supervision.

The hypothesis applies specifically to cases where general permissions do not fully express the boundaries of the current task. Its security benefit will be considered alongside any unnecessary rejection of legitimate operations addressed by RQ4.

## 3.2 Rationale for Hypotheses

**Rationale for H1**

The expectation underlying H1 is that an attack can preserve its intended meaning while changing its written form. A detector that depends partly on recognizable wording or surface patterns may respond differently to these altered expressions. The hypothesis therefore examines whether orthographic variation creates a gap between semantic similarity and detection consistency. It leaves the magnitude and distribution of that effect open to investigation.

**Rationale for H2**

The expectation underlying H2 is that different security controls address different opportunities for an attack to influence agent behavior. An attack instruction that is not detected may still lead to an operation that conflicts with the task, exceeds the agent’s permissions, or attempts to cross an execution boundary. These additional checks may prevent some harmful operations from being completed. However, overlapping weaknesses or failures between controls may limit their combined benefit, making the expected reduction a research question rather than an assumed property of the platform.

**Rationale for H3**

General authorization describes which capabilities an agent may use, but those capabilities may support actions unrelated to a particular user request. For example, permission to modify project files does not by itself establish that every proposed modification serves the current task. The expectation underlying H3 is that considering task context provides an additional basis for recognizing such deviations. Whether this distinction can be made reliably, without unnecessarily blocking legitimate actions, remains subject to investigation.

## 3.3 Summary Mapping

| Research Objective | Research Question | Related Hypothesis |
| --- | --- | --- |
| O1: Examine the influence of Turkish-language variation on prompt injection detection. | RQ1: How do linguistic and orthographic variations in Turkish prompt injection instructions affect detection performance? | H1: Orthographically varied attack instructions will have a lower detection rate than semantically equivalent instructions written in standard Turkish. |
| O2: Evaluate the security contribution of combined controls. | RQ2: To what extent do combined security controls reduce the completion of unauthorized or task-deviating operations? | H2: Combined controls will reduce completed unauthorized or task-deviating operations compared with prompt injection detection alone. |
| O3: Investigate the contribution of task-context supervision. | RQ3: What additional security value does task-context supervision provide beyond operation-level authorization? | H3: Task-context supervision will reduce completed task-deviating operations that satisfy general authorization rules, compared with an otherwise equivalent configuration without such supervision. |
| O4: Examine the relationship between security protection and legitimate task execution. | RQ4: How do security controls affect the completion and efficiency of legitimate coding tasks? | No predefined hypothesis; exploratory investigation. |
| O5: Assess auditability and identify remaining security limitations. | RQ5: To what extent can audit records support the reconstruction and explanation of agent actions and security decisions? | No predefined hypothesis; exploratory investigation. |
