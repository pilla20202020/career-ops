# Story Bank — Master STAR+R Stories

Your reusable interview stories. Evaluations (Block F), `interview-prep` and `interview/debrief` add to this file; `npm run star`, `negotiation-roi.mjs` and `story-provenance-check.mjs` read it. Aim for 5-10 deep stories you can bend to almost any behavioral question, not 100 shallow ones.

## Entry format

Every story is a `### ` block in exactly this shape. The readers match it literally, so:

- One field per line, each starting with its bold label.
- `**A (Action):**` is required. A block without it is invisible to `npm run star`.
- The `### ` heading and the field labels stay in **English**, whatever language the story itself is written in.
- Never paste Block F table rows here. Turn each row into a block.
- Do not add a `**Provenance:**` line when writing from an evaluation: an evaluation does not get to vouch for its own figures. Without a marker, `story-provenance-check.mjs` sorts each figure by `cv.md`: `existing` when the same number appears there in context, `supportedByResume` when `cv.md` supports the fact but not the number, otherwise `derived-unverified`.
- When the user answers for a story's figures, add `**Provenance:**` followed by exactly one of `source: cv.md`, `user-stated YYYY-MM-DD` or `user-cannot-confirm`, alone on its line. Any text after the value makes the readers ignore the marker.
- Other single-line `**Label:** value` lines are allowed and ignored by the readers. Keep tables and `#`/`##` headings out of a story, since the readers stop at them, and keep code fences out too, since their content is skipped.

```markdown
### [Theme] Story Title
**Source:** Report #NNN — Company — Role
**S (Situation):** The context, in one line.
**T (Task):** What you were responsible for.
**A (Action):** What you did, specifically.
**R (Result):** What changed, with figures only if they are in cv.md.
**Reflection:** What you learned or would do differently.
**Best for questions about:** leadership, ambiguity, stakeholder conflict
```

## Stories

### [Architecture] Legacy insurance platform modernization
**Source:** Report #001 — Travelperk — Senior Software Engineer - Barcelona
**S (Situation):** A legacy insurance platform at CloudTech Services relied on ageing core modules.
**T (Task):** Lead the redesign of the platform's core modules as Team Lead.
**A (Action):** Redesigned the core modules, including user management, payments, messaging, and reporting systems.
**R (Result):** The legacy platform was modernized across those core modules (candidate to add real figures).
**Reflection:** Make the design document and migration plan explicit artefacts so the reasoning outlives the project.
**Best for questions about:** system design, legacy modernization, design documents, technical debt

### [Backend] Secure APIs, async messaging and queues
**Source:** Report #001 — Travelperk — Senior Software Engineer - Barcelona
**S (Situation):** Enterprise applications in insurance and payments needed better reliability and performance.
**T (Task):** Architect the backend integration and processing layer.
**A (Action):** Architected secure REST APIs, asynchronous messaging solutions with Amazon SES, and queue-based processing.
**R (Result):** Improved system reliability and performance (candidate to add real figures).
**Reflection:** Pair async processing with observability from the start so failures are visible.
**Best for questions about:** backend architecture, reliability, APIs, asynchronous processing

### [Leadership] Mentoring through code review
**Source:** Report #001 — Travelperk — Senior Software Engineer - Barcelona
**S (Situation):** A development team at CloudTech Services with mixed experience levels.
**T (Task):** Raise engineering quality as Team Lead.
**A (Action):** Mentored developers through code reviews, technical guidance, and knowledge-sharing sessions while promoting engineering best practices.
**R (Result):** Engineering best practices were promoted across the team.
**Reflection:** Track each mentee's growth goals explicitly rather than relying on review feedback alone.
**Best for questions about:** mentorship, raising the bar, code review culture

### [Delivery] Payment processing and video management platforms
**Source:** Report #001 — Travelperk — Senior Software Engineer - Barcelona
**S (Situation):** New payment processing and video management platforms needed third-party integrations.
**T (Task):** Lead their development.
**A (Action):** Led development, integrating third-party services and building scalable backend workflows.
**R (Result):** Both platforms were delivered with scalable backend workflows (candidate to add real figures).
**Reflection:** Bring product metrics into technical decisions earlier.
**Best for questions about:** ownership, payments domain, integrations, end-to-end delivery

### [Operations] Production support and risk management with DevOps
**Source:** Report #005 — Distribusion Technologies GmbH — Engineering Team Lead, B2B Portal (all genders)
**S (Situation):** Enterprise applications at CloudTech Services running in production with a separate DevOps team.
**T (Task):** Keep delivery safe and systems stable as Team Lead.
**A (Action):** Partnered with DevOps teams on CI/CD, deployments, monitoring, production support, technical planning, and risk management.
**R (Result):** Stable production delivery (candidate to add real figures or a concrete incident).
**Reflection:** Name a clear incident owner and write post-mortems so lessons carry across the team.
**Best for questions about:** incident management, operational excellence, production support, DevOps collaboration

### [Product] Scoping work with Product Owners in Agile Scrum
**Source:** Report #003 — Tether — Product Engineering Lead (QVAC)
**S (Situation):** Enterprise insurance and payment applications at CloudTech Services delivered in Agile Scrum teams with Product Owners, QA and stakeholders.
**T (Task):** As Team Lead, turn product requests into deliverable work on schedule.
**A (Action):** Collaborated with Product Owners, QA, and stakeholders on technical planning and risk management, and raised engineering constraints during planning.
**R (Result):** High-quality solutions delivered on schedule (candidate to add a concrete scope trade-off example).
**Reflection:** Raise scope-versus-reality risks earlier and propose an alternative path, not only the constraint.
**Best for questions about:** product partnership, pushing back on scope, prioritization, stakeholder management

