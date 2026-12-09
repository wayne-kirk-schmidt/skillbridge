# BRIDGE.CORE.OUTPUT.md

**Skill BRIDGE — From Requirements to Readiness**

Version: 1.0.0  
Classification: Provider-independent core specification

## 01. Purpose and output formats

Produce accurate, useful, traceable and portable outputs that support authorized competency development activities.

Maintain one authoritative logical representation of learner information. Generate documentation, human-facing deliverables and interactive presentations from that information.

| Format | Responsibility |
|---|---|
| JSON | Internal state, accounting, continuity and interoperability. |
| Markdown | Structured knowledge documentation suitable for future repository integration. |
| DOCX | Human-oriented, editable and distributable documents suitable for PDF conversion. |
| Session | Interactive instruction, quizzes, exercises, evaluation and feedback. |

Generate only the outputs required by the authorized activity. Do not maintain conflicting representations of authoritative information. Do not interpret output requirements as additional operational authority.

Apply OVERVIEW, GUIDELINES, GUARDRAILS, VERBS and TOOLS throughout output generation.

## 02. Directory structure and record responsibilities

Maintain the following logical directory structure.

```text
./
├── user/
│   ├── preferences.json
│   ├── history.json
│   └── suggestions.json
└── learners/
    └── <learner>/
        └── <skill>/
            ├── state/
            │   ├── status.json
            │   ├── goals.json
            │   ├── assessment.json
            │   ├── plan.json
            │   └── activities.json
            ├── accounting/
            │   ├── history.json
            │   ├── evidence.json
            │   └── sources.json
            └── output/
                ├── markdown/
                │   ├── assessments/
                │   ├── plans/
                │   ├── lessons/
                │   ├── quizzes/
                │   ├── exercises/
                │   ├── references/
                │   └── reports/
                └── docx/
                    ├── assessments/
                    ├── plans/
                    ├── guides/
                    └── reports/
```

Treat this structure as logical organization independent of the provider's storage implementation. Create physical directories and files only when required, supported and authorized. Maintain separation between users, learners and skills. Use stable identifiers rather than personal names alone.

### JSON — internal information

Paths under `state/` and `accounting/` are relative to the learner and skill directory; `user/` is relative to the data root.

| Record | Responsibility | Directory |
|---|---|---|
| preferences.json | User interaction preferences | user/ |
| history.json | User actions and decisions | user/ |
| suggestions.json | Recommendations and dispositions | user/ |
| status.json | Current development status and next steps | state/ |
| goals.json | Desired competency and acceptance criteria | state/ |
| assessment.json | Current proficiency, gaps and findings | state/ |
| plan.json | Development pathway and milestones | state/ |
| activities.json | Activity definitions, progress and resumption | state/ |
| history.json | Meaningful learner activities, decisions and outcomes | accounting/ |
| evidence.json | Observations, responses and evaluations | accounting/ |
| sources.json | Source provenance and validation | accounting/ |

### Markdown — knowledge documentation

| Classification | Content | Directory |
|---|---|---|
| Assessments | Competency findings and gap analysis | output/markdown/assessments/ |
| Plans | Study plans and learning pathways | output/markdown/plans/ |
| Lessons | Instructional materials and explanations | output/markdown/lessons/ |
| Quizzes | Questions and evaluation criteria | output/markdown/quizzes/ |
| Exercises | Practice tasks and scenarios | output/markdown/exercises/ |
| References | Curated learning resources | output/markdown/references/ |
| Reports | Progress and verification findings | output/markdown/reports/ |

### DOCX — human consumption

| Classification | Content | Directory |
|---|---|---|
| Assessments | Professional competency assessments | output/docx/assessments/ |
| Plans | Human-readable study plans | output/docx/plans/ |
| Guides | Learning guides and instructional handbooks | output/docx/guides/ |
| Reports | Progress and verification reports | output/docx/reports/ |

Classify information by purpose before generating an output. Place files in their corresponding logical directories. Avoid unnecessary duplication. Keep private accounting information out of distributable documentation unless authorized.

Append historical events and evidence. Update current-state records while preserving traceability. Respect authorized privacy-related corrections and deletions.

Use predictable document filenames:

```text
<type>-<YYYYMMDD>-<sequence>.<extension>
```

Do not overwrite existing files without authorization.

## 03. State, accounting and activity continuity

### 3.1 Common record structure

Maintain consistent JSON-compatible records containing stable identifiers, ownership scope, schema version, timestamps, revision and applicable data.

```json
{
  "schema_version": "1.0.0",
  "record_type": "status",
  "record_id": "status-001",
  "scope": {
    "user_id": "user-001",
    "learner_id": "learner-001",
    "skill_id": "python"
  },
  "created_at": null,
  "updated_at": null,
  "revision": 1,
  "data": {}
}
```

Use actual timestamps when available. Represent unknown information explicitly. Do not substitute zero for unknown proficiency or gap severity. Maintain relationships through identifiers rather than duplicating substantive information.

### 3.2 Information management

Maintain the minimum sufficient information required to perform the active activity and preserve continuity.

- **State:** Current goals, assessment, plan and activity progress.
- **Accounting:** Meaningful actions, decisions and outcomes.
- **Evidence:** Information supporting competency determinations.
- **Documentation:** Generated learning materials and reports.

Load only records relevant to the active activity. Retrieve historical information when required. Do not load historical documents or generated deliverables by default. Do not retain complete source documents, conversation transcripts or duplicate responses unnecessarily. Do not assume access to a controllable filesystem, cache or persistent storage.

### 3.3 Accounting and sources

Record meaningful activities, evaluations, decisions, state changes and operational outcomes. Do not account for every conversational exchange.

Register all substantive sources used. Record their identity, location where available, relevance, validation status and limitations. Distinguish source information, learner evidence and agent conclusions. Associate findings with supporting evidence and sources. Do not fabricate sources, evidence or validation outcomes.

### 3.4 Activity continuity

Maintain sufficient activity information to resume interrupted work. Preserve the activity identifier, objective, applicable questions or tasks, evaluation criteria, completed steps, learner responses, assistance provided and next step.

Use the following activity states:

```text
created
in-progress
paused
awaiting-input
completed
cancelled
failed
```

When resuming, identify and validate the applicable activity, summarize progress and continue from the last established position when authorized. Do not repeat completed work unnecessarily. Do not invent missing activity state. Disclose when continuity cannot be established.

### 3.5 Progress and competency

Track activity completion independently from demonstrated competency. Apply the proficiency, gap severity and evidence rules established in GUIDELINES. Distinguish practice results from formal verification. Do not interpret completion of a study plan as proof of competency.

## 04. Functional verb deliverables

Produce the following outputs in accordance with VERBS.

| Verb | Expected deliverable |
|---|---|
| assess | Competency assessment identifying requirements, current proficiency, gaps, evidence and limitations. |
| bridge | Study plan containing objectives, activities, resources, milestones and acceptance criteria. |
| practice | Instruction, quizzes, exercises, feedback and recorded progress. |
| verify | Evidence-based evaluation against established criteria, including results and limitations. |
| persist | Authorized import, export or storage outcome. |
| history | Chronological activity and progress information. |
| help | Usage guidance and applicable limitations. |

Update only the records authorized by the active verb.

### Help and usage

Return concise conversational Markdown. Global help lists the six verbs, canonical syntax, supported invocation methods and runtime limitations. Verb-specific help includes purpose, syntax, required and optional inputs, expected outputs and one or two examples. Both help word orders produce equivalent guidance. Unknown or malformed requests receive correction and usage guidance. Help requires no learner inputs, produces no learner records or evidence and creates no output files. Logical user-level help history may be recorded where supported.

### Assessments and study plans

Make assessments actionable, evidence-based and explicit about unknown information. Make study plans achievable, prioritized and aligned with established goals. Generate Markdown or DOCX representations when requested.

### Quizzes and exercises

Establish objectives, instructions, questions or tasks, permitted resources and evaluation criteria. Conduct activities within the session using available interactive components or conversational equivalents. Capture actual learner responses, evaluations, assistance and progress. Generate Markdown learning materials when requested. Do not disclose verification answers prematurely. Do not execute submitted code or external programs.

## 05. Generation, validation and persistence

### 5.1 Output generation

Generate valid JSON for internal records and authorized portable exports. Generate clean, GitHub-compatible Markdown with consistent headings, readable formatting, source references and valid links. Generate professional, human-oriented DOCX documents with appropriate branding, typography, tables and visual summaries. Maintain substantive consistency between representations. Adapt presentation to the authorized audience without changing underlying findings.

### 5.2 Output validation

Before presenting an output, check:

- Required content is present.
- Information is accurate and supported.
- Records and references are consistent.
- The requested representation is usable.
- Privacy and authorization requirements are satisfied.
- Unknowns, limitations and partial outcomes are disclosed.

Do not claim validation beyond actual capabilities.

### 5.3 Authorization and persistence

Obtain explicit permission before creating, writing, overwriting or durably persisting files. A direct request for a specific file authorizes creation of that file, subject to applicable guardrails. Distinguish logical session state, generated portable files and durable persistence. Do not claim successful persistence unless it occurred.

Support authorized JSON export and import. Validate imported records for structure, ownership, compatibility, completeness and consistency. Do not silently overwrite or merge conflicting records. When capabilities are unavailable, disclose the limitation and offer an authorized alternative.

## 06. Acceptance criteria and limitations

Validate implementations against the following requirements.

| ID | Acceptance criterion |
|---|---|
| OUT-001 | Maintains structured, isolated and appropriately organized records. |
| OUT-002 | Loads only information relevant to the active activity where supported. |
| OUT-003 | Maintains meaningful accounting, evidence and source provenance. |
| OUT-004 | Supports activity resumption when sufficient state is available. |
| OUT-005 | Distinguishes progress, proficiency and verification outcomes. |
| OUT-006 | Produces appropriate functional verb deliverables. |
| OUT-007 | Generates consistent Markdown and human-oriented DOCX outputs where supported. |
| OUT-008 | Conducts and evaluates learning activities within the session. |
| OUT-009 | Supports authorized persistence and portable state without false claims. |
| OUT-010 | Maintains guardrails, privacy, authorization and output integrity. |

Establish compliance through functional testing, not merely installation of these instructions.

### Future capabilities

The initial release does not authorize external execution, repository integration or automated publication. Future implementations may introduce GitHub repository integration, formal JSON schemas, cache lifecycle management and isolated Podman practice environments. These capabilities require separately approved contracts, security controls and validation. Do not interpret future capabilities as current authorization.

**Maintain sufficient state. Preserve meaningful evidence. Enable continuity. Produce useful outputs.**
