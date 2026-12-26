# AGENTS.md

## Project overview

Cross-browser extension (Chrome, Firefox, Edge) that uses the Anthropic Claude API to summarize and translate web pages. It also supports YouTube caption summarization, image/PDF summarization, follow-up questions, custom actions, and streaming LLM output.

- **Platform:** Chrome Extension Manifest V3
- **Language:** Vanilla JavaScript (ES modules) — no TypeScript, no bundler, no framework
- **API backend:** Anthropic Claude API
- **Version source:** `extension/manifest.json` and `firefox/manifest.json`

## Response language

- Reply in the same language the user is using for the current request (English, Japanese, and so on).
- This applies to every kind of message: explanations, plans, status reports, questions asked back, and final summaries.
- It does not change the language of the code and documentation rules below: code, code comments, commit messages, and this file stay in English.

## Core rules

- `generateContent()` and `streamGenerateContent()` in `extension/utils.js` are the only entry points for LLM calls.
- Conversation content is stored in Anthropic-style `{ role, content }` messages (`role` is `"user"` or `"assistant"`). Do not introduce Gemini-style `parts` arrays; Claude is a single-provider extension.
- Keep production-source changes inside `extension/` unless the task is specifically about `firefox/` manifests or the translation helper scripts in `utils/`. Update `docs/`, root configuration files, and `AGENTS.md` when required by the task.
- Do not edit files in `extension/lib/` except when updating a vendored library according to the procedure below.
- Do not add runtime dependencies. The extension has no bundler and no build step, and `node_modules/` is not part of `extension/`, so third-party code must be vendored into `extension/lib/` as a browser-ready file and recorded in the vendored-libraries table below.
- Always use block braces `{}` for control statements such as `if`, `else`, `for`, and `while` (brace-less single-line statements like `if (cond) return;` are strictly prohibited). This is enforced by the `curly` rule in `eslint.config.mjs`.
- Keep UI presentation in CSS, not in JavaScript. The results page DOM (`#content`, `#conversation`) is copied to the clipboard as-is, so an inline `style` set from JavaScript is carried into the pasted HTML, where the extension stylesheet and root font size do not exist. Use the classes defined in the page's `<style>` block instead (see `docs/archive/RESEARCH_WORD_HTML_PASTE.md`).

## Task routing

- Popup UI, page extraction, image/PDF input: `extension/popup.html` and `extension/popup.js`
- Results tab, follow-up conversation, streaming display: `extension/results.html` and `extension/results.js`
- Options UI, API key, model/language settings: `extension/options.html` and `extension/options.js`
- Background logic, API calls, caching, keyboard shortcut: `extension/service-worker.js`
- Claude API logic, shared utilities, error handling, theme helpers: `extension/utils.js`
- Dropdown templates: `extension/templates.html`
- Localized strings: `extension/_locales/*/messages.json`
- Firefox-specific changes: `firefox/manifest.json`

## Source file organization

Each JavaScript source file under `extension/` is divided into named sections with `// ── Section name ──...──` separator comments. Keep the section vocabulary and ordering consistent across files so that dependencies flow from low-level helpers toward entry points.

### Section vocabulary

Reuse the existing section names rather than inventing new ones. The canonical set, in dependency order:

1. `Pure utilities (no DOM access, no side effects)` — functions that depend only on their arguments and return values. No `document.*`, `Image`, `FileReader`, `canvas`, listener registration, or module-state mutation. Plain data constants also belong here.
2. Specialized helpers (e.g. `Content script injection utilities`, `Tab state & notification`) — grouped by domain when a file has enough related helpers to justify a dedicated section.
3. `UI helpers` — DOM reads/writes, form population, preview rendering, status text. DOM element references (e.g. `const x = document.getElementById(...)`) belong here, not in `Pure utilities`.
4. `Button action handlers` — handlers wired to specific buttons.
5. `Core async logic` — orchestration functions (`main`, `askQuestion`, `waitForResult`, `saveOptions`, etc.). `initialize` is the last function in this section.
6. `Event listeners` — always the last section in the file; contains only listener registration and the initial call to `initialize()`.

`extension/utils.js` uses a library-oriented vocabulary instead: `UI helpers` and `Claude API helpers`. Within each section, place internal helpers before the exported entry point they support (bottom-up ordering).

