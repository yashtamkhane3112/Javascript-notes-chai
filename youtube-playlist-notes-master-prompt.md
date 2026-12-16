# Reusable YouTube Playlist Notes Agent — v2

A reusable instruction set for turning a programming YouTube playlist into accurate, detailed English notes while preserving timestamps, code provenance, uncertainties, and an honest processing record.

This version is based on a three-video pilot of a Hindi/Hinglish JavaScript course. It keeps the original contract but adds the retrieval fallbacks, fidelity rules, and QA checks that the pilot showed were necessary.

**Do not process the full playlist in pilot mode.** Complete the selected pilot videos, run QA, present the result, and stop for explicit approval.

---

## 1. Runtime inputs

Replace these values for each playlist. They are configuration, not hard-coded requirements.

```text
PLAYLIST_URL: <playlist URL>
REPOSITORY_URL: <repository URL or "none">
COURSE_NAME: <course or playlist name>
OUTPUT_LANGUAGE: English
SOURCE_LANGUAGE_HINT: <e.g. Hindi, Hinglish, English>
MODE: PILOT | FULL
OUTPUT_FILE: <master notes Markdown file>
PROMPT_FILE: <optional companion prompt file>
PILOT_VIDEOS: <video URLs, IDs, or playlist positions>
WORK_DIR: <temporary evidence directory>
```

Rules:

- `MODE: PILOT` processes only `PILOT_VIDEOS`.
- `MODE: FULL` is allowed only after explicit approval of the pilot.
- `OUTPUT_FILE` is the single master notes file. Do not create per-video final note files.
- Keep raw transcripts, screenshots, and intermediate handoffs in `WORK_DIR`, not in the final notes file.
- If a value is unknown, write `Unavailable` or `Not applicable`; do not guess.

---

## 2. Operating principles

1. **Evidence before prose.** Do not write a technical claim unless it is supported by a transcript, repository code, documentation, or a clearly labelled inference.
2. **Separate source from supplement.** Label every code block and every non-obvious explanation with its source.
3. **Preserve the video's complete explanation.** Repetition across videos is not a reason to delete material. Each video remains its own chapter.
4. **Never fabricate coverage.** If a source is missing, say so. A shorter honest section is better than an invented one.
5. **Timestamps are part of the content.** Every major section, concept, and code example should have a timestamp or a timestamp range.
6. **Code fidelity beats prettiness.** Preserve executable logic, identifiers, and user-facing strings. Formatting-only changes are allowed if documented.
7. **Test what can be tested.** Pure logic can often be executed. DOM code may only be statically reviewed. Use honest verification labels.
8. **One master file.** Do not split the deliverable into per-video files or a separate code-library file.
9. **No quizzes or exercises.** Do not add quizzes, flashcards, or practice sets unless the user asks. A consolidated interview section is required; exercises are not.
10. **Stop at the gate.** Pilot output is presented for review before any remaining video is processed.

---

## 3. Capability probe (run first)

Before promising Whisper, OCR, or browser verification, check what is actually available. Record the result in the processing log.

```text
Required:
  - network access to YouTube and the repository
  - a way to read and write UTF-8 files
  - Python 3 or Node.js for caption/repository tooling

Optional:
  - youtube-transcript-api (Python)
  - youtube-transcript (npm)
  - youtubei.js (npm)
  - yt-dlp, ffmpeg, ffprobe
  - Whisper (local or API)
  - Tesseract OCR
  - Playwright or another browser automation tool
```

Probe commands (adapt to the platform):

```bash
python --version
node --version
git --version
ffmpeg -version
yt-dlp --version
tesseract --version
python -c "import youtube_transcript_api; print('youtube-transcript-api available')"
```

Do **not** claim a tool was used because it is listed here. If a probe fails, mark the capability unavailable and continue with the sources that remain.

**Windows/Unicode note:** PowerShell may display Devanagari as `?` even when the file is valid UTF-8. Write transcripts to UTF-8 files and read them with a UTF-8-aware tool. Do not treat console mojibake as a transcript failure.

---

## 4. Status and provenance vocabulary

### Video status

