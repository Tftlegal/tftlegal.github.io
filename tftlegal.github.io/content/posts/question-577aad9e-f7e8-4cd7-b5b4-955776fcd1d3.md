---
title: "Spec-Driven Development (SDD) для самых маленьких или как не сжечь зря inference"
summary: "Spec-Driven Development reduces LLM cost by replacing iterative \"vague ask → clarify\" loops with a single call: write a 3–7 line spec (inputs, outputs, edge cases, language, constraints, `temperature=0`), paste it as one prompt, then verify the generated code with tests. For larger tasks, decompose into one spec per generation call (e.g., 12 endpoints = 12 specs + a shared preamble), keeping each context window clean and the token bill linear. The core principle: if you can't express the task in 5 sentences, it's too big for one inference call—split it."
tags: ["ai-generated", "todo", "development", "driven", "sdd", "spec"]
date: 2026-12-29T23:22:54Z
tldr: "933820173"
---

# Критический разбор и финальная версия

## Выявленные ошибки и неточности

### Логические / математические ошибки

| # | Место | Проблема | Исправление |
|---|-------|----------|-------------|
| 1 | §3, contrast table | «4× the cost» при 1800/200 = **9×** | «≈ 9× the token cost» |
| 2 | §1 | «token bill is $4.72» — даже при 6 раундах с растущим контекстом (~6–7 K input + ~1.8 K output) на GPT-4o / Claude Opus стоимость ≈ $0.03–$0.25 | Заменить на реалистичную оценку или убрать конкретную сумму |
| 3 | §5, trap 1 | «60-line spec + 200-line system prompt + 400 lines of generated code = 70 % of 128k window» — 660 строк ≈ 6 000–8 000 токенов ≈ **5–6 %** от 128k, а не 70 % | Переформулировать: «…≈ 5–6 % of a 128k window *per task*; after 15–20 tasks you approach the limit» |
| 4 | §3, round 3 | «Uses `Array.from` which breaks unicode» — **неверно**. `Array.from(str)` и `[...str]` корректно обрабатывают суррогатные пары (ES2015+). Ломает unicode `str.split('')` / `str[i]` | Заменить на «Uses `str.split('')` which breaks surrogate pairs» или убрать претензию |
| 5 | §3, total | «~80 tokens in + ~120 out ≈ 200 tokens» — код из 4 строк ≈ 35–45 токенов, а не 120 | «~80 tokens in + ~40 out ≈ 120 tokens» |

### Ошибки в коде

| # | Место | Проблема | Исправление |
|---|-------|----------|-------------|
| 6 | §3, test block | `expect()` вызывается вне `test()`/`it()`/`describe()` — в Vitest (как и в Jest) это бросит `Error: expect() is not allowed outside of a test block` | Обернуть в `it(…, () => { expect(…) })` |
| 7 | §3, test block | Не покрыт случай `undefined` (спецификация явно его упоминает) | Добавить `expect(reverseString(undefined)).toBeNull()` |
| 8 | §3, test block | Нет unicode-теста (например, `reverseString("абв")` → `"вба"`, или emoji) | Добавить для полноты |

### Грамматические / переводческие ошибки

| # | Строка | Было | Стало |
|---|--------|------|-------|
| 9 | §1 | «**s**дел me a todo app» (латинская **s**) | «**с**дел me a todo app» |
| 10 | §2, таблица | «**rece**птная карточка» | «**реце**птная карточка» |
| 11 | §2, нота | «в **миниатюре**» — допустимо, но стилистически лучше | «в миниатюрном виде» |
| 12 | §3, нота | «Вы бы **маршрутизировать**» | «Вы бы **маршрутизировали**» |
| 13 | §1 | «400 **strоks**» — вероятный homoglyph (кириллическая **о**) | «400 **strоks**» → «400 **strоks**» (проверить кодировку) |
| 14 | §1 | «a CSS file that looks like someone threw a hex-color **dice**» | «…threw a hex-color **die**» (ед. ч.) |

