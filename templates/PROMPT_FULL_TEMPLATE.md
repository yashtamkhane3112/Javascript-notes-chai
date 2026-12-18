# Full prompt template (Node, Express, MongoDB)

File: `prompts/<category>/<subject>-node-v1.md`
Style to copy: the learner's `cloudinary-prompt.md` (fixed rules with reasons, files in order, spec, tests, forbidden shortcuts, honest limits). The finished prompt must work ALONE, without the notes.

---

```
---
name: <subject>
version: 1.0
variant: full
stack: Node.js (ESM) + Express + MongoDB (Mongoose)
category: <category>
depends_on: []            # other prompt files that must be applied first
source_videos: []         # for example [16, 17]
placeholders: []          # every {{NAME}} used below
status: draft             # draft | reviewed
last_reviewed: 
---
```

# <Title>: full prompt

How to use: copy everything below the line and paste it into any AI assistant. Replace the {{PLACEHOLDERS}} (table below). Keep the logic identical.

---

You are a senior Node.js backend engineer. Build <what> that I can drop into any backend project. It must be domain-independent: names like {{ENTITY}} are placeholders, but the logic, order and rules below are fixed. Do not redesign the logic. If a detail is unspecified, choose the safer option and say so.

## Non-negotiable rules
1. <Rule>. Reason: <why, one clause>.
2. ...
(Numbered. Each rule has a reason. Put security and ordering rules here.)

## Placeholders
| Name | Meaning | Example |
|---|---|---|
| {{PROJECT_NAME}} | | |
| {{ENTITY}} | | |

## Data model
Fields, types, refs, indexes, hooks, schema methods. Say which fields are required and which are never returned to the client.

## Configuration
Environment variable NAMES only (never values). Which are required. What happens if one is missing.

## Files to create (exact paths, in this order)
1. `src/...`: purpose
2. `src/...`: purpose

## Specification
Routes, middleware order, function contracts, request and response shapes, error codes.
Use one response envelope for success and one for errors.

## Sample code (minimal, commented)
- Mark each block `TEACHER:` (what the video shows) or `UPGRADE:` (production improvement), and say why.

## Security
Secrets, validation, cookies, rate limits, anything that can be abused.

## Tests and acceptance checks
| Check | Command or request | Expected result |
|---|---|---|

## Output format
What the AI must return, in order: architecture summary, file tree, code file by file with no placeholders and no TODOs, how to run it, test results, limitations.

## Forbidden shortcuts
- 

## Limitations (honest)
- 