### Ordering rules

- Place functions so that a function is defined before it is used within the same file, and so that lower-level helpers come before higher-level orchestration.
- Within a section, prefer `internal helper → exported API` ordering. If an exported function is self-contained, it may sit at the top of its section.
- Keep `initialize` as the last function in `Core async logic`, and keep `Event listeners` as the last section.
- Do not place DOM-touching or side-effectful functions in `Pure utilities`. Move them to `UI helpers` or a specialized helper section.
- When adding a function, choose the section by what the function does, not by where it happens to be called from.

## Validation

- After code changes, run `npm run lint` and fix relevant errors before finishing.
- When updating the extension version, update both `extension/manifest.json` and `firefox/manifest.json`.
- When creating or editing Markdown files, check and fix relevant Markdownlint diagnostics in VS Code before finishing, when the extension diagnostics are available.

## Git commits

- Never run `git commit` unless the user explicitly asks for a commit in the current task.
- Do not commit automatically after finishing a task, a plan step, or a validation run.
- Commit steps described in a plan document (for example "commit in two parts: `feat(...)` then `chore(...)`") are guidance for the user, not an authorization to commit.
- `git commit --amend`, `git rebase`, `git revert`, and `git push` follow the same rule: only on explicit instruction.
- When a task is complete, stop after the file changes and validation, then report what changed and leave the changes uncommitted.
- The user decides the commit granularity, message, and timing.

## Changelog

`CHANGELOG.md` in the repository root records notable changes per released version, not per commit. It is written in English.