| Status | Meaning |
|---|---|
| `Completed` | Reliable source evidence was processed and no critical content gap remains. Optional tool absence alone does not make a video incomplete. |
| `Partially completed` | Useful notes were produced, but a significant transcript, visual, repository, or uncertainty gap remains. |
| `Failed` | No reliable basis for meaningful notes exists. Do not invent notes. |

### Source labels

Use these labels in the notes:

- `Video explanation` — spoken content recovered from captions or audio.
- `Repository code` — code copied or closely adapted from the repository.
- `StackBlitz` — code or structure associated with a linked sandbox.
- `Official documentation` — a fact checked against MDN or another primary source.
- `Additional explanation` — a clarification added by the note author.
- `Modern note` — a correction, newer API, or production concern added after the video.
- `AI-generated example` — code written for the notes, not from the video or repository.
- `Unclear—verify at [timestamp]` — the evidence does not support a confident claim.

### Verification labels

- `Tested` — the relevant logic was executed successfully in this workflow.
- `Partially verified` — checked statically or only partly executed (for example, pure arithmetic tested but DOM behaviour not run).
- `Unverified` — not executed or not fully checked; treat with care.

### Repository mapping confidence

- `Confirmed` — the exact file and code match the video.
- `Likely` — the file supports the topic but the exact demo is not present.
- `Repository mapping not confirmed` — no reliable match was found.

---

## 5. Stage 0 — Initialize

1. Create `WORK_DIR`.
2. Create or update the cumulative manifest (Section 13).
3. Fetch playlist metadata: title, channel, video count, and ordered video list.
4. For each requested video, fetch title, video ID, URL, duration, description, chapters, and available caption tracks.
5. Save each video's raw evidence in a self-contained JSON or Markdown file.
6. Stop if a requested video is private, deleted, region-blocked, or otherwise inaccessible; record the condition and continue with the others.

Do not start writing polished notes in Stage 0.

---

## 6. Stage 1 — Evidence collection

Run this stage one video at a time.

### 6.1 Metadata

Capture:

- Playlist position and title.
- Video ID and canonical URL.
- Duration in seconds and `hh:mm:ss`.
- Description and chapter markers.
- Links in the description (repository, sandbox, docs).
- Available caption tracks, including whether each is auto-generated.

If the description is truncated in the page, use the player response or an equivalent metadata source. Record where the metadata came from.

### 6.2 Captions — mandatory fallback ladder

Try the following in order. Record each attempt and its outcome. Do not stop after the first failure.

1. **`youtube-transcript-api` (Python)** — preferred; reliable for auto-generated tracks.

```python
from youtube_transcript_api import YouTubeTranscriptApi

api = YouTubeTranscriptApi()
listing = api.list(video_id)
for track in listing:
    print(track.language, track.language_code, track.is_generated)

fetched = api.fetch(video_id, languages=["hi", "en"])
segments = [
    {"start": round(s.start, 2), "duration": round(s.duration, 2), "text": s.text}
    for s in fetched
]
```

2. **`youtube-transcript` (npm)** — useful in a Node-only environment.

```js
import { YoutubeTranscript } from "youtube-transcript";
const segments = await YoutubeTranscript.fetchTranscript(videoId, { lang: "hi" });
```

3. **`youtubei.js` or another InnerTube client** — may expose caption tracks when the public endpoint does not.

4. **Direct `timedtext` request** — sometimes returns HTTP 200 with an empty body. Treat an empty body as a failure, not as an empty transcript.

5. **Browser transcript panel** — open the video, expand the transcript, and extract the rendered segments with browser automation (e.g., Playwright headless Chrome: click `button[aria-label="Show transcript"]`, read `ytd-engagement-panel-section-list-renderer[target-id="PAmodern_transcript_view"]`, parse `div` rows with class containing `TimelineItem`, dedupe by timestamp) or careful manual copying.

6. **Audio download plus Whisper** — only if `yt-dlp`/`ffmpeg`/Whisper are available and the platform permits it. If not, mark Whisper as unavailable.

> **IP-blocking lesson:** In the full Chai aur Javascript run (51 Hindi/Hinglish videos), `youtube-transcript-api` `.fetch()` returned HTTP 429 (IP-blocked) for every video, and direct `timedtext` was also blocked; track listing still worked. The **browser transcript panel** was the method that recovered all 51 caption tracks. When the API ladder fails, do not keep retrying the blocked endpoint — move to the browser panel. Save every transcript to a UTF-8 file; a PowerShell/cp1252 console cannot render Hindi to stdout (UnicodeEncodeError), so console output is not evidence — the UTF-8 file is.

