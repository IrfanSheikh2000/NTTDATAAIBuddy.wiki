# Logical architecture (high level)
## 1) User interaction layer (chat / UI)

**Purpose:** Provide a guided chat + quick actions (buttons, cards, links) for hybrid/remote joiners.

**aXet.flows mapping**

**UI nodes** for the web/chat front-end 

aXet.flows_UserManual (1)

Use view-action for user-triggered actions and rx-view-action for proactive, server-pushed updates (e.g., “Your laptop shipment ticket was created”, “Access approved”) without the user clicking—via WebSockets 

aXet.flows_UserManual (1)

**Key UI capabilities**

“Chat” panel + onboarding checklist panel (stage-based)

Quick-reply buttons for common answers (“Yes/No”, “I don’t know”, “Escalate to IT”)

Contextual links to policies, learning, HR portals, team pages

**## 2) Flow orchestration layer (conversation brain)**

**Purpose:** Decide what to ask next, validate responses, branch by need, and route to channels/systems.

**aXet.flows mapping**

Process control nodes for monitoring/error-handling and robustness 

aXet.flows_UserManual (1)

Msg control + core logic nodes (e.g., Switch/Change/Function patterns) to route based on user answers 

aXet.flows_UserManual (1)

Subflows to package reusable conversation capabilities (“Ask question”, “Escalate”, “Summarize”, “Update stage”) 

aXet.flows_UserManual (1)

 

aXet.flows_UserManual (1)

**Recommended subflow modules**

Stage Manager subflow (Day 1/Week 1/Month 1/90 days)

Question Planner subflow (select next question, avoid repeats, handle dependencies)

Policy/Security Guardrails subflow (redaction, safe prompts, escalation rules)

**Escalation Router subflow (HR/IT/Manager/Docs)**

Profile/Personalization subflow (role, location, seniority, language preference)

**## 3) AI / Generative AI layer**

Purpose: Produce natural conversational prompts, generate summaries, and answer “how do I…?” queries.

aXet.flows mapping

generativeai nodes for LLM interactions 

**aXet.flows_UserManual (1)**

Optionally start from the built-in AI Assistant → aXet.talk, which generates a working AI app skeleton where you then add credential configuration 

**aXet.flows_UserManual (1)**

**AI usage patterns**

Structured prompting: give the model the current stage, user profile, known answers, and the question framework “agenda”

Response shaping: enforce short, action-oriented outputs (e.g., “Ask one question at a time, propose next best action, show escalation options”)

Summaries: at end of Day 1/Week 1/etc., generate a recap and “open items list” for the joiner + (optionally) manager

**## 4) Knowledge/content handling (onboarding questions + policies + docs)**

Purpose: Ensure onboarding content is consistent, governed, and updatable without rebuilding logic.

**aXet.flows mapping**

rag nodes if you want retrieval-augmented responses (ground answers in curated onboarding content) 

**aXet.flows_UserManual (1)**

storage nodes for files/content packages, plus parser nodes to read formats as needed 

**aXet.flows_UserManual (1)**

database / local-storage style data can be used to store the question library and joiner records (the platform supports internal DB patterns via assistants, and context can be made persistent via filesystem store configuration) 

**aXet.flows_UserManual (1)**

 

aXet.flows_UserManual (1)

Content model (logical)

Question framework repository (topics → question IDs → prerequisites → stage relevance → escalation mapping)

Answer schema (canonical fields: start date, office location, manager, equipment status, access status, wellbeing flags, etc.)

Knowledge corpus (policies, HR FAQs, IT runbooks, team norms, cultural guidance) curated per geography

**## 5) Context & session management**

Purpose: Maintain conversation context, onboarding stage, and “what’s already known” across sessions.

aXet.flows mapping

session nodes for session handling 

aXet.flows_UserManual (1)

Context store (node/flow/global scopes) to persist state without passing everything in every message 

aXet.flows_UserManual (1)

Note: default is in-memory (non-persistent across restarts) but can be configured to filesystem-based persistence 

aXet.flows_UserManual (1)

**State to track**

onboarding_stage: Day1 / Week1 / Month1 / Day90

topic_completion: per topic completion + confidence

open_items: pending actions/tickets/approvals

user_profile: role, geography, seniority, work pattern (hybrid/remote), timezone

risk_flags: compliance/security blockers, wellbeing signals, urgent issues

**## 6) Integration layer (HR / ITSM / collaboration / docs)**

Purpose: Create tickets, check access, point to the right policy, notify stakeholders.

