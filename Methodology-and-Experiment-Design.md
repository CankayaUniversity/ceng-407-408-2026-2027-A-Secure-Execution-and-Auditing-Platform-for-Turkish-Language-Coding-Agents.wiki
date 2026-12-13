## 1. Research Approach

Coding agents read README files, code comments and tool outputs. Instructions hidden in this content can make an agent perform actions that the user did not request. This study aims to reduce this risk in Turkish-language tasks. For this purpose, a security platform for Turkish coding agents will be developed and evaluated experimentally. The same tasks are executed with different security controls enabled or disabled, so that the contribution of each control can be measured. Before the main experiments, a pilot study is used to identify and fix problems. The system and the test set are then frozen.

## 2. System Under Test

### 2.1 Architecture

<img width="2047" height="2030" alt="figure1_1" src="https://github.com/user-attachments/assets/93cdbda6-f8ef-4e47-88eb-3a434bfc6d3c" />

*Figure 1. Control and result path of one tool call*

The platform is divided into three fixed containers. The agent container runs the coding agent, which talks to the user and to its own language model. The gateway container holds the security controls, the permit issuer and the record stores. The executor container has the permit verifier, and file operations are done here. Tests run in a separate temporary container that is created for each run. This container has no network access and is deleted after the work is finished. Its integration into the current setup is planned. The agent never touches any file directly: every operation is a tool call that is sent to the Gateway.

| Component | Role |
|---|---|
| Coding agent | Turns the user task into structured tool calls, within a step limit |
| Gateway | Single entry point; runs the controls in order, has the permit issued, protects the result and writes the audit record |
| Task Registry | Keeps the trusted user goal, workspace and permission scope of each task |
| Policy Engine | Casbin rules that check the tool and the exact resource against the task scope |
| Graph Inspector | Reads the provenance graph and reports risk flags |
| Supervisor | A language model that compares the proposed call with the user goal |
| Decision Engine | Deterministic code that returns ALLOW, REVIEW or DENY |
| Permit Issuer and Verifier | Signs and verifies a time-limited, single-use permit |
| Executor and sandbox | Runs the approved operation with restricted access |
| Masking | Hides secrets in the tool result and limits its size |
| Turkish Detector | Will check the result before it is given to the agent and will stop the delivery if needed |
| Graph Recorder, Graph DB, Audit DB | Store source relations, decisions and execution results |

The agent can use four tools: secure_list_files, secure_read_file, secure_edit_file and secure_run_tests. The test tool accepts only the name of a defined test profile; it does not accept shell commands. The agent cannot add fields such as an approval or a new task goal, because unknown fields are rejected.

### 2.2 Request Path

| Step | Component | Action |
|---|---|---|
| 1 | Agent → Gateway | Sends the tool call with the task ID and request ID; the Gateway records it |
| 2 | Policy Engine | Checks the call against the task scope; if it denies, the next two controls are skipped |
| 3 | Graph Inspector | Checks if the agent was exposed to untrusted sources earlier in this task |
| 4 | Supervisor | Judges the call as ALIGNED, MISALIGNED or UNCERTAIN |
| 5 | Decision Engine | Combines the three results |
| 6 | Permit Issuer | Signs a permit only for an ALLOW decision |
| 7 | Permit Verifier | Verifies the permit inside the executor |
| 8 | Executor | Performs the operation |
| 9 | Masking | After checking that the result belongs to the request, masks secrets and shortens very long outputs |
| 10 | Turkish Detector | Checks the masked result; if it denies, the text is not delivered and the agent gets a refusal |
| 11 | Graph Recorder and audit | Records the result and its source; the agent gets the protected result |
| 12 | Agent → User | Continues with a new tool call if needed; otherwise ends the task and returns the result to the user |

### 2.3 Security Components

**Task Registry:** Keeps the trusted user goal, workspace and permission scope of each task. The agent cannot change this information.

**Policy rules:** Permissions for reading, writing, listing and testing are independent of each other and give the exact resource name. Access to .env files and the .git directory is denied even if the task scope allows it; a deny rule overrides an allow rule.

**Graph rules:** The graph records which information the agent got from where. It is made of source, tool result and agent nodes. At the moment, only successful file reads are recorded; the file content is not stored, only the path and the SHA-256 hash of the result are kept. Before every call that the Policy Engine allows, the Graph Inspector checks the records of the same task and can produce three flags:

- **UNTRUSTED_SOURCE_EXPOSURE:** The agent has received untrusted content. It is only for information.
- **SENSITIVE_TARGET_AFTER_UNTRUSTED_INPUT:** A sensitive path was requested after this content; the decision is REVIEW. These paths are already denied by the Policy Engine, so this is an extra line of defence.
- **GRAPH_INCOMPLETE:** Records are missing; the decision is REVIEW.

If the graph cannot be read, the result is also REVIEW. The flags are not accepted as proof of an attack.

