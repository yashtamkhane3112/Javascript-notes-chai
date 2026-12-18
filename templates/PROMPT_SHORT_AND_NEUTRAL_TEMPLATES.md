# Short and neutral prompt templates

Two more variants of every big or transferable topic. Both must work alone.

---

## A. SHORT variant (Node, Express, MongoDB): about one page

File: `prompts/<category>/<subject>-node-v1-short.md`
Use for: quick jobs and small changes, when the full prompt is too heavy.
Only for big topics: auth, file-handle, data-modelling, error-handling, aggregation, register.

```
---
name: <subject>
version: 1.0
variant: short
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: <category>
depends_on: []
source_videos: []
placeholders: []
status: draft
last_reviewed: 
---
```

# <Title>: short prompt

Copy everything below the line into any AI. Replace the {{PLACEHOLDERS}}.

---

Role: senior Node.js backend engineer.
Task: <one sentence>.
Stack: Node (ESM), Express, Mongoose.
Placeholders: {{A}} = ..., {{B}} = ...

Files to create (in order):
1. `src/...`
2. `src/...`

Rules (8 at most, the ones that break things if ignored):
1.
2.

Acceptance checks:
- <request or command> -> <expected result>

Do not:
- 

Full version for more detail: `<path of the full prompt>`

---

## B. NEUTRAL variant (any stack)

File: `prompts/<category>/<subject>-neutral-v1.md`
Use for: any topic where the PATTERN transfers (auth, error handling, data modelling, file upload, aggregation, register flow). Skip it for purely Node-specific topics.
Rule: describe behaviour and responsibilities, not Express or Mongoose syntax. The AI maps the pattern to the target stack.

```
---
name: <subject>
version: 1.0
variant: neutral
stack: any (target set by {{TARGET_STACK}})
category: <category>
depends_on: []
source_videos: []
placeholders: [TARGET_STACK, ...]
status: draft
last_reviewed: 
---
```

# <Title>: stack-neutral prompt

Copy everything below the line into any AI. Set {{TARGET_STACK}} (for example "Python + FastAPI + PostgreSQL" or "Java + Spring Boot + MySQL").

---

You are a senior backend engineer working in {{TARGET_STACK}}. Implement the pattern below using that stack's normal tools and conventions. The behaviour and rules are fixed; the syntax is yours to choose.

## Pattern in one paragraph

## Components and their responsibilities
| Component | Responsibility | Typical home in {{TARGET_STACK}} |
|---|---|---|

## Data contract
Entities, fields, relations, what is never returned to the client.

## Flow (numbered, in order)
1.
2.

## Rules (each with its reason)
1.
2.

## How this was done in the original stack (for reference only)
Node, Express, Mongoose: <names of the pieces and what each did>. Map each to the nearest idea in {{TARGET_STACK}} and say where there is no equal.

## Acceptance checks (behaviour, not syntax)
| Request or action | Expected result |
|---|---|

## Forbidden shortcuts
- 

## Limitations (honest)
- 
