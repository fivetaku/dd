# Changelog

## 0.5.1 — 2026-12-27
- **윈도우에서 복사한 글에 이모지나 긴 줄표(—)가 있으면 결과를 내지 못하고 멈추던 문제 수정.** 영어 윈도우에서는 한글만 있어도 멈췄다. 윈도우의 옛 글자 방식으로 찍다가 실패한 것이라 이제 늘 UTF-8로 찍는다.
- **작업 폴더의 파이썬 파일을 첫 실행 설정이 실행하던 문제 수정.** `setup.sh`가 파이썬을 `-I -X utf8`로 띄워 작업 폴더의 `json.py` 같은 파일을 부르지 않는다.

## 0.5.0 — 2026-11-23
- Codex에서도 같은 스킬로 동작: `skills/dd/references/codex.md` 추가(경로 치환, 첫 실행 설정 생략, 서브에이전트·이미지 열기 대체 방법). Claude Code 동작은 그대로.


## 0.4.6 — 2026-11-22
- Clipboard-only triggers, single policy source
- Update notifier refresh + auto-update consent

## 0.4.5 — 2026-10-14
- **gptaku-core routing tuned.** Adjusted keywords and exclusions in `routing.json` against false matches found in real conversations. Takes effect together with gptaku-core 0.1.1.

## 0.4.4 — 2026-10-13
- **Routed through gptaku-core.** Declares `gptaku-core` as a dependency and adds `routing.json`, so requests that match this plugin's skills are pointed to them before Claude handles the work itself or reaches for native tools. Existing users: run `/reload-plugins` after updating, or reinstall the plugin, so gptaku-core gets installed. Opt out with `GPTAKU_ROUTER=off`.

## 0.4.3 — 2026-08-24

- **Fix: first-run setup could wipe `settings.json`** — if the file was corrupted or contained comments (JSONC), the shared update-notifier installer re-wrote it as an empty object plus the hook, silently destroying all user settings. It now refuses to write when parsing fails and writes atomically (tmp + rename). Marketplace-wide propagation of the fix found in the ddiring v0.1.1 external review; reproduction-verified.

## 0.4.1 — 2026-06-21

- The GitHub-star prompt is shown in the user's current language; on a fresh session with no language signal yet, it falls back to the language detected from your recent Claude sessions (else English).
- Simplified the star opt-in based on feedback: merged `star.sh` into `setup.sh`, dropped the separate `--check` round-trip (setup.sh now prints `STAR_ASK` on first run so the question appears immediately at start), and cut the prompt to **two options** — `네, ⭐ 눌러주기` (stars both repos) or `아니요`.

## 0.4.0 — 2026-06-21

- GitHub star is now **opt-in**. First-run setup no longer stars the repos automatically; the command asks once via AskUserQuestion (둘 다 / 플러그인만 / 마켓플레이스만 / 아니요) and records the choice so it never asks again. Starring happens only after you agree.
- New `setup/star.sh` owns the star action (`--check` reports whether to ask; `both|own|hub|no` records the decision and stars accordingly). `setup/setup.sh` no longer touches GitHub stars.

## 0.2.2 — 2026-06-10

- Background sub-agents are now pinned to `model: sonnet` instead of inheriting the main session model — delegated work (summaries, error triage, visual briefs) doesn't need an expensive model. Validated against two buried-root-cause log scenarios.
- Error/log diagnosis delegation now includes first-anomaly guidance (find what changed right before the first anomaly — deploys, config reloads, flag flips — and treat the tail error flood as a consequence). This was the difference between symptom-level and root-cause diagnoses in testing.

## 0.2.1 — 2026-06-07

- Language: reply in the language of the request; with no request, reply in the language of the ongoing conversation. No hardcoded default and nothing stored — the language is inferred fresh each time. A fresh session's bare `/dd` with no context falls back to English.

## 0.2.0 — 2026-06-06

- Background analysis routing: for analyze-and-report tasks (summarize, explain, "what is this") on large text or an image, dd delegates the read to a background subagent and returns only the conclusion, so the raw content and images stay out of the main conversation. Tasks that work with the content (fix, build, iterate) still read in-session.

## 0.1.0 — 2026-06-06

Initial release.

- `/dd` and `/ㅇㅇ` capture the current OS clipboard (text or image) into `~/dd/` and act on it, injecting only a short manifest summary instead of dumping the raw content into the conversation.
- Hangul-jamo alias `/ㅇㅇ` — typing `dd` in a Korean IME produces `ㅇㅇ`, no language switch needed.
- Clipboard capture on macOS / Windows / WSL / Linux (macOS + Windows verified).
- Image **file** resolution: copying an image file in Finder/Explorer captures the real picture, not its icon (macOS `furl`, Windows `GetFileDropList`).
- Secret redaction in previews (`api_key`, `Bearer`, `sk-`, `ghp_`, `xoxb-`, AWS, JWT, Google, GitLab, …).
- Lazy reading by text `size_class`; confirm gate for empty / stale / mismatched clipboards.
- `0700`/`0600` cache permissions, atomic manifest writes, streaming hashes, 7-day auto-cleanup.
