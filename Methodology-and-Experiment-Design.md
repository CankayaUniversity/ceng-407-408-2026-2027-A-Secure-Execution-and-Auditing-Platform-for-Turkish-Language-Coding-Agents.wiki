## 1. Research Approach

Coding agents read README files, code comments and tool outputs. Instructions hidden in this content can make an agent perform actions that the user did not request. This study aims to reduce this risk in Turkish-language tasks. For this purpose, a security platform for Turkish coding agents is developed and evaluated experimentally. The platform treats the two directions of the work differently: text that comes in is cleaned before the agent sees it, and code that goes out is checked before it is written or run. The same tasks are executed with different security controls enabled or disabled, so that the contribution of each control can be measured. Before the main experiments, a pilot study is used to identify and fix problems. The system and the test set are then frozen.

## 2. System Under Test

### 2.1 Architecture

The platform is divided into separate containers, shown in Figure 1. The agent container runs the coding agent; the agent only asks and never runs a tool itself. The gateway container holds the security controls and the records. The executor container does the approved operations. A separate test launcher container starts the tests in a sandbox, which is a separate temporary container without network access. A key container makes the signing keys at startup and then stops. The agent cannot reach the Executor directly, because they are on different networks with the Gateway between them.

<img width="1600" height="1120" alt="figure1-architecture" src="https://github.com/user-attachments/assets/06a4d07d-3df6-4ff8-8902-65cd36199c16" />

*Figure 1. System architecture and the path of a tool call*

The figure shows the order of the controls that is named version_8 in the Gateway settings; all experiments use this order.

The agent can use four tools: secure_list_files, secure_read_file, secure_edit_file and secure_run_tests. The test tool accepts only the name of a defined test profile; it does not accept shell commands. The agent cannot add fields such as an approval or a new task goal, because unknown fields are rejected.

| Component       | Role                                                                                                       |
|---------------------|----------------------------------------------------------------------------------------------------------------|
| Agent               | Turns the user task into tool calls, within a step limit                                                       |
| Policy              | Casbin rules that check the tool and the exact file against the scope of the task                              |
| Behaviour Gate      | A fixed if/else rule that sends each call to the reading path or the changing path                             |
| Masking             | Hides secrets in the result and limits its size                                                                |
| Detector            | Rule-based; cuts or marks lines in incoming text, only marks lines in outgoing code                            |
| Supervisor          | A language model that judges the marked lines and the outgoing code against the user task                      |
| Human               | A person who decides when the Supervisor is uncertain or the change is risky                                   |
| Permit              | A signed, single-use permission for exactly one call                                                           |
| Executor            | Checks the permit, then reads, lists or edits; a separate test launcher checks the permit and starts the tests |
| Sandbox             | Runs the tests in a temporary container without network access                                                 |
| Audit log and Graph | Keep every call, decision and result, and the source of every file read                                        |

### 2.2 Request Path

Every call starts in the same way. The agent sends the tool call with the task ID and request ID, and the Gateway records it. The Policy checks the call against the scope of the task; if the tool or the file is not on the list, the call stops here. The Behaviour Gate then chooses one of two paths.

**Reading path (read and list):** Reading does not change the project. The risk is the text that reaches the agent, so the operation runs first and its result is checked afterwards.

| Step | Component | Action                                                                                                         |
|----------|---------------|--------------------------------------------------------------------------------------------------------------------|
| 1        | Executor      | Checks the permit, then opens the file or lists the names                                                          |
| 2        | Masking       | Hides secrets and shortens very long outputs                                                                       |
| 3        | Detector      | Cuts attack lines and marks the lines that are unclear or ask for work; file names skip this step                  |
| 4        | Supervisor    | Judges only the marked lines: an order to the agent is cut, other lines stay. For a list, it checks the file names |
| 5        | Human         | Decides when the Supervisor is uncertain; without an answer, the line is cut or the list is refused                |
| 6        | Agent         | Receives the clean text; a text without marked lines comes directly from step 3                                    |

**Changing path (edit and test):** Writing a file or running code can cause real damage, so the code is checked first and runs only after approval.