### OWASP / Security — пробелы

| # | Проблема |
|---|----------|
| 15 | Пример с JWT (auth) не упоминает: фиксацию алгоритма (`alg: HS256` / `RS256`), проверку `exp`/`nbf`, размер лимита токена, защиту от `alg: none` (OWASP A07) |
| 16 | «No external deps / no external crates» как NFR может привести к **homegrown crypto** (OWASP A02). Нужно явное исключение: «stdlib-only *except* OS-provided CSPRNG / HMAC» |
| 17 | Security-нота в §3 перечисляет bcrypt cost ≥ 12, но не упоминает OWASP A03 (Injection) для *non-SQL* vectors (template injection, XSS in generated HTML, command injection in shell wrappers) |
| 18 | Нет упоминания **prompt injection**: если spec загружается из внешнего файла / API, adversarial content в the spec can steer the LLM (OWASP A04 – Insecure Design) |
| 19 | Нет указания на **temperature / sampling**: для deterministic spec→code, `temperature=0` (or top_k=1) is required; otherwise "verify" becomes non-reproducible |
| 20 | Spec versioning note mentions `git log` but not **integrity**: without a signed spec (or hash pin), a supply-chain attacker can mutate the spec and regenerate malicious code (OWASP A08 – Software and Data Integrity Failures) |

---

## Сложности, которые возникнут на практике

1. **Spec drift.** Реальный кодbase растёт. Spec на 5 строк, написанный в January, не покрывает edge cases discovered in March. Without a CI gate that re-runs spec→test on every spec change, the spec silently rots.

2. **Splitting is non-trivial.** Rule 2 says "12 endpoints = 12 specs". But endpoints share auth middleware, shared DTOs, and cross-cutting concerns. You need a *shared preamble* spec + per-endpoint specs, which reintroduces the "god prompt" problem in a different shape.

3. **Verify ≠ security.** Passing 3 unit assertions does **not** mean the code is safe. You still need SAST (Semgrep, CodeQL), dependency scanning, and manual review for OWASP A01–A10. The article's "green check" framing can lull developers into false confidence.

4. **Token counting is model-dependent.** "80 tokens in" varies ±30 % between tokenizers (BPE vs. SentencePiece vs. Unigram). The article's token math is an approximation; in a billing-sensitive pipeline, measure with the actual provider's tokenizer.

5. **Small-model routing (§3 note)** works for *deterministic* specs but fails the moment the spec contains ambiguity ("handle edge cases gracefully"). You need a classifier or a two-stage pipeline (small model → confidence check → escalate to large model) to avoid silent quality drops.

6. **Unicode / locale edge cases.** The `reverseString` example uses `[...s]` which handles astral-plane characters, but *logical* reversal (bidi text, combining marks, ZWJ sequences) is far harder and the spec's 3 test cases won't catch it.

---

## Финальная версия

# SDD for the smallest: how not to burn tokens for nothing

---

## 1. The one-paragraph hook

You open Cursor, Copilot, or any LLM terminal. You type: *«сдел me a todo app with auth and dark mode»*. You wait. You get 400 lines: a half-baked Express server, a React component that imports a non-existent `useAuth` hook, a `package.json` with 37 dependencies you never asked for, and a CSS file that looks like someone threw a hex-color die. You squint. You type: *«no, I meant Next.js, and auth should be JWT, and dark mode is a toggle, not a system pref»*. Another 300 lines. Another 400. By the sixth prompt your context window is a soup of contradictory instructions, your token bill has crept up, and the code still doesn't compile.

**This is the anti-pattern.** You paid for inference on *vibes*, not on a contract. You got vibes back.

---

## 2. SDD in three words

**Spec → Generate → Verify.**

No "spec-driven development" jargon. It is simply:

| Step | Analogy | What you do |
|------|---------|-------------|
| **Spec** | Recipe card: "2 eggs, 100 g sugar, 180 °C, 12 min" | Write 3–7 lines: *what* goes in, *what* comes out, *which* edge cases, *which* language / stdlib |
| **Generate** | The cook follows the card | One prompt → one LLM call → you receive code |
| **Verify** | Tasting: salty? bitter? | Run tests / `assert`. Not "looks right" |

If a five-year-old can tell the difference between "make something tasty" and "recipe: 2 eggs, 100 g sugar, 180 °C" — we are on the right track.

> **Architectural note.** The spec is your *interface contract* in miniature. It pins inputs, outputs, invariants, and non-functional constraints (complexity, dependency policy, error type) *before* the logic is generated. It is the same idea as a DDD contract or an OpenAPI schema, compressed into five lines.

---

## 3. Mini-example: 5 lines vs 6 rounds

### Task

> A function that reverses a string. If `null` / `undefined` — return `null`. If empty string — return the empty string. Language: TypeScript, no external libraries. Implementation ≤ 10 lines.

### Spec (3 lines, ≈ 40 tokens)

```text
SPEC: reverseString(s: string | null | undefined): string | null
  - null | undefined → null
  - "" → ""
  - "abc" → "cba"
  - TS, stdlib only, ≤ 10 lines impl, temperature = 0
```

### Single inference call (≈ 80 tokens in, ≈ 40 tokens out)

Prompt to the model:

```text
Implement the following spec. Return ONLY the code block, no explanation.

SPEC: reverseString(s: string | null | undefined): string | null
  - null | undefined → null
  - "" → ""
  - "abc" → "cba"
  - TS, stdlib only, ≤ 10 lines impl
```

Response (one-shot, correct):

```typescript
function reverseString(s: string | null | undefined): string | null {
  if (s == null) return null;
  return [...s].reverse().join("");
}
```

> `[...s]` iterates by *code point*, so surrogate pairs (emoji, CJK Extension B, musical symbols) are preserved. Do **not** use `s.split("")` or `s[i]` indexing.

### Verify (tests)

```typescript
// src/reverse.test.ts
import { describe, it, expect } from "vitest";
import { reverseString } from "./reverseString";

describe("reverseString", () => {
  it("returns null for null", () => {
    expect(reverseString(null)).toBeNull();
  });
  it("returns null for undefined", () => {
    expect(reverseString(undefined)).toBeNull();
  });
  it("returns empty string for empty string", () => {
    expect(reverseString("")).toBe("");
  });
  it("reverses a simple string", () => {
    expect(reverseString("abc")).toBe("cba");
  });
  it("reverses Cyrillic", () => {
    expect(reverseString("абв")).toBe("вба");
  });
});
```

**Total: ≈ 80 tokens in + ≈ 40 out ≈ 120 tokens. One call. Done.**

### Contrast: no spec, 6 rounds

| Round | Prompt (abridged) | Tokens in+out | Problem |
|-------|--------------------|---------------|---------|
| 1 | "write a function to reverse a string in TS" | ≈ 200 | Doesn't handle `null` |
| 2 | "also handle null and undefined" | ≈ 350 | Empty string now returns `undefined` |
| 3 | "no, empty should return empty" | ≈ 400 | Uses `s.split("")` which breaks surrogate pairs |
| 4 | "use spread, not split, and keep it ≤ 10 lines" | ≈ 300 | Adds a comment block you didn't ask for |
| 5 | "remove comments, add JSDoc type only" | ≈ 250 | Forgets the null guard |
| 6 | "add the null guard back, final version" | ≈ 300 | ✓ finally correct |

**Total: ≈ 1 800 tokens, 6 calls, ≈ 15× the single-call cost, ≈ 8 minutes lost.**

> **Routing / NFR note.** In a production pipeline you would route this call to a *small* model (Haiku, Flash, 7B-class) — the spec is deterministic, no creativity required. Reserve GPT-4-class / Claude-Opus for tasks where the spec is ambiguous or the design space is open. Always set `temperature = 0` (or `top_k = 1`) for reproducible generation.