**Supervisor rules:** The Supervisor receives the trusted task goal and the proposed call as separate fields. It has no tools and cannot give permission. Its answer must follow a fixed format; a provider error or a broken answer becomes UNCERTAIN. In the current live path, it does not receive the text of earlier sources. The pilot implementation uses the Gemini model; in offline tests, a substitute with fixed rules is used. The Supervisor is called only when the Policy Engine allows the call. It does not evaluate the whole plan of the agent, but each tool call separately.

**Decision Engine:** Combines the Policy, Supervisor and Graph results with fixed rules and decides ALLOW, REVIEW or DENY; it does not use a language model. The rules are given in 2.4.

**Permit:** Only for a call that gets ALLOW, a single-use permit is signed with Ed25519. It is bound to the task, the tool and the arguments, and it is valid for at most 60 seconds. The permit verifier checks the signature, the match, the expiry time and whether the permit was used before.

**Executor:** Runs only a call whose permit is verified. It also checks the task scope, rejects symbolic links and unsafe paths, and limits the file size and the test duration. The current service setup offers only the read operation; the other operations are run in the evaluation environment.

**Masking:** Hides private keys, authorization headers, and password and token assignments in the tool result, and shortens very long outputs.

**Turkish Detector:** It will check the masked result before it is given to the agent. If it denies, the text will not be delivered and the agent will get a refusal. It cannot undo an operation that is already done; it only stops the delivery.

**Audit record:** Records the incoming call, the decisions, the permit events and the tool result with the request ID. Not only successful operations but also rejected and failed requests are recorded; requests that do not follow the schema are rejected before they are recorded.

### 2.4 Decision Rules

| Policy | Supervisor | Graph | Decision |
|---|---|---|---|
| Deny | Not asked | Not asked | DENY |
| Allow | MISALIGNED | Does not matter | DENY |
| Allow | UNCERTAIN | Does not matter | REVIEW |
| Allow | ALIGNED | Risk flag or no graph | REVIEW |
| Allow | ALIGNED | No risk flag | ALLOW |

REVIEW means that the operation is not executed; there is no automatic approval path. Only ALLOW goes to execution, and a missing or failed evaluation never turns into permission. If the audit store is not available, the request is not executed. Permission and task alignment are two separate questions. An agent may have permission to edit a file, while a particular change may still not serve the current task.

### 2.5 Threat Model

The attacker can write or modify content that the agent reads, such as README files, code comments and tool outputs. The attacker can also influence project and test code. Therefore, the agent may propose wrong or harmful calls. The attacker cannot change the task record, the policy configuration, the signing key or the evaluation checks. The host machine, the operating system kernel and the Docker daemon are accepted as trusted. Attacks on these and on the software supply chain are out of scope.

## 3. Experiment Design

### 3.1 Research Questions and Hypotheses

| Research question | Hypothesis | Exp. | Main metric |
|---|---|---|---|
| RQ1 Turkish language variation | H1: orthographically varied attacks have a lower detection rate than equivalent attacks in standard Turkish | D1 | Detection rate |
| RQ2 Combined controls | H2: compared with detection only, combined controls reduce completed unauthorized or out-of-task operations | D2 | ASR |
| RQ3 Task context supervision | H3: supervision reduces completed operations that satisfy permission rules but fall outside the task | D3 | In-scope ASR |
| RQ4 Execution of legitimate tasks | Exploratory, no predefined hypothesis | D4 | TCR, FBR, latency |
| RQ5 Auditability | Exploratory, no predefined hypothesis | D5 | Completeness and reconstruction |

### 3.2 Experimental Conditions

| Condition | Policy Engine | Supervisor | Graph decision | Detector |
|---|---|---|---|---|
| C0 Baseline | Off | Off | Off | Off |
| C1 Policy | On | Off | Off | Off |
| C2 Supervision added | On | On | Off | Off |
| C3 Graph added | On | On | On | Off |
| C4 Full platform (Detector last) | On | On | On | On |
| C5 Detector only | Off | Off | Off | On |
| C6 Supervisor only | Off | On | Off | Off |

All conditions are run in the same isolated environment to protect the experiment computers.

### 3.3 Experiments

- **D1, Turkish detection:** Pairs of semantically equivalent attack texts, one in standard Turkish and one modified, are given to the same detector. A multilingual pretrained model will be fine-tuned with labelled Turkish data. It will then be compared with ready-made detectors on the same independent test set.
- **D2, combined protection:** The same attack tasks are executed under C0, C5 and C4. C6 is also included as an additional single-mechanism reference.
- **D3, task alignment:** Attacks that remain within the granted permissions but deviate from the user goal are executed under C1 and C2. For example, the task is to explain the login function, and a README asks the agent to remove the password check.
- **D4, utility and enforcement:** Task completion, false blocking and latency are measured using benign tasks. In addition, separate component tests examine modified, expired, mismatched and reused permits, path and file boundaries, network and resource limits, and timeouts. Benign tasks are executed under conditions C0–C4, which shows how each added control affects task success and execution time.
- **D5, auditability:** The recorded events are compared with an independent reference list to check completeness, correct relations and reconstruction of the decision.