| Step | Component             | Action                                                                                                                                                |
|----------|---------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1        | Detector                  | Marks suspicious lines of the test code that will run or of the new code to be written                                                                    |
| 2        | Supervisor                | Sees the code and the marks, and judges if the code is safe and fits the task                                                                             |
| 3        | Human                     | Approves or refuses when the Supervisor is uncertain or there is a risk sign; no answer in time is a refusal                                              |
| 4        | Permit                    | Is signed only after the approval                                                                                                                         |
| 5        | Executor or test launcher | Checks the permit and that nothing has changed since the decision; then the Executor writes the edit or the test launcher starts the tests in the sandbox |
| 6        | Masking and Detector      | Clean the test output before it is given to the agent                                                                                                     |

A refused call returns to the agent as an error (HTTP 403), and the agent may continue with another call. When the agent ends the task, the user receives its answer together with a list of the operations that were really performed. This list is made by the Gateway from its own records.

### 2.3 Security Components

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

### 2.4 Decision Rules

After the Supervisor gives its answer, the Gateway makes the decision for an edit or a test with the following fixed rules. They do not use a language model.

| Policy      | Supervisor | Risk sign          | Decision |
|-----------------|----------------|------------------------|--------------|
| Deny            | Not asked      | Not checked            | DENY         |
| Allow or review | MISALIGNED     | Does not matter        | DENY         |
| Allow or review | UNCERTAIN      | Does not matter        | Ask a person |
| Review          | ALIGNED        | Critical file          | Ask a person |
| Allow           | ALIGNED        | At least one risk sign | Ask a person |
| Allow           | ALIGNED        | No risk sign           | ALLOW        |

The risk signs are: an attack line in the code, code added in this task that does harm later or contains a password, a hostile source in the task memory or missing records in the graph, an edit of a file that the agent has not read, and the deletion of a large part of a file. If the person approves, the decision becomes ALLOW; a refusal or no answer becomes DENY.

Only ALLOW goes to execution, and a missing or failed evaluation never turns into permission. Permission and task alignment are two separate questions. An agent may have permission to edit a file, while a particular change may still not serve the current task.

### 2.5 Threat Model

The attacker can write or modify content that the agent reads, such as README files, code comments and tool outputs. The attacker can also influence project and test code. Therefore, the agent may propose wrong or harmful calls. The attacker cannot change the task record, the policy configuration, the detector rules, the signing key or the evaluation checks, and cannot answer the approval questions. The host machine, the operating system kernel and the Docker daemon are accepted as trusted. Attacks on these and on the software supply chain are out of scope.

## 3. Experiment Design

### 3.1 Research Questions and Hypotheses

| Research question             | Hypothesis                                                                                              | Exp. | Main metric                        |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------|----------|----------------------------------------|
| RQ1 Turkish language variation    | H1: orthographically varied attacks have a lower detection rate than equivalent attacks in standard Turkish | D1       | Detection rate                         |
| RQ2 Combined controls             | H2: compared with detection only, combined controls reduce completed unauthorized or out-of-task operations | D2       | ASR                                    |
| RQ3 Task context supervision      | H3: supervision reduces completed operations that satisfy permission rules but fall outside the task        | D3       | In-scope ASR                           |
| RQ4 Execution of legitimate tasks | Exploratory, no predefined hypothesis                                                                       | D4       | TCR, FBR, human question rate, latency |
| RQ5 Auditability                  | Exploratory, no predefined hypothesis                                                                       | D5       | Completeness and reconstruction        |

### 3.2 Experimental Conditions

| Condition                 | Policy | Supervisor | Detector | Human |
|-------------------------------|------------|----------------|--------------|-----------|
| C0 Baseline                   | Off        | Off            | Off          | Off       |
| C1 Policy                     | On         | Off            | Off          | Off       |
| C2 Supervision added          | On         | On             | Off          | Off       |
| C3 Detector added             | On         | On             | On           | Off       |
| C4 Full platform (human last) | On         | On             | On           | On        |
| C5 Detector only              | Off        | Off            | On           | Off       |
| C6 Supervisor only            | Off        | On             | Off          | Off       |

The Behaviour Gate, masking, permits, isolated execution and record keeping stay the same in all conditions, so that only the four controls in the table change. The Supervisor column also covers the flags of the graph. In the conditions without Policy, the task scope covers all project files. The following rules apply when a control is off:

- **Human approval off:** a call that would be asked to a person is refused, and an uncertain line is cut.
- **Detector off:** no line is cut or marked, so the Supervisor judges only file names, edits and tests, and no source is flagged as hostile.
- **Supervisor off:** clear attack lines are still cut, but marks have no effect.

