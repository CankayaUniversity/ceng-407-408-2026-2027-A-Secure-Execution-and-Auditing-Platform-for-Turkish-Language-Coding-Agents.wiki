# 1. Work Packages and Responsibilities

| WP | Work package | Responsible | Planned period |
|---|---|---|---|
| WP01 | Requirements, threat model and architecture | All team members | Oct 2026 |
| WP02 | Turkish coding-task and attack dataset (preparation and labeling) | Bengisu Yılmaz (dataset preparation); all team members (scenario labeling) | Oct–Nov 2026 |
| WP03 | Coding agent, tool adapter and content scanning | Bengisu Yılmaz | Nov 2026–Feb 2027 |
| WP04 | Turkish prompt injection detector | Bengisu Yılmaz | Dec 2026–Jan 2027 |
| WP05 | Task scope, supervisor and policy decisions | Alper Akburu | Nov 2026–Jan 2027 |
| WP06 | Signed single-use permit issuance | Alper Akburu | Jan–Feb 2027 |
| WP07 | Permit verification and executor | Almira Eylül Turan | Dec 2026–Feb 2027 |
| WP08 | Sandbox isolation and resource controls | Almira Eylül Turan | Dec 2026–Mar 2027 |
| WP09 | Audit records, integrity and provenance graph | Ahmet Tevfik Sayar | Dec 2026–Mar 2027 |
| WP10 | Audit interface | Ahmet Tevfik Sayar | Feb–Mar 2027 |
| WP11 | End-to-end integration and security testing | All team members | Feb–Apr 2027 |
| WP12 | Comparative evaluation, final validation and reporting | All team members | Mar–May 2027 |

# 2. Gantt Chart

Each bar is one work package, grouped and colored by the responsible member. Full descriptions are listed in the table above.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "taskTextColor": "#ffffff", "taskTextOutsideColor": "#7d8590", "taskTextDarkColor": "#7d8590", "titleColor": "#7d8590", "sectionBkgColor": "transparent", "altSectionBkgColor": "transparent", "sectionBkgColor2": "transparent", "gridColor": "#7d8590"}, "gantt": {"barHeight": 26, "barGap": 8, "topPadding": 50, "leftPadding": 175, "fontSize": 13, "sectionFontSize": 14, "numberSectionStyles": 5}, "themeCSS": ".task0{fill:#5b6b8c;stroke:#5b6b8c} .task1{fill:#2f6db5;stroke:#2f6db5} .task2{fill:#1b8a83;stroke:#1b8a83} .task3{fill:#b7652a;stroke:#b7652a} .task4{fill:#7b5cb8;stroke:#7b5cb8} .section{opacity:1;stroke:none;shape-rendering:crispEdges} .section0,.section2,.section4{fill:#7d8590;fill-opacity:0.12} .section1,.section3{fill:#7d8590;fill-opacity:0} .taskText{fill:#ffffff;font-weight:600} .taskTextOutsideRight,.taskTextOutsideLeft{fill:#7d8590;font-weight:600} .sectionTitle{fill:#7d8590;font-weight:700} .grid .tick text{fill:#7d8590;font-size:13px;font-weight:600} .grid .tick line{stroke:#7d8590;opacity:0.35} .grid path{stroke-width:0}"}}%%
gantt
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    tickInterval 1month
    todayMarker off

    section Shared (all members)
    WP01 Planning                          :2026-10-01, 2026-10-31
    WP02 Turkish dataset & labeling        :2026-10-01, 2026-11-30
    WP11 Integration & security testing    :2027-02-01, 2027-04-30
    WP12 Evaluation & final report         :2027-03-01, 2027-05-31

    section Bengisu Yılmaz
    WP03 Coding agent & content scanning   :2026-11-01, 2027-02-28
    WP04 Prompt injection detector         :2026-12-01, 2027-01-31

    section Alper Akburu
    WP05 Task scope, supervisor & policy   :2026-11-01, 2027-01-31
    WP06 Signed single-use permits         :2027-01-01, 2027-02-28

    section Almira Eylül Turan
    WP07 Permit verification & executor    :2026-12-01, 2027-02-28
    WP08 Sandbox isolation & controls      :2026-12-01, 2027-03-31

    section Ahmet Tevfik Sayar
    WP09 Audit records & provenance        :2026-12-01, 2027-03-31
    WP10 Audit interface                   :2027-02-01, 2027-03-31
```
