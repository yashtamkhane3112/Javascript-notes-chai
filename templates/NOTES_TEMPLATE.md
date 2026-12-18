# Notes template (copy this structure for every video)

File name: `notes/NN-slug.md`  (example: `notes/16-access-refresh-token-middleware.md`)
Rules: detailed, plain English, short sentences. Mark sections that do not apply as `N/A`.

---

# NN: <video title>

- Source: https://www.youtube.com/watch?v=<ID>
- Transcript used: <language and which track: original or translated>
- Repo files: <paths, or "none (concept video)">
- Group: <topic group, or none>
- Status: draft | reviewed (R1 date)

## 0. Revise card (read this first, 10 lines at most)
- Goal of this video in one line:
- Use this when: <one line, for example "your app needs login that survives token expiry">
- 5 key points:
  1.
  2.
  3.
  4.
  5.
- The one thing people get wrong:

## 1. What the teacher taught (5 to 10 lines)

## 2. Concepts in simple words
| Term (Hindi term if used) | Simple meaning | Small example | Why it matters |
|---|---|---|---|

## 3. Where and why (what goes where)
For each piece: where it lives in the project, and why it is placed there and not somewhere else.

## 4. Request flow (only if the video has a request path)
Text diagram:
`Client -> Route -> Middleware -> Controller -> Model -> DB -> Response`

| # | Step | File path | Lines (repo main) | What happens | Data in -> data out |
|---|---|---|---|---|---|
| 1 | Client sends POST /api/v1/... | n/a | n/a | | |
| 2 | Route matches | src/routes/... | | | |

## 5. Code walkthrough
For each important file:

**File:** `src/...` (lines X to Y)
```js
// only the important part, 40 lines at most
```
- Lines X to Y: what this does.
- Why it is written this way:
- What breaks if you remove it:

## 6. Setup steps (numbered, each with a check)
1. <action>
   Check: `<command>` -> expect `<result>`

## 7. Best practice
- TEACHER: what he does and says.
- UPGRADE: what production code adds, with a small sample, and why.

## 8. Gotchas and common mistakes

## 9. Production checklist
- [ ] 

## 10. Revision questions (5, with answers)
1. Q: 
   A: 

## 11. Timestamp index
| Time | Topic | Link |
|---|---|---|
| 12:34 | <topic> | https://www.youtube.com/watch?v=<ID>&t=754s |

## 12. DIFF / UNCLEAR / UNVERIFIED
- DIFF:
- UNCLEAR:
- UNVERIFIED (code only spoken, not in repo):

## 13. Connects to
- Earlier notes this depends on:
- Later notes that use this:
- Prompt file(s) made from this:
