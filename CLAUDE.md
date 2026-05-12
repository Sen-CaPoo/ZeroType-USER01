# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this directory is

`C:\Users\Sen\AppData\Local\ZeroType\` is **not a source-code repository**. It is the prompt-script directory for the **ZeroType.Win** application (a Rust Windows app: `zerotype-win` v0.1.1-beta). Everything here is consumed at runtime by the installed `.exe` — there is no build, package manager, lockfile, test runner, or git history in this folder.

Runtime flow (read this once and remember it):

1. User holds a hotkey (default `RightOption` / Right Alt) → microphone records via WASAPI / `cpal`.
2. Audio is sent to a Whisper-compatible endpoint (OpenAI / Azure OpenAI / Groq) for transcription.
3. The transcription, plus context fields, is injected into a prompt assembled from `SYSTEM.md` + the **currently active** `USER-*.md`.
4. The chosen LLM (per the active `USER-*.md` front matter, or app default) processes the prompt; tool-call loop runs up to 10 iterations.
5. The result is pasted into the foreground app via Smart Paste (clipboard + `Ctrl+V`) or simulated keyboard (`SendInput` Unicode).

Hotkey switching: `RightAlt+0..9` selects numbered USER prompts (`USER-0X.*.md`), `RightAlt+Left/Right` cycles, unnumbered ones are picked from the settings UI.

For the canonical reverse-engineered description of the app's internals (Cargo deps, tool list, config schema, env vars, provider classification rules), read `開發結構小筆記.md`. That file is the source of truth for anything app-level — **do not modify it**, treat it read-only.

## There is no build/test/lint

There are no commands to run in this directory. To verify changes:

1. Edit / save the `.md` file.
2. Restart `ZeroType.Win` (or trigger its prompt-reload path; safest is restart).
3. Switch to the changed prompt via UI or `RightAlt+N`.
4. Hold the recording hotkey, speak a representative test utterance, release, and read what gets pasted into the foreground window.

Front-matter parse failures surface as runtime errors from the app (e.g. `USER prompt front matter cannot define API key fields`). There is no offline validator — bad YAML only fails when the app loads it.

## File layout

| File | Role | Editable? |
|------|------|-----------|
| `SYSTEM.md` | System prompt prepended to every request. Contains the STT correction-mapping table (names, tech terms, brand fixes) and the `<CONTEXT>` block. | Edit only when intentionally changing global behavior — affects every persona. |
| `USER.md` | Default fallback persona (no front-matter API config, all tools disabled). Pure transcription corrector. | Yes, but be aware it is the implicit baseline. |
| `USER-NN.<name>.md` | Numbered slot, bound to `RightAlt+NN` hotkey. Used slots: `01` 朋友閒聊, `02` 撰寫貼文 (LINE), `03` 哄老婆開心 + `03` 網頁設計 (gemini), `04` ZeroType Agent, `06` 中英雙語. **`05`, `07`, `08`, `09` are free.** | Yes |
| `USER-<name>.md` | Unnumbered persona, picked from settings UI only. | Yes |
| `USER-<name> (<api>).md` | Parenthetical hint = which provider/model the front matter pins (e.g. `(gemini)`, `(Azure OpenAI)`, `(MLX+Gemma4)`, `(gpt-5.5 high)`, `(LINE)` for output-format hint). Convention only — not parsed. | Yes |
| `開發結構小筆記.md` | Reverse-engineering report of the parent `.exe`. Reference document. | **No** — this is documentation about the app, not consumed by it. |

When duplicate numbers exist (e.g. two files starting with `USER-03.`), only one will be bound to `RightAlt+3`; behavior depends on app load order. Avoid creating new collisions.

## Front-matter contract

Every `USER-*.md` begins with a YAML block delimited by `---`. Two field families:

**API/model selection (all optional — omit to inherit from `appsettings.json`):**

```yaml
ZEROTYPE_AIPROMPT_API_BASE: https://generativelanguage.googleapis.com/v1beta/openai/
ZEROTYPE_AIPROMPT_API_KEY_ENV: GEMINI_API_KEY    # name of env var holding the key, NOT the key itself
ZEROTYPE_AIPROMPT_MODEL: gemini-3.1-flash-lite
ZEROTYPE_AIPROMPT_MODEL_EFFORT: high              # only used by reasoning models (e.g. gpt-5.5)
```

**Tool flags (all required, all booleans — `false` is the default for chat personas):**

```yaml
ENABLE_AUTO_ENTER: false        # auto-press Enter after paste

ENABLE_GOOGLE_SEARCH: false     # google_search tool
ENABLE_ASK_CHATGPT: false       # ask_chatgpt tool (opens ChatGPT + autosubmit)
ENABLE_ASK_GEMINI: false        # ask_gemini tool (opens Gemini + autosubmit)
ENABLE_FIND_YOUTUBE: false      # find_youtube tool

ENABLE_OPEN_APP: false          # open_app — start menu shortcut launch
ENABLE_OPEN_URL: false          # open_url — launch absolute URL

ENABLE_SEND_KEYS: false         # send_keys — keyboard shortcut injection
ENABLE_SMART_PASTE: false       # smart_paste — clipboard + Ctrl+V

ENABLE_READ: false              # read — local file (#file: / file://)