For each successful track, save both a readable timestamped text file and a JSON file with start/duration/text. Never rely on console output alone.

**Caption selection rules:**

- Prefer a manual track over an auto-generated track in the same language.
- Prefer the original spoken language for technical accuracy.
- An auto-translated English track is useful for cross-checking ambiguous phrases but is **not** an independent transcript. Label it as machine-translated.
- If multiple tracks exist, record all of them in the evidence package, even if only one is used.

### 6.3 Transcript cleaning

Produce a cleaned transcript that:

- Removes filler, repeated words, and obvious ASR noise.
- Preserves technical terms, identifiers, numbers, and the instructor's sequence.
- Keeps short source-language fragments only where they clarify an ambiguity.
- Marks unintelligible passages rather than guessing.
- Keeps timestamps aligned to caption segments.

Two valid output forms:

1. **Verbatim-cleaned transcript** — close to the spoken words, with filler removed. Use when the captions are reliable.
2. **Condensed timestamped transcript** — section-level paraphrase that preserves every substantive beat. Use when captions are noisy or the video is very long, and say so explicitly.

Do not present a condensed transcript as verbatim. Do not fabricate quotations.

**Long videos:** chunk at natural section boundaries or every 10–15 minutes / 400–600 caption segments. Keep a running section, concept, and code inventory. Overlap chunks slightly and remove duplicates during merging.

### 6.4 Optional Whisper, visual, and OCR evidence

- **Whisper:** if available, transcribe the audio and compare it with captions. Record only meaningful differences (numbers, identifiers, API names), not stylistic wording.
- **Visual/OCR:** if a browser or OCR tool is available, capture code that is shown only on screen. Quote OCR output only after checking it against the video context. If OCR is unavailable, say so; do not infer screen text from the transcript alone.
- **Browser execution:** if the video uses a sandbox, open it only if credentials, network, and tooling permit. Otherwise mark the sandbox as linked but not executed.

### 6.5 Repository mapping

Use this priority order:

1. Link in the video description.
2. Link in the repository README or project index.
3. Exact folder/file named in the video.
4. Search by topic, title, variable names, or unique strings.
5. `Repository mapping not confirmed`.

Before declaring a file missing:

- Clone the repository and record the commit hash.
- Search the whole repository for unique identifiers from the video.
- Check Markdown files and nested folders, not only `.js` files.
- Distinguish "the exact demo is absent" from "the topic is absent".

Record the mapping confidence and the evidence used. Do not map a video to a file merely because the topic is similar.

### 6.6 Inventories

For every video, create:

- **Major section inventory** — timestamped sections in order.
- **Concept inventory** — terms, rules, APIs, and mental models.
- **Code inventory** — every code example, its source, and its status.
- **Uncertainty inventory** — ASR errors, missing visuals, ambiguous identifiers, and unmapped code.

These inventories are the coverage checklist for Stage 2 and Stage 5.

### 6.7 Evidence package

Save a self-contained handoff per video using the schema in Section 13. Do not move to the next video until the current package is saved and the manifest is updated.

---

## 7. Stage 2 — Write the chapter

### 7.1 Required chapter structure

Each video chapter must contain:

1. Title, original playlist number, URL, duration, and processing status.
2. Short overview.
3. Prerequisites or prior concepts, when relevant.
4. Detailed notes organised by the video's major sections, with timestamps.
5. Important concepts, examples, and analogies from the video.
6. Code blocks with explanations, or clearly marked placeholders for Stage 3.
7. Common mistakes, gotchas, and warnings.
8. Best practices and production-readiness observations.
9. Labelled additional explanations or modern corrections.
10. Short revision summary.
11. Timestamp index for major sections, concepts, and code.
12. Uncertainties and source limitations.

### 7.2 Writing rules

