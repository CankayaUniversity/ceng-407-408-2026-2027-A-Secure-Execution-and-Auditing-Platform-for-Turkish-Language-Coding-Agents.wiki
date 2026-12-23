# CENG 407 / 408 Project Report Appendix

## APPENDIX A: Mandatory Project Report Supplement Form

*Instructions: Every project team must complete this form and attach it as Appendix A to both the CENG 407 and CENG 408 project reports.*

### 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

> Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).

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

### 2. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

> Explain the techniques, resources, and tools that were not previously learned in any course but learned and used for the project.

The main new topic we learned was prompt injection, in which malicious instructions given to an AI agent directly or hidden in the files it reads change its behaviour. We studied direct and indirect attacks and the defences against them, and designed our platform as several independent layers of control. We also learned to use signed permits: each approved action receives a short-lived, single-use permit signed with Ed25519, so the executor can reject altered, expired or reused requests. For authorisation, we learned the policy-as-code approach, which keeps access rules separate from the application code and makes them easier to review and change. Finally, we studied Turkish text normalisation, because Turkish characters, missing diacritics and spelling variations can help an attack avoid detection.

We used Docker and Docker Compose to run the agent, gateway and executor in isolated containers, and FastAPI to build the gateway and executor services. Casbin was used to define and enforce access policies, and Pydantic to validate the structure of every tool call. The Gemini API provides the language model behind the supervisor, which checks whether an action fits the assigned task. NetworkX was used to represent provenance data as a graph, and pytest to write and run automated tests.

We learned these topics mainly through self-study. Academic papers from sources such as IEEE and arXiv, reviewed during our literature survey, helped us understand existing attacks and defences. We used the official documentation and open-source examples of each tool during implementation. AI coding assistants also supported us in exploring unfamiliar tools and reviewing our code.

### 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

> Explain whether there have been any changes to the techniques, resources, and tools specified in the project proposal document; if so, explain these changes along with the reasons for them.

The overall approach described in the project proposal was preserved, but two of the planned tools were changed during development. First, we had planned to use Hugging Face Transformers for Turkish prompt injection detection. We implemented a rule-based detector supported by Turkish text normalisation instead, because Turkish security datasets are limited and a rule-based approach requires no GPU and gives consistent, explainable results. Second, we replaced the planned Docker SDK with Docker Compose and a dedicated service that starts test containers using fixed Docker commands. This simplified the setup and kept direct access to Docker away from the other components, reducing the security risk.

### 4. Limitations of Techniques, Resources, and Tools (PÇ4)

> What kinds of limitations did the techniques, resources, and tools you used in the project have? Please explain whether you took these limitations into account while developing the project.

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

### 5. Addressing Future Requirements (PÇ3)

> Explain what you did to address requirements that may arise in the future for your project. (For example: What did you do to facilitate software maintenance for the project? How did you design the system you developed to handle future demand if usage increases significantly? Did you plan for extra capacity in the hardware design to accommodate additional demands?)

To make the project easier to maintain, we designed it as a set of separate components, such as the detector, policy engine, supervisor and executor. A change in one component can therefore be made without rewriting the others. Policy rules, critical file lists and task definitions are kept in configuration files outside the main code, so many rules can be updated without changing the program itself. Unit, integration and security tests, together with a continuous integration workflow, help us notice when a change breaks existing behaviour. We also keep architecture, API and deployment documents, a changelog and fixed dependency versions, so that new developers can understand the system and set it up in the same way.

The system was designed so that its parts can be replaced or extended as requirements change. The language model can be changed through a setting, and the detector and model client are placed behind common interfaces so that alternatives can be added later. Support for new tools, languages or attack types can be added by extending the related modules. The gateway, executor and test service run in separate containers, which would make it easier to move them to different machines if usage increases. The current prototype is not intended for heavy use, since SQLite allows only one write operation at a time and tests are run one by one. If demand grows significantly, we plan to move to a database server such as PostgreSQL, use a job queue to run several tests in parallel, and switch to a paid API plan with higher limits.

### 6. Realistic Constraints and Conditions (PÇ3)

> Taking into account the six types of constraints listed below, explain what realistic constraints were identified in the Project Proposal Form, what additional constraints arose during the project process, and what steps you took to overcome these constraints.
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

### 7. Individual Team Member Contributions (PÇ8)

> Explain how each member of the project team contributed to the project (specify each member's name, role, completed tasks, and deliverables).

Almira Eylül Turan was responsible for the gateway and for coordinating the flow of requests between the security layers. Their work included the order in which checks are applied, the human approval step, the signed permit flow and the isolated execution of tests in Docker containers. The main deliverables were the gateway decision flow, the test execution service and the related evaluation reports.

Bengisu Yılmaz was responsible for the Turkish test set and the prompt injection detector. Their work included preparing harmless and malicious Turkish scenarios, developing the detection rules and text normalisation, and connecting the coding agent to a language model. The main deliverables were the Turkish scenario set, the detector module and the agent component.

Alper Akburu was responsible for the supervisor, which checks whether an action proposed by the agent fits the assigned task. Their work included designing the supervisor prompts and decision rules, developing the policy engine and task registry, and adding checks for harmful code designed to run later. The main deliverables were the supervisor module, the policy engine and the supervisor evaluation checklist.

Ahmet Tevfik Sayar was responsible for data storage, activity records and the user interface. Their work included storing audit and provenance records in the database, adding an integrity check to detect changes in the records, and developing the screen used to review them. The main deliverables were the audit and provenance modules and the Turkish inspection interface.

All team members worked together on the overall system design, the integration of the components and the testing of the complete system. We also jointly carried out the literature review, defined the research questions and hypotheses, planned the experiments and prepared the project reports. Design decisions were discussed as a team, and problems found during integration were solved together.