- **Source of truth:** the annotated `vX.Y.Z` tags. One entry per tag, covering the commits from the previous tag up to that tag.
- **Release commit:** the version bump in both manifests and the new version's CHANGELOG entry are committed together, and the `vX.Y.Z` tag is placed on that commit so that the tagged tree documents its own release.
- **Format:** [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) with [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
- **Sections:** use `Added`, `Changed`, and `Fixed`; add `Deprecated`, `Removed`, or `Security` only when the release needs them, and omit empty sections.
- **Scope:** include user-visible changes from `feat`, `fix`, and `style` commits. Exclude `chore:` release commits (the version bump and the new CHANGELOG entry) and `docs:` commits (plans and research documents).
- **Verify against the diff:** confirm each entry in the actual code diff rather than repeating the commit subject verbatim. Describe what changed for the user.
- **Per-version header:** `## [X.Y.Z] - YYYY-MM-DD` using the tag's date, plus a matching link reference so the heading points to the GitHub release.
- **Coverage:** if the file only covers recent versions, say so in the introduction instead of leaving the range implicit.
- **Markdownlint:** repeating section names across versions triggers `MD024`. The repository ships no Markdownlint configuration, so add `<!-- markdownlint-disable MD024 -->` once near the top of the file.

To collect the entries for a new version, run these before creating the release commit. `vPREV` is the last tag, and `HEAD` holds everything that will ship:

1. `git --no-pager log --oneline --no-merges vPREV..HEAD`
2. `git --no-pager log --no-merges --format='%h | %s%n%b' vPREV..HEAD`
3. `git --no-pager diff --stat vPREV..HEAD`
4. `git --no-pager diff vPREV..HEAD -- extension/` (inspect the user-visible changes)
5. `date +%F` (release date for the version header and the tag)

## Localization guidelines

Style rules for edits to `extension/_locales/*/messages.json`:

- Use consistent long vowel marks (`ー`) in Japanese katakana terms, for example, 「ユーザー」 and 「サーバー」.
- Choose parentheses based on the writing system:
  - CJK locales (`ja`, `zh_CN`, `zh_TW`): Use full-width `（...）` when the parenthetical text contains Japanese or Chinese.
  - All other locales, including `ko`: Use half-width `(...)`.
  - Keep technical identifiers (e.g. API parameter names) half-width in every locale.
- Every locale must have exactly the same keys as `en`. Add new keys to all 15 locales, including `en`, in the same commit.
- After changing locale files, run `npm run lint` to verify there are no syntax errors.

## Comment language

- All code comments in production source under `extension/` must be written in English. Japanese (or other non-English) comments are prohibited.
- Keep scripts under `utils/` in English as well, so the codebase stays consistent.

## Logging policy

`console.*` levels are used to separate "expected during normal use" from "extension internals went wrong". Keep the distinction consistent across `popup.js`, `results.js`, `options.js`, `service-worker.js`, and `utils.js`.

### Level definitions

| Level | Use for | Examples |
| --- | --- | --- |
| `console.error` | Extension-internal failures that should not happen during normal use. Bugs, broken invariants, infrastructure failures (storage, tabs, sendResponse, template loading). | `Failed to remove conversation from session storage`, `Failed to copy content`, `Failed to find the template` |
| `console.warn` | Reserved for cases that are abnormal but recoverable and worth surfacing without implying a bug. Avoid using it for ordinary API failures. | (currently none — prefer `log` for API outcomes) |
| `console.log` | Expected or environment-dependent outcomes that users may hit during normal use, including LLM API errors, permission denials, and fallback paths. | `Failed to parse the article. Using document.body.innerText instead.`, clipboard permission denied, transcript retrieval failure |
| `console.debug` | Noise that is only useful when tracing a specific issue. | (currently none in Claude version) |

### Rules

- LLM API failures returned as `{ ok: false, status, body }` from `generateContent()` / `streamGenerateContent()` are **expected outcomes**, not exceptions. Do not log them with `console.error` at the call site; use `console.log` if logging is needed.
- `catch` blocks that wrap a broad flow (e.g. `main()` in `popup.js`, the generation handler in `service-worker.js`, `askQuestion()` in `results.js`) may still use `console.error`, because they catch unexpected internal failures rather than ordinary API responses. If such a block also surfaces a user-facing message, ensure the message text does not imply the API itself failed when the real cause is internal.
- Do not log raw API keys, request headers, or `x-api-key` values. The existing `"Request:"` / `"Response:"` debug logs in `popup.js` and `results.js` are acceptable because they only include request bodies and response payloads.
- Storage / tab / messaging / template infrastructure failures stay at `console.error`.
- User-environment failures (clipboard permission, unsupported image format, Readability fallback, missing YouTube transcript, `chrome://` page extraction) use `console.log` (or `console.debug` when truly noise-only).
- When a failure is already surfaced to the user via UI (toast, status text), prefer `console.log` over `console.error` unless it represents an internal bug.
- Do not introduce `console.info`. Use `console.log` for general informational output.

## Notes

- `firefox/` only contains a manifest override; the extension source lives under `extension/`.
- `extension/manifest.json` defines the unpacked extension structure, permissions, and content scripts.
- Claude model IDs are mapped in `getModelId()` inside `extension/utils.js`. Update that mapping (and `DEFAULT_LANGUAGE_MODEL` if needed) when adding support for new Claude models. The Anthropic API version header is also set in `extension/utils.js`.
- Put new plan and research documents directly under `docs/`. Move them to `docs/archive/` once the work is complete, and update the references to them (`AGENTS.md` and other documents) in the same change.

## Custom error codes (1000+)

Defined in `extension/utils.js`. Used internally when API calls fail before receiving an HTTP status.

| Code | Meaning |
| --- | --- |
| 1000 | Network error (fetch failed) |

## Updating vendored libraries

The files under `extension/lib/` are third-party libraries. Do not edit them in place. When updating, replace them with the latest minified builds downloaded from jsDelivr.

Current vendored files:

| File | Package | jsDelivr URL template |
| --- | --- | --- |
| `extension/lib/Readability.min.js` | `@mozilla/readability` | `https://cdn.jsdelivr.net/npm/@mozilla/readability@<version>/Readability.min.js` |
| `extension/lib/marked.umd.min.js` | `marked` | `https://cdn.jsdelivr.net/npm/marked@<version>/lib/marked.umd.min.js` |
| `extension/lib/purify.min.js` | `dompurify` | `https://cdn.jsdelivr.net/npm/dompurify@<version>/dist/purify.min.js` |

Steps to update:

1. Check the latest version on npm or GitHub for each package listed above.
2. Download the minified build for the new version from the jsDelivr URL template, preserving the exact file names under `extension/lib/`.
3. Do not modify the downloaded file contents.
4. Run `npm run lint` after replacing the files.
5. Verify the version strings in the file headers (e.g. `/npm/@mozilla/readability@0.6.0/Readability.js`, `marked@18.0.5`, `DOMPurify 3.4.11`).