ENABLE_RUN_SHELL: false         # run_shell — pwsh -NoProfile -NonInteractive -ExecutionPolicy Bypass
```

**Forbidden in front matter:** any field literally named `api_key` (or its variants holding the key value). The app rejects this with `USER prompt front matter cannot define API key fields`. Always reference keys via `*_API_KEY_ENV` (an env-var name).

Provider classification is automatic from the API base URL (see `開發結構小筆記.md` § "提供商分類邏輯"): `api.openai.com` → OpenAI; `*.openai.azure.com` / `*.services.ai.azure.com` / `*.cognitiveservices.azure.com` → Azure (uses `api-key` header, URL must include `/openai/deployments/<dep>`, api-version `2025-04-01-preview`); everything else → OpenAI-compatible.

## Body structure (implicit template)

After the `---` block, sections appear in this order across personas. Not all sections are required — pick what fits the persona type. Look at `USER-03.哄老婆開心.md` for the most complete example.

1. **One-line mission statement** (no heading): `Your PRIMARY function is to ...` or `# 角色定位` + paragraph. Frames everything below.
2. **`## Core Rules (Must Follow Exactly)`** — numbered list, 4–10 items. The hardest constraints (do/don't echo input, do/don't use tools, do/don't break character).
3. **`## Content Generation Rules` / `## Reply Generation Rules` / `## Document Generation Rules`** — persona-specific output strategy.
4. **`## Language & Terminology`** — almost always: Traditional Chinese (Taiwan), with the canonical replacements `建立 / 文件 / 原始碼 / 品質` (not `創建 / 文檔 / 代碼 / 質量`).
5. **`## Tone & Style`** — voice, register, lexicon hints, what to avoid. Bilingual writing is fine (English framing + Chinese examples), and is the de-facto convention.
6. **`## Plain Text Formatting Rules (Strict)`** for chat-bound output (LINE/Discord/PTT) — explicitly forbid Markdown. **`## Formatting Rules`** for document-bound output (Issue/spec) — Markdown allowed.
7. **`## Punctuation Rules`** — full-width Chinese punctuation. House style: **do NOT add a trailing 。 at the end of the output** (most personas); use ？/！ as needed.
8. **`## Output Constraints`** — `Output ONLY ...`, do not include the original transcription, no metadata, no explanations.

## Persona taxonomy

There are four behavioral classes; pick one when authoring a new prompt and align Core Rules accordingly:

| Class | Examples | Behavior | Tools typically |
|-------|----------|----------|-----------------|
| **Corrector** | `USER.md`, `USER-01.朋友閒聊.md`, translation helpers | Fix STT errors + punctuation only. Never answer questions in the input. Output is the same content, cleaned. | All `false` |
| **Rewriter** | `USER-03.哄老婆開心.md`, `USER-02.撰寫貼文 (LINE).md`, `USER-撰寫貼文 (Discord).md`, `USER-撰寫 Issue.md`, `USER-古典詩詞創作.md` | Reinterpret the user's intent and produce a new piece of content in a target form (LINE message / Discord post / GitHub Issue / poem). | All `false` |
| **Responder** | `USER-毒舌回應.md` | Treat the input as something said *to* the AI, generate a reply. Output replaces transcription in the foreground app. | All `false` |
| **Delegator** | `USER-04.ZeroType Agent.md`, `USER-聽我指令 (gemini).md` | Convert input into a structured mission for another agent / launch URLs / press keys. | Selected `true` (typically `SEND_KEYS`, `SMART_PASTE`, `OPEN_URL`, `OPEN_APP`) |

The class is not declared in metadata — it is inferred by the LLM from the mission statement and Core Rules. Mismatched rules (e.g. a Rewriter that says "respond to the user") will silently produce garbage; copy from a same-class sibling rather than mixing.

## Template variables

The runtime substitutes these at request time. They are referenced verbatim inside `SYSTEM.md`'s `<CONTEXT>` block — most personas do **not** need to mention them again.

```
{{CONTEXT.TODAY_DATE}}      {{CONTEXT.CURRENT_TIME}}    {{CONTEXT.OS}}
{{CONTEXT.PROCESS_NAME}}    {{CONTEXT.WINDOW_TITLE}}    {{CONTEXT.CLIPBOARD}}
{{CONTEXT.SELECTED_TEXT}}   {{CONTEXT.USER_PROMPT}}
```

`{{CONTEXT.USER_PROMPT}}` is the latest STT transcription. It is the **only primary content**; everything in `<CONTEXT>` (clipboard, window title, app name) is reference-only — `SYSTEM.md` already enforces "never quote/transform context unless that text was also spoken."

## House-style invariants when authoring or editing

- Output language is **Traditional Chinese (Taiwan)** unless the persona explicitly targets another language. Use `建立 / 文件 / 原始碼 / 品質`.
- Use full-width Chinese punctuation `，、！？`. **Do not append a trailing `。`** at the end of the output (this is a deliberate convention so pasted text reads natural in chat boxes; document-style personas like `USER-撰寫 Issue.md` are the exception).
- Output **ONLY** the final result. No explanations, no preamble like `好的`/`當然`, no rephrasing of the transcription, no metadata.
- For chat-bound personas, **forbid Markdown explicitly** in a `Plain Text Formatting Rules (Strict)` section — without that block, the LLM will sometimes emit `**bold**` and `## headings` that look broken when pasted into LINE/Discord.
- When a persona must stay in character (sarcasm, intimacy, classical verse), state "no breaking the fourth wall, no disclaimers" in Core Rules — otherwise the model regresses to helpful-assistant mode on edge cases.
- API key values never appear in this directory. Front matter declares the env-var **name** (e.g. `GEMINI_API_KEY`); the user sets the actual value at the OS level.