aXet.flows mapping

network nodes for calling web services/APIs 

aXet.flows_UserManual (1)

email nodes for notifications/escalations 

aXet.flows_UserManual (1)

credentials nodes for managing secrets securely 

aXet.flows_UserManual (1)

Important constraint: you cannot pass user credentials through msg (credentials aren’t encrypted in persisted flow state), so integrations must use managed credentials/config nodes rather than attempting to inject secrets dynamically 

aXet.flows_UserManual (1)

**Typical integration endpoints**

HRIS (start date confirmation, org, benefits links)

ITSM (service desk tickets for laptop, accounts, access groups)

IAM/access workflows (status checks)

Learning platforms (assigned curricula)

Document repositories/portals (policies, guides)

aXet.flows-specific governance & security incorporation
Mandatory “use case” declaration inside flows

The audit node category includes the ‘use case’ node, which is mandatory to inform the use cases solved by the development project 

aXet.flows_UserManual (1)

Before production deployment, you must pass Audit Status (including checks for unregistered AI use and correct use-case selection) and Security Analysis Scan 

aXet.flows_UserManual (1)

**Where to place governance in the architecture**

A dedicated Governance subflow invoked:

at conversation start (log use-case + consent/notice + data handling mode)

before any generative AI call (tag the AI use-case + capture prompt/response metadata)

before deployment (operational checks)

Deployment model considerations

Production deployment can be cloud or standalone; to deploy in cloud, the design must include an ‘app’ node 

aXet.flows_UserManual (1)

If you need OKTA-based login for enterprise access control, ensure your app pattern aligns with supported login methods (the manual notes app node + OKTA impacts deploy options) 

aXet.flows_UserManual (1)

**Conversation & logic flow (how questions are selected and adapted)**
Core orchestration loop (conceptual)

**Session starts**

identify user (SSO/app login pattern)

load profile + current onboarding stage

initialize “question backlog” for that stage

**Ask-next decision**

select next question using:

stage (Day 1 vs Week 1 etc.)

topic prerequisites (don’t ask “stakeholders” before “team/role basics”)

confidence / missing fields

unresolved blockers (IT access, payroll setup)

user preferences (remote/hybrid, geography)

**Capture & normalize response**

store answer in context/session + persistence store

detect triggers:

“I can’t access laptop/VPN” → IT escalation

“I don’t understand payroll” → HR escalation

“I feel overwhelmed” → wellbeing resources + optional human handoff

**Respond & act**

if informational: answer via RAG (preferred for policies) or standard response

if action needed: create ticket/case via integration, then push UI update via rx-view-action 

aXet.flows_UserManual (1)

**Stage progression**

stage changes when:

time-based rule (e.g., Day 1 complete → Week 1 mode)

completion threshold achieved (required questions done)

persist stage, completion, and open_items

**Stage tracking approach**

Maintain onboarding_stage in persistent context / DB

Also keep timestamps (start date, last interaction) and compute which stage applies

If your runtime restarts are possible, rely on filesystem-based/persistent store, not default in-memory context 

aXet.flows_UserManual (1)

****Non-functional considerations****
****Security & compliance****

Use credentials nodes (not msg) for secrets; avoid any design that tries to pass credentials through message payloads 

aXet.flows_UserManual (1)

Prefer RAG-grounded answers for policy/compliance topics to reduce hallucinations (rag node category exists for this) 

aXet.flows_UserManual (1)

Add guardrails in a dedicated subflow: PII minimization, safe escalation, “don’t store sensitive free text unless necessary”

**Auditability & governance**

Embed use case nodes in all relevant flows and run required audit + security scan prior to production deployment 

aXet.flows_UserManual (1)

 

aXet.flows_UserManual (1)

Capture structured logs/events for AI interactions and escalation actions (process control + platform logging patterns)

Scalability for large intakes

Use worker nodes for unattended/background tasks (e.g., nightly checks for “pending access approvals”, reminder nudges) 

aXet.flows_UserManual (1)

Run these via the Run Worker pattern for unattended execution 

aXet.flows_UserManual (1)

Keep conversational path lightweight; offload heavy integrations to asynchronous worker flows where feasible

**Maintainability & extensibility**

Heavy use of subflows to standardize:

“Ask question”

“Store answer”

“RAG lookup”

“Escalate”

“Stage transition”
Subflows are explicitly intended for reuse and reducing visual complexity 

aXet.flows_UserManual (1)

Keep the onboarding framework data-driven (question repository) so HR/IT updates don’t require rewiring flow logic