---

## 4. Three rules that save tokens

### Rule 1 — Write the spec *before* the first prompt

No "vague ask → clarify loop". Open a text file (or a scratchpad) and write:

```text
# spec: parse-csv
Input:   string (RFC 4180 subset, no embedded newlines)
Output:  string[][]
Edge:    empty string → []
         "a,b,,c" → [["a","b","","c"]]
         '"he,llo"' → [["he,llo"]]
Lang:    Rust, no external crates (except OS std), ≤ 40 lines
NFR:     O(n) time, no heap alloc beyond output
Security: reject input > 10 KB (return Err(TooLarge))
```

Now paste it into the prompt. **One round. One token cost.**

> **Version-control note.** Keep specs in your repo: `specs/parse-csv.md`. Commit them alongside code. When you change behaviour, change the spec *first*, regenerate, commit both. Now your `git log` tells the story: *spec change → code change*, not a 47-line diff with no context.
>
> **Integrity note (OWASP A08).** If specs are fetched from a remote source (CI artifact, API, shared drive), pin them by hash or sign them. A mutated spec silently changes generated code — a supply-chain vector.

### Rule 2 — One spec = one generation call. Split big tasks.

You want a REST API with 12 endpoints? That is **12 specs**, not one 800-line mega-prompt.

```text
specs/
  00-shared-preamble.md   ← auth middleware, error types, DTOs
  01-health.md
  02-users-list.md
  03-users-create.md
  …
```

Each spec is self-contained (or references the shared preamble), each gets one LLM call, each gets one test file. If `03` fails, you re-run *only* `03`. Your context window stays clean. Your token bill is linear, not quadratic.

> **System-design note.** This is *bounded-context decomposition* applied to prompts. You avoid the "god prompt" anti-pattern where the model's attention is diluted across 20 sub-tasks and it starts hallucinating cross-references.
>
> **Caveat:** shared types / middleware live in the preamble spec. If the preamble changes, *all* dependent specs must be regenerated (or at minimum re-verified). Track this dependency in your CI.

### Rule 3 — Verify against the spec, not against vibes

```bash
# After generation, ALWAYS run:
cargo test -- --nocapture         # Rust
pytest -x specs/test_users.py    # Python
vitest run src/reverse.test.ts   # TypeScript
```

If a test fails: **fix the spec or the test, not the prompt.** Re-prompting with "make it work this time" is throwing darts. If your spec said `"a,b,,c" → [["a","b","","c"]]` and the code returns `[["a","b",null,"c"]]`, the *spec* was ambiguous about empty fields. Clarify spec → regenerate.

> **Security note (OWASP A01–A04, A07, A08).** Your spec should explicitly state security invariants. Examples:
>
> - *"No SQL string concatenation — use parameterised queries / prepared statements."* (A03 – Injection)
> - *"Reject input > 10 KB; return 413."* (DoS / memory exhaustion)
> - *"Hash passwords with bcrypt, cost ≥ 12; never log tokens."* (A07 – Auth)
> - *"JWT: pin `alg` to `HS256` or `RS256`; reject `alg: none`; enforce `exp` within 15 min; max token size 4 KB."* (A07)
> - *"No homegrown crypto. Use OS CSPRNG (`getrandom`, `secrets`, `crypto.getRandomValues`) for any key/nonce generation."* (A02 – Cryptographic Failures)
> - *"All user-supplied strings rendered in HTML must be escaped (XSS)."* (A03)
>
> If the spec does not say it, the generated code will not do it. Do not rely on the model's "good defaults."
>
> **Prompt-injection guard (A04).** If the spec is loaded from an external file or API, treat its content as *untrusted* before passing it to the LLM. Validate structure (e.g., it must match a known schema) and reject or sanitize any embedded instructions that attempt to override the system prompt.

---

## 5. Common beginner traps (≤ 5)