### [Performance] Cutting a 24-hour process to 4–5 hours
**Source:** Report #007 — ElevenLabs — Full-Stack Engineer - Creative Agents
**S (Situation):** A process on the large-scale insurance enrollment platform at CloudTech Services took approximately 24 hours to run.
**T (Task):** Reduce execution time so the work completed reliably within the business day.
**A (Action):** Optimized the processes and the database operations behind them.
**R (Result):** Execution time dropped from approximately 24 hours to 4–5 hours (roughly 79–83% faster), per cv.md.
**Reflection:** Prepare the concrete bottleneck and the specific changes (queries, batching, indexing) before citing the figure; cv.md records only the outcome.
**Best for questions about:** performance, debugging across the stack, database optimization, asynchronous workflows

### [Reliability] Fixing recurring production issues in enrollment and payments
**Source:** Report #008 — ElevenLabs — Full-Stack Engineer (Backend Leaning) - Creative Agents
**S (Situation):** A large-scale insurance enrollment platform had recurring production issues.
**T (Task):** Improve application reliability.
**A (Action):** Troubleshot and resolved recurring production issues involving enrollment workflows, payment processing, background jobs, and email notifications.
**R (Result):** Improved application reliability (candidate to add real figures).
**Reflection:** Turn each recurring incident into a fix plus a check that would catch it next time.
**Best for questions about:** operating production systems, incident handling, background jobs, reliability

### [AI-assisted] Reviewing AI-assisted code in a production Laravel codebase
**Source:** Report #009 — Hospitable — Senior Product Engineer (Laravel - Remote)
**S (Situation):** At CloudTech Services the team builds production Laravel, PHP, Vue.js and React.js applications, and AI-assisted development tools (Claude Code, GitHub Copilot, Cursor) are used in day-to-day engineering work.
**T (Task):** Ship AI-assisted code without lowering quality on systems paying customers depend on.
**A (Action):** Use the tools day to day and review code as Team Lead through code reviews and technical guidance (candidate to add a specific, real example).
**R (Result):** Candidate to supply a real outcome; no figure in cv.md.
**Reflection:** Understand every generated line before it ships; review matters more when most code is generated.
**Best for questions about:** AI coding tools in production, code review, quality of AI-generated code

### [Leadership] Coordinating and guiding a 10+ engineer team
**Source:** Report #012 — Human Made — Engineering Manager - APAC
**S (Situation):** Enterprise insurance and payment applications at CloudTech Services, built by a team of 10+ engineers.
**T (Task):** Give the team direction as Team Lead.
**A (Action):** Coordinated and guided the team, providing direction on business operations, code structure, software architecture, and development practices.
**R (Result):** The team worked to a shared code structure and set of development practices (candidate to add real outcomes).
**Reflection:** Technical direction and people development are different jobs; the second needs its own routine, such as regular 1:1s and written growth goals.
**Best for questions about:** team leadership, setting direction, engineering standards

### [Collaboration] Coordinating across a 15+ engineer organisation
**Source:** Report #012 — Human Made — Engineering Manager - APAC
**S (Situation):** A broader engineering team of 15+ engineers at CloudTech Services working on related systems.
**T (Task):** Keep development activities aligned with business requirements.
**A (Action):** Coordinated development activities with the wider team to maintain alignment with business requirements.
**R (Result):** Development stayed aligned with business requirements (candidate to add real outcomes).
**Reflection:** Agree on shared practices with peer leads early so squads do not drift apart.
**Best for questions about:** cross-team alignment, working with other leads, consistency of practices

### [Product] NestJS admin dashboard for a health insurance platform
**Source:** Report #019 — Halter — Lead Software Engineer - Product & Engineering
**S (Situation):** A health insurance platform needed an internal tool for policy and plan management and related administrative actions.
**T (Task):** Build the admin dashboard.
**A (Action):** Built it with NestJS, PostgreSQL and Prisma, covering policy and plan management and the related administrative actions.
**R (Result):** Administrators manage policies and plans from one dashboard.
**Reflection:** Design the workflows with the admins who use the tool, not only from the ticket.
**Best for questions about:** product thinking, Node.js/NestJS backend work, building internal tools

### [Full-stack] NestJS + PostgreSQL admin dashboard for a health insurance platform
**Source:** Report #016 — Concord Visa — Senior Full-Stack Engineer
**S (Situation):** A health insurance platform at CloudTech Services needed an admin dashboard for policy and plan management.
**T (Task):** Build the dashboard as part of the Team Lead role.
**A (Action):** Built the admin dashboard with NestJS, PostgreSQL and Prisma, covering policy and plan management and related administrative actions.
**R (Result):** The dashboard supports policy and plan management and related administrative actions (candidate to add real outcomes).
**Reflection:** A typed ORM and a clear permission model matter most in admin tooling, where every action touches sensitive records.
**Best for questions about:** full-stack delivery, NestJS, PostgreSQL, admin tooling, sensitive data, permissions

### [Full-stack] NestJS + PostgreSQL + Prisma admin dashboard for a health insurance platform
**Source:** Report #017 — Hoxton Wealth — Senior Full Stack Engineer
**S (Situation):** A health insurance platform needed an admin tool for policy and plan management at CloudTech Services.
**T (Task):** Build the admin dashboard end to end.
**A (Action):** Built the dashboard with NestJS, PostgreSQL and Prisma, covering policy and plan management and related administrative actions.
**R (Result):** Admins manage policies, plans and related actions from one dashboard.
**Reflection:** Pick schema and ORM patterns early that keep administrative changes traceable.
**Best for questions about:** Node.js backends, full-stack delivery, data modelling, admin tooling
