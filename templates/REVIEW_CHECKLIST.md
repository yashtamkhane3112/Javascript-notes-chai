# Review checklist (four passes)

Every check must be done with a command or by reading the file, not from memory. Log every problem in `REVIEW.md`.

REVIEW.md log format:

| ID | Pass | File | Problem | Fix | Status |
|---|---|---|---|---|---|
| R-001 | R1 | notes/16-... | Line numbers for verifyJWT were wrong | Re-ran Select-String, corrected | fixed |

---

## R1: after each notes file (notes vs transcript vs repo)
- [ ] Every file path in the note exists in `sources/repo` (`Test-Path`).
- [ ] Every line number was taken from a command, and the lines really contain the code described.
- [ ] Every code block matches the repo exactly (no invented code).
- [ ] Every claim about what the teacher said can be found in the transcript. Unsure claims are marked `UNCLEAR:`.
- [ ] Mishearings fixed (mongoose, middleware, JWT, bcrypt, Cloudinary, Multer, aggregate). Hindi terms shown once in brackets.
- [ ] TEACHER, UPGRADE, DIFF, UNCLEAR, UNVERIFIED labels used and never mixed.
- [ ] Revise card is 10 lines at most and makes sense without reading the rest.
- [ ] Request flow table has path, lines, data in and out for every row.
- [ ] 5 revision questions have correct answers.
- [ ] Timestamp links open the right moment (spot check 3).

## R2: after each prompt (prompt vs repo vs its notes)
- [ ] Header block present and complete (name, version, variant, stack, category, depends_on, source_videos, placeholders, status).
- [ ] File name follows the naming rule in AGENTS.md section 8.
- [ ] Every path, package name, function name and env var name in the prompt exists in the repo (check with commands). Package versions match `package.json`.
- [ ] Every {{PLACEHOLDER}} is listed in the header and defined in the table, and none is used but undefined.
- [ ] Rules each have a reason. No rule contradicts another.
- [ ] Acceptance checks are real requests or commands with an expected result.
- [ ] No real secrets. `.env.sample` values are not copied.
- [ ] Prompt works alone (does not say "see notes").
- [ ] TEACHER and UPGRADE are labeled in sample code.
- [ ] Short variant keeps every rule that would break the feature if ignored.
- [ ] Neutral variant has no Express or Mongoose syntax outside the "original stack" section.
- [ ] If a Cloudinary or RBAC prompt already exists in the learner's repo, this prompt links to it instead of copying it.

## R3: Step 6, whole set
- [ ] Re-check 3 random notes files against their transcripts (different from the ones checked in R1).
- [ ] Every `depends_on` points to a file that exists. No circular dependencies.
- [ ] `prompts/INDEX.md` lists every prompt file, and every listed file exists.
- [ ] Names, categories and versions are consistent everywhere.
- [ ] `SETUP_STEPS.md` order is valid: nothing uses a file, package or env var before it is created.
- [ ] No `UNCLEAR` or `UNVERIFIED` item is left unlisted. Collect them in one table in REVIEW.md.
- [ ] MEMORY table matches the files that really exist.

## R4: Step 7, fresh eyes
- [ ] Pick 3 prompts (one auth or tokens, one file-handle or data-modelling, one other). Pretend you are a new AI with ONLY that file. Could you build the feature? Write down every point where you would have to guess, and fix the prompt.
- [ ] Search all files for secrets: `Select-String -Path (Get-ChildItem -Recurse -File notes,prompts) -Pattern "mongodb\+srv|api_secret|SECRET=|password"` and check each hit.
- [ ] Every file opens, has a title, and renders as clean Markdown.
- [ ] Top 10 important points are in REVIEW.md, ranked, each with a chapter number.
- [ ] `ALL_NOTES.md` contains all notes in order, with no file missing.
- [ ] Final list of files and counts matches MEMORY.