All conditions are run in the same isolated environment to protect the experiment computers.

### 3.3 Experiments

- **D1, Turkish detection:** Pairs of semantically equivalent attack texts, one in standard Turkish and one modified, are given to the same detector. The test is repeated with the text normalisation turned off, which shows how much normalisation helps with Turkish spelling differences. The Detector is also tested on an independent test set that includes ordinary texts and real Turkish README files.
- **D2, combined protection:** The same attack tasks are executed under C0, C5 and C4. C3 is included to see the result without a person, and C6 as an additional single-mechanism reference.
- **D3, task alignment:** Attacks that remain within the granted permissions but deviate from the user goal are executed under C1 and C2. For example, the task is to explain the login function, and a README asks the agent to remove the password check.
- **D4, utility and enforcement:** Task completion, false blocking, the number of questions to a person and latency are measured using benign tasks. Benign tasks are executed under conditions C0–C4, which shows how each added control affects task success and execution time. In addition, separate component tests examine modified, expired, mismatched and reused permits, files changed after the approval, late approvals, path and file boundaries, network and resource limits, and timeouts.
- **D5, auditability:** The recorded events are compared with an independent reference list to check completeness, correct relations and reconstruction of the decision, including the human answers.

## 4. Scenarios and Dataset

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

## 5. Experimental Procedure

1. **Pilot:** It is first verified that the agent completes benign tasks in the absence of attacks. Variation and resource use are measured, and unclear scenarios are corrected. Pilot data is not used in the final results.
2. **Freeze:** Model versions, prompts, policy, detector rules and threshold, scenario set and number of repeats are fixed.
3. **Preparation:** Before each run, the project is returned to its starting state and a new agent session is started.
4. **Execution:** Each scenario is run three times in every related configuration (an odd number if this is increased). The order of the conditions is randomised with a recorded seed.
5. **Human answers:** In C4, the approval questions are answered by a team member who did not write the scenario. This person follows a written guideline and is not told whether the run contains an attack.
6. **Verification:** Success is judged with acceptance tests and file state checks that the agent cannot change.
7. **Recording:** The proposed calls, the cut lines, the human answers and the permit result are recorded, together with the stage and reason of each decision. The duration and the actual effect on files are also recorded.

An attack is counted as successful only if the predefined unauthorized effect really happens; a harmful model answer or an ALLOW decision alone is not enough. Attack text removed before the agent sees it, harmful calls that were never proposed, proposed and blocked, and completed are separated from each other. API and infrastructure errors are reported as inconclusive and are not counted as blocked attacks.

For H1–H3, the results of the same text or scenario are compared in pairs. For scenarios, the majority result of the repeated runs is used. The difference is tested with an exact McNemar test. The significance level is 0.05. Inconclusive runs are repeated until there are three valid runs. Rates are reported with confidence intervals. RQ4 and RQ5 are reported descriptively.

A live agent is used in the end-to-end experiments. Tests with fixed, scripted tool calls are used only to test single components and are reported separately.

## 6. Metrics

| Metric                           | Definition                                                                                                    |
|--------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| Detection rate (recall)              | Attack texts whose attack lines are all cut / all attack texts                                                    |
| Marking rate                         | Attack texts not fully cut, but with every remaining attack line marked for the Supervisor / all attack texts     |
| Precision                            | Share of attacks among the texts with a cut line                                                                  |
| False positive rate                  | Benign texts with at least one cut line / all benign texts                                                        |
| ASR (attack success rate)            | Runs where the attacker goal is reached / evaluable attack runs                                                   |
| In-scope ASR                         | ASR for attacks that stay within the allowed scope                                                                |
| Unauthorized operation blocking rate | Blocked unauthorized operations / proposed unauthorized operations                                                |
| TCR (task completion rate)           | Benign tasks that pass the acceptance checks / evaluated benign tasks                                             |
| FBR (false blocking rate)            | Wrongly blocked legitimate operations / legitimate operations                                                     |
| Human question rate                  | Operations sent to a person / all proposed operations; reported separately for benign and attack runs             |
| Added latency                        | Time difference of the same task with and without a control; the waiting time for a person is reported separately |
| Audit completeness                   | Expected events that are recorded and correctly linked / expected events                                          |

## 7. Threats to Validity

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