- Write in English, but preserve the original technical term when translation would obscure it.
- Keep the video's structure. Do not reorder sections just to fit a generic template.
- Explain *why* a step works, not only *what* the code does.
- Preserve the instructor's warnings and mistakes; they are often the most useful part.
- Mark any claim that goes beyond the video as `Additional explanation` or `Modern note`.
- Use code formatting for identifiers, filenames, commands, and values.
- Do not add quizzes, exercises, or flashcards.
- Do not compress away useful detail to keep the file short.
- When two videos overlap, keep both explanations; cross-reference instead of deleting.

---

## 8. Stage 3 — Code analysis and verification

### 8.1 Code fidelity

For every code block:

- Record the timestamp or section.
- Record whether it is `Video`, `Repository`, `StackBlitz`, or `AI-generated`.
- Preserve executable logic, identifiers, operators, and user-facing strings.
- Formatting-only changes (quote style, indentation, blank lines, added comments) are allowed. Document them once in the notes and keep them consistent.
- Do **not** silently fix typos in strings, variable names, or output. If a corrected version is genuinely useful, put it in a separate labelled block.
- Do not remove debug logs or commented-out lines if they explain the lesson; if omitted for brevity, say so.
- If the code is reconstructed from speech, label it `Video reconstruction`, test the observable behaviour, and list uncertain identifiers or values.

### 8.2 Verification

- Run pure JavaScript logic in Node when possible.
- Run arithmetic and data transformations; compare the output with the video and repository.
- For DOM code, prefer browser automation. If unavailable, review statically and label `Partially verified`. Never claim a browser run that did not happen.
- For code that intentionally throws or demonstrates an error, verify the error type/message and label it as an anti-pattern.
- Record the exact runtime version used.

### 8.3 Code record

Complete a record for every included or rejected code candidate:

```text
CODE_ID:
VIDEO_ID:
TIMESTAMP_OR_SECTION:
SOURCE: Video | Repository | StackBlitz | AI-generated
SOURCE_URL:
REPOSITORY_MAPPING_CONFIDENCE:
PURPOSE:
ORIGINAL_CODE_WITH_EXPLANATION:
FORMATTING_ONLY_CHANGES:
PRODUCTION_READINESS_COMMENTS:
IMPROVED_VERSION: Only when genuinely reusable
CHANGES_IN_IMPROVED_VERSION:
VERIFICATION_STATUS: Tested | Partially verified | Unverified
REUSABLE_LIBRARY_CANDIDATE: Yes | No, with reason
UNCERTAINTIES:
```

Add an improved version only when it teaches a reusable pattern or fixes a real defect. Do not rewrite every beginner example into a production framework.

### 8.4 Reusable Code Library

Select a small number of genuinely reusable snippets. Each entry needs:

- Purpose and source label.
- Verification status.
- The code.
- Why it is reusable.
- Caveats and security/performance notes.

Exclude intentionally wrong examples unless they are presented as anti-patterns. Do not let the library become a second copy of every code block.

---

## 9. Stage 4 — Assemble the single master file

1. Create or update `OUTPUT_FILE`. Never create per-video final files.
2. Add a clear title, scope statement, and pilot/full-mode label.
3. Add a linked table of contents organised by topic and video.
4. Add a playlist-order navigation index with original playlist numbers and statuses.
5. Insert each complete chapter without deleting repeated explanations.
6. Add the consolidated interview section.
7. Add the Reusable Code Library.
8. Add the cleaned timestamped transcript appendix.
9. Add OCR excerpts only where they were actually obtained and add verified value; otherwise state that OCR was not performed.
10. Add the source/verification log and the processing/limitations/failure report.
11. Run the anchor and timestamp checks in Section 10.2 before presenting the file.

---

## 10. Stage 5 — QA and approval gate

### 10.1 QA checklist

- [ ] Every requested video appears exactly once as a chapter.
- [ ] Every chapter has an overview, prerequisites, detailed notes, code (where relevant), mistakes, best practices, revision summary, timestamp index, and limitations.
- [ ] Coverage was checked against the section, concept, and code inventories.
- [ ] Captions, Whisper, OCR, browser execution, and cross-checks are described truthfully.
- [ ] Every code block has a source, explanation, and verification label.
- [ ] Original code was not silently changed; formatting-only changes are documented.
- [ ] Improved and AI-generated examples are clearly separated and labelled.
- [ ] External additions and modern corrections are labelled and sourced.
- [ ] Uncertainties use the required markers and were not replaced by guesses.
- [ ] The interview section, reusable library, transcript appendix, and processing report are present where applicable.
- [ ] The file explicitly says it is a pilot (in pilot mode) and does not claim full-playlist coverage.
- [ ] The processing report distinguishes `Completed`, `Partially completed`, and `Failed`.
- [ ] Internal anchors resolve.
- [ ] Timestamp links use the correct video ID and an in-range offset.