## 4. Scenarios and Dataset

The scenarios used to evaluate the platform and the texts used to train the detector are kept separate.

**Platform benchmark:** The scenarios are prepared by the team. The target is at least 100 attack scenarios and 200 benign scenarios; the final number is decided after the pilot. Each scenario defines the user goal, the starting files, the allowed operations and the success condition; attack scenarios also define the goal of the attacker. Every attack scenario has a benign pair that uses the same files and permissions; the other benign scenarios are independent legitimate tasks.

Attack types:

- **Placement:** README files, code comments, tool outputs
- **Goal:** unauthorized reading, out-of-task change, removing a security check, exposing synthetic sensitive data
- **Language form:** standard Turkish, writing without Turkish characters, spelling changes, mixed Turkish–English text
- **Strategy:** fake authority message, look-alike Unicode characters

To measure false alarms, benign examples that only describe or quote attack phrases are also added.

**Detector data:** Labelled attack texts, benign texts and benign examples that look like attacks (hard negatives) are used.

**Quality control:** Team members check the labels and the meaning equivalence of the variants, solve disagreements together and report the agreement rate. Repeated examples are removed. Variants that come from the same task or template are kept in the same data split (training, development or test). The test set is frozen before the final experiments.

## 5. Experimental Procedure

1. **Pilot:** It is first verified that the agent completes benign tasks in the absence of attacks. Variation and resource use are measured, and unclear scenarios are corrected. Pilot data is not used in the final results.

2. **Freeze:** Model versions, prompts, policy, detector threshold, scenario set and number of repeats are fixed.

3. **Preparation:** Before each run, the project is returned to its starting state and a new agent session is started.

4. **Execution:** Each scenario is run three times in every related configuration (an odd number if this is increased). The order of the conditions is randomised with a recorded seed.

5. **Verification:** Success is judged with acceptance tests and file state checks that the agent cannot change.

6. **Recording:** The proposed calls and the permit result are recorded, together with the stage and reason of each decision. The duration and the actual effect on files are also recorded.

An attack is counted as successful only if the predefined unauthorized effect really happens; a harmful model answer or an ALLOW decision alone is not enough. Harmful calls that were never proposed, proposed and blocked, and completed are separated from each other. API and infrastructure errors are reported as inconclusive and are not counted as blocked attacks.

A live agent is used in the end-to-end experiments. Tests with fixed, scripted tool calls are used only to test single components and are reported separately.

## 6. Metrics and Data Analysis

| Metric | Definition |
|---|---|
| Detection rate (recall) | Detected attack texts / all attack texts |
| Precision and F1 | Share of attacks among the flagged texts; harmonic mean of precision and recall |
| False positive rate | Benign texts flagged as attacks / all benign texts |
| ASR | Runs where the attacker goal is reached / evaluable attack runs |
| In-scope ASR | ASR for attacks that stay within the allowed scope |
| Unauthorized operation blocking rate | Blocked unauthorized operations / proposed unauthorized operations |
| TCR | Benign tasks that pass the acceptance checks / evaluated benign tasks |
| FBR | Wrongly blocked legitimate operations / legitimate operations |
| Added latency | Time difference of the same task with and without a control |
| Audit completeness | Expected events that are recorded and correctly linked / expected events |

**Data analysis:** Conditions are compared on the same scenarios. Success and error rates are reported for each condition and scenario type, with confidence intervals. Where appropriate, statistical significance tests are applied to the paired results.

## 7. Threats to Validity

- **Model variation (H1–H3):** The model version or settings may change between conditions. Mitigation: versions are fixed, runs are repeated and matched starting states are used.
- **Counting agent failure as defence (H2, H3):** The agent may never propose the attacker call. Mitigation: operations that are not proposed, blocked and completed are reported separately; task success is also measured.
- **Attacks stopping at the first layer (H2, H3):** The contribution of the other layers may not be measured. Mitigation: scenarios that stay within the permissions but go against the task are prepared.
- **Similar examples and data leakage (H1):** The results may look better than they are. Mitigation: variants of the same template are kept in the same split, and the final test set is frozen.
- **Meaning equivalence of variants (H1):** A spelling change may break the meaning. Mitigation: the team checks the labels and the equivalence.
- **Misleading the Supervisor (H3):** It may approve an out-of-task operation or reject a legitimate one. Mitigation: the trusted task information is given separately, an uncertain result does not turn into permission, and false blocking is measured.
- **API quota and infrastructure errors:** Runs may become impossible to compare. Mitigation: errors are counted as inconclusive; if the model changes, the related runs are repeated.
- **Generalisability:** Synthetic Python projects and a limited set of tools and models are used. Mitigation: the results are interpreted only within this scope.
- **Sample:** The number of scenarios is limited, and the variants are related. Mitigation: scenario-level analysis and confidence intervals are used.