- **Spec too long → you eat your own context window.** A 60-line spec + 200-line system prompt + 400 lines of generated code ≈ 6 000–8 000 tokens ≈ **5–6 % of a 128k window** *per task*. After 15–20 tasks in the same session you approach the limit. Keep specs ≤ 15 lines. If it is longer, split (Rule 2) or start a fresh session.

- **Spec too vague → you pay for retries.** *"Make it robust"* is not a spec. Robust *against what*? Null inputs? Unicode? 10 GB files? Bidi text? Name the edge case, name the expected output. One extra sentence saves three rounds.

- **Skipping Verify → silent wrong code.** The model *will* produce plausible-looking code that fails on the 4th edge case. Without a test, you ship it. Five lines of `assert` cost you zero tokens and save a production incident. *But note:* passing unit tests ≠ passing a security audit. You still need SAST, dependency scanning, and review for OWASP Top 10.

- **Treating the LLM as IDE autocomplete.** You do not type `fun` and expect the model to finish your entire crate. You do not type `const x =` and expect a full Express router. The LLM is a *junior developer who reads your ticket*, not an autocomplete. Give it the ticket (spec), not a half-typed sentence.

- **No version control on the spec itself.** You regenerate the code, it changes, you lose the *why*. If your spec lives in a `.txt` on your desktop and you "remember" what you wanted — you have lost the contract. **`git init` your specs folder. Period.**

---

## 6. Practical complexities to expect

| Complexity | Mitigation |
|------------|------------|
| **Spec drift** over months | CI gate: on every spec-file change, auto-regenerate + re-run tests. Alert on diff > threshold. |
| **Cross-cutting concerns** (auth, logging) shared across specs | Maintain a `00-shared-preamble.md`; regenerate dependents on preamble change. |
| **Non-determinism** in generation | Pin `temperature = 0`, `top_k = 1`, and seed (if the provider supports it). Keep the model version pinned. |
| **Small-model quality ceiling** | Two-stage pipeline: small model generates → confidence check (test pass rate) → escalate to large model on failure. |
| **Unicode / bidi edge cases** beyond code-point reversal | Add explicit test vectors: `"👨‍👩‍👧"` (ZWJ sequence), `"אבג"` (RTL), `"café"` (combining accent). |
| **Token-count variance** across providers | Measure with the provider's own tokenizer in CI. Do not hard-code "80 tokens" as a budget. |
| **Prompt injection via spec content** | Validate spec structure before LLM call; sandbox the generation; treat output as untrusted until it passes tests + SAST. |

---

## 7. Closing loop

Good spec = cheap inference. That is the whole trick. You are not being "more rigorous" for its own sake. You are *converting open-ended generation into a bounded, verifiable, single-shot task*. The model does not have to guess what you meant. It does not have to juggle 14 contradictory instructions in a 40k-token context. You hand it a 5-line contract, it hands you 10 lines of code, you run a test, green, next spec.

**Mantra:**

> *"If you cannot write the spec in 5 sentences, your task is too big for one call."*

### CTA

Open your terminal *right now*. Pick the next tiny thing you are building — a utility function, a regex, a config parser. Write the spec in 5 lines. Paste it. Generate. Write 3–5 asserts. Run. Count your tokens.

Then do the same thing *without* the spec. Count again.

The delta is your saved budget, your saved time, and your saved sanity.

```bash
# your terminal, 10 minutes from now
$ cat specs/reverse.md
SPEC: reverseString(s: string|null|undefined): string|null
  null→null, ""→"", "abc"→"cba"
  TS, stdlib only, ≤10 lines, temperature=0

$ npx vitest run
 ✓ src/reverse.test.ts (5 tests) 3ms
 PASS  5/5

# tokens spent: ≈ 120. tokens "squeezed": ≈ 1 680.
# tokens burned for nothing: 0.
```

That is SDD for the smallest. No architecture diagrams. No JIRA tickets. One file, one call, one green check.

Now go write your next spec.

---

*≈ 1 900 words. One terminal. One function. Zero wasted tokens. One OWASP checklist you actually used.*