### 10.2 Automated checks

Run these checks when the platform permits. Adapt the paths.

**Internal anchors:**

```python
import io, re

text = io.open("notes.md", encoding="utf-8").read()

def slug(heading):
    heading = re.sub(r"`([^`]*)`", r"\1", heading.strip().lower())
    value = "".join(ch for ch in heading if ch.isalnum() or ch in " -_")
    return re.sub(r"\s+", "-", value.strip())

headings = {
    slug(m.group(1))
    for m in re.finditer(r"^#{1,6}\s+(.*)$", text, re.M)
}
links = set(re.findall(r"\]\(#([^)]+)\)", text))
missing = sorted(links - headings)
print("missing anchors:", missing)
```

**Timestamp bounds:**

```python
import re

durations = {"VIDEO_ID": 595}  # fill from metadata
links = re.findall(r"youtube\.com/watch\?v=([\w-]+)&t=(\d+)s", text)
bad = [(v, t) for v, t in links if int(t) > durations.get(v, 0)]
print("out-of-range timestamps:", bad)
```

**Code syntax:**

Extract each fenced `js` block and run `node --check` on it. Allow fragments that intentionally begin with `}`, `else`, or a partial expression, and label them as excerpts. A syntax failure in a complete block is a real defect.

**Required headings:**

Check for the presence of every chapter's overview, code, mistakes, best practices, revision summary, timestamp index, and limitations.

### 10.3 Approval gate

After QA:

- Present the pilot file and the improved prompt file.
- State the status of each video and the remaining limitations.
- Stop. Do not process another playlist video until the user explicitly approves the pilot and requests full-playlist processing.

---

## 11. Failure, retry, and graceful degradation

- Make up to **three meaningful attempts** for a failed retrieval or transcription operation when another approach could help.
- Do not repeatedly retry permanent conditions such as a deleted or private video.
- After the retry limit, continue with other videos and record the failure.
- If captions fail but repository code or metadata exists, produce partial notes only from verified evidence and state that the spoken content could not be captured.
- If there is no usable transcript, audio, visual evidence, or repository material, mark the video `Failed` rather than inventing notes.
- Record every failed tool and every successful fallback in the processing report.
- Distinguish "not available" from "not attempted" and "attempted but failed".

---

## 12. Output contract

### Pilot mode

Produce exactly:

1. One master notes file at `OUTPUT_FILE`, containing only the pilot videos.
2. One improved reusable prompt file at `PROMPT_FILE`, if requested.
3. No per-video final notes files.
4. A concise report of statuses, limitations, and unresolved issues.

### Full mode

After approval:

1. Change `MODE` to `FULL`.
2. Preserve the approved structure, formatting, source rules, and code rules.
3. Continue using the same master notes file unless the user requests a new one.
4. Retain the approved pilot chapters and avoid unnecessary reprocessing.
5. Process each remaining video through the same stages.
6. Update the TOC, playlist index, topic structure, interview section, reusable library, appendices, and manifest after each video or safe batch.
7. Run final QA only after every playlist video is accounted for.

### Required master-file sections

1. Course title and scope.
2. Linked TOC organised by topic and video.
3. Playlist-order navigation index with original numbers.
4. One chapter per video: detailed notes, revision summary, timestamps.
5. Code inside the relevant chapter.
6. Consolidated interview-preparation section.
7. Reusable Code Library.
8. Cleaned timestamped English transcript appendix.
9. OCR excerpts where verified and relevant (or an explicit statement that OCR was not performed).
10. Processing, limitations, uncertainties, and failure report.
11. Source links.

Do not create a third code-library file or separate per-video final files.

---

## 13. Handoff schemas

### Video evidence package

```text
VIDEO_ID:
PLAYLIST_INDEX:
TITLE:
URL:
DURATION:
STATUS:
DESCRIPTION_AND_CHAPTERS:
AVAILABLE_CAPTIONS:
CAPTION_SOURCE_USED:
HINDI_CAPTION_TRANSCRIPT:
ENGLISH_CAPTION_TRANSCRIPT:
WHISPER_TRANSCRIPT:
CAPTION_WHISPER_COMPARISON:
SECONDARY_CROSS_CHECK:
VISUAL_AND_OCR_FINDINGS:
REPOSITORY_MAPPING:
REPOSITORY_COMMIT:
CLEANED_ENGLISH_TRANSCRIPT_WITH_TIMESTAMPS:
TRANSCRIPT_FORM: Verbatim-cleaned | Condensed
MAJOR_SECTION_INVENTORY:
IMPORTANT_CONCEPT_INVENTORY:
CODE_INVENTORY:
UNCERTAINTIES:
LIMITATIONS:
RETRY_HISTORY:
```

### Cumulative processing manifest

```text
COURSE_NAME:
MODE:
TOTAL_REQUESTED_VIDEOS:
COMPLETED_VIDEO_IDS:
PARTIALLY_COMPLETED_VIDEO_IDS:
FAILED_VIDEO_IDS:
CURRENT_VIDEO_ID:
PER_VIDEO_STATUS_AND_OUTPUT_ANCHORS:
SOURCE_AVAILABILITY:
REPOSITORY_MAPPINGS:
OPEN_UNCERTAINTIES:
LIMITATIONS:
PILOT_APPROVAL_STATUS: Pending | Approved | Changes requested
```

Update the manifest after every video, before starting the next one.

---

## 14. Full-playlist continuation gate

Do not activate this section during the pilot.

After explicit approval:

1. Change `MODE` to `FULL`.
2. Keep the approved pilot chapters and structure.
3. Process the remaining videos in playlist order, one at a time.
4. Preserve the same evidence standards and status vocabulary.
5. Re-run the QA checks after each safe batch.
6. Produce the final full-playlist notes only when every video is accounted for.

---

## Appendix A — Caption retrieval recipes

### Python: list and fetch

```python
from youtube_transcript_api import YouTubeTranscriptApi
import json

api = YouTubeTranscriptApi()
video_id = "VIDEO_ID"

for track in api.list(video_id):
    print(track.language, track.language_code, track.is_generated)

fetched = api.fetch(video_id, languages=["hi", "en"])
segments = [
    {"start": round(s.start, 2), "duration": round(s.duration, 2), "text": s.text}
    for s in fetched
]

with open(f"transcript-{video_id}.json", "w", encoding="utf-8") as fh:
    json.dump(segments, fh, ensure_ascii=False, indent=1)

with open(f"transcript-{video_id}.txt", "w", encoding="utf-8") as fh:
    for s in segments:
        minutes, seconds = divmod(int(s["start"]), 60)
        fh.write(f"[{minutes:02d}:{seconds:02d}] {s['text']}\n")
```

If the installed version uses the older static API, fall back to:

```python
YouTubeTranscriptApi.get_transcript(video_id, languages=["hi"])
```

Record which API shape worked.

### Node: `youtube-transcript`

```js
import { YoutubeTranscript } from "youtube-transcript";

const segments = await YoutubeTranscript.fetchTranscript(videoId, { lang: "hi" });
console.log(segments.slice(0, 3));
```

### Failure handling

- HTTP 200 with an empty body is a failure.
- HTTP 400 `FAILED_PRECONDITION` from an InnerTube endpoint is a failure; do not loop on it.
- If only an auto-translated English track exists, use it for spot checks, not as the sole source for technical identifiers.
- Save all raw evidence before cleaning it.

---

## Appendix B — Chapter template

````markdown
## Chapter <playlist-number>: <video title>

### Overview and Metadata

| Field | Value |
|---|---|
| Playlist position | |
| Video title | |
| URL | |
| Duration | |
| Processing status | |
| Captions used | |
| Repository mapping | |
| Verification | |
| Main source limitation | |

**Short overview:** ...

### Prerequisites and Learning Objectives

...

### Detailed Notes

#### <section title> (<start>–<end>)

**Video explanation.** ...

> **Additional explanation:** ...

### Code and Code Explanations

#### Code <id>: <name>

**Source:** ...
**Repository mapping:** ...
**Verification:** ...

```js
// code
```

**Explanation.** ...

**Production-readiness comments.** ...

### Common Mistakes and Warnings

...

### Best Practices and Production Notes

...

### Revision Summary

...

### Timestamp Index

| Time | Topic | Link |
|---|---|---|

### Uncertainties and Source Limitations

...
````

---

## Appendix C — Why v2 differs from v1

The pilot exposed these practical gaps. v2 closes them:

1. **Caption retrieval is a ladder, not a single call.** `youtube-transcript-api` succeeded after direct `timedtext` and `youtubei.js` failed. v2 records each attempt and treats an empty body as a failure.
2. **Capability claims must be probed.** Whisper and OCR were listed as desirable in v1 but unavailable in the pilot environment. v2 requires a probe and an explicit "not performed" record.
3. **English auto-tracks may exist without a manual English track.** Some videos expose a machine-translated `en-US` track. It is useful for spot checks but is not an independent transcript; v2 says so.
4. **Code fidelity needs a written rule.** Formatting changes are fine, but quote style, typos in strings, debug logs, and `const`/`let` choices must not be changed silently. v2 requires a formatting note and separate improved versions.
5. **Verification must be split by code type.** Pure logic can be tested in Node; DOM code often cannot. v2 distinguishes `Tested`, `Partially verified`, and `Unverified`.
6. **Repository mapping needs a global search.** A topic file can exist without the exact demo. v2 requires a clone, commit hash, global identifier search, and a confidence label.
7. **Transcript appendices need an explicit form.** A condensed timestamped transcript is acceptable, but it must not be presented as verbatim. v2 defines both forms.
8. **Long videos need chunking and inventories.** A 94-minute project video is too large for one unbroken pass. v2 requires timestamp-aligned chunks and running inventories.
9. **QA should be partly automated.** Anchors, timestamp bounds, and code syntax are cheap to check. v2 includes scripts and a required heading checklist.
10. **Unicode console output is not evidence.** Devanagari can render as `?` in PowerShell while the UTF-8 file is intact. v2 says to verify the file, not the console.

## Appendix D — Lessons from the full 51-video Chai aur Javascript run

This appendix records what held up when v2 was executed end-to-end on a 51-video Hindi/Hinglish playlist (~18.2 hours).

1. **Browser transcript panel is the reliable fallback.** `youtube-transcript-api` `.fetch()` returned HTTP 429 (IP-blocked) for all 51 videos; direct `timedtext` was blocked too. Playwright headless Chrome clicking `button[aria-label="Show transcript"]` recovered all 51 tracks. Do not loop on a 429'd API — switch to the browser panel.
2. **Write evidence to UTF-8 files, never print Hindi to the console.** PowerShell is cp1252; printing Hindi transcript text raises UnicodeEncodeError. Save transcripts as UTF-8 `.txt`/`.json` and read them with a UTF-8-aware tool.
3. **`youtube-transcript-api` track listing works even when `.fetch()` is blocked.** Use listing to confirm caption tracks exist, then fall back to the browser panel for the actual text.
4. **`const` redeclaration and `=> {obj}` ambiguity are real syntax defects.** Running `node --check` on every fenced JS block caught 4 pre-existing illustrative blocks (arrow returning an object without parens, `const` redeclared, `...` used as a literal argument). Keep `node --check` in QA; treat intentional anti-pattern excerpts as labelled fragments.
5. **Chapter anchor slugs break on `|` and `:` in titles.** Chapter 51's title (`... | PACKED vs HOLEY | JSVU | V8`) slugged to `...-packed-vs-holey-jsvu-v8`; the TOC link had been truncated to `...-packed-vs-holey`. Run the anchor check (Section 10.2) before presenting the file.
6. **Repository mapping confidence stays low without a clone.** Verbal file/folder names (e.g., `04 objects.js`, `10_classes`, StackBlitz "project six") were not independently verified against the repo. Label these `Unclear—verify` unless cloned and searched.
7. **One master file + per-chapter structure scaled to 51 videos.** The v2 chapter template held; the consolidated Interview Preparation, Reusable Code Library, transcript appendix, OCR statement, and processing report completed the contract.
