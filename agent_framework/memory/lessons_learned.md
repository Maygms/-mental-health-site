<lessons_learned>

## Technical Lessons
Errors related to code, dependencies, commands, and tooling.

| Date | Agent | Error | Solution | Status |
|---|---|---|---|---|
| 2026-04-01 | apd-frontend-dev | `write_to_file` truncates large CSS files mid-rule when content exceeds token output limit | Split large CSS into multiple `apply_diff` append operations after initial write; verify last lines with `read_file offset` before appending | ✅ Resolved |
| 2026-04-01 | apd-frontend-dev | `apply_diff` fails with "Unexpected end of sequence" when replacement block is too large (>200 lines) | Keep each SEARCH/REPLACE block under ~150 lines; use multiple sequential `apply_diff` calls for large appends | ✅ Resolved |
| 2026-04-01 | apd-frontend-dev | `apply_diff` 95% similarity failure when searching for truncated content that ends mid-tag (no closing `</a>`) | Use `read_file` to get exact truncated text including the incomplete tag, then match it exactly in SEARCH block | ✅ Resolved |
| 2026-04-01 | apd-frontend-dev | HTML pages also truncated mid-footer when written as single large `write_to_file` | For pages >300 lines, write the main content first then use `apply_diff` to append the footer; or keep footer concise | ✅ Resolved |

## Behavioral Lessons
Errors related to APD protocol, message format, and operational rules.

| Date | Agent | Error | Solution | Status |
|---|---|---|---|---|
| 2026-04-01 | apd-seo-specialist | `apply_diff` line numbers shift after large head insertions (100+ lines) — subsequent diffs targeting original line numbers fail | After inserting large `<head>` blocks, use `read_file` with offset to verify new line numbers before applying further diffs to the same file | ✅ Resolved |
| 2026-04-01 | apd-seo-specialist | FAQ `<button>` elements lacked `aria-controls` and `id` pairing — accordion panels had no programmatic association | Added `id="faq-btn-N"` to each button, `aria-controls="faq-answer-N"` to button, and `id="faq-answer-N" role="region" aria-labelledby="faq-btn-N"` to each panel | ✅ Resolved |
| 2026-04-01 | apd-reviewer | FAQ accordion JS overwrote static HTML `id`/`aria-controls` attributes with random IDs, breaking the carefully set HTML associations | Updated JS to check for existing `id` and `aria-controls` before assigning; only assign if missing — always preserve static HTML ARIA attributes | ✅ Resolved |
| 2026-04-01 | apd-reviewer | Filter button `aria-pressed` state was not updated by JS — only `.active` CSS class was toggled, leaving ARIA state stale | Updated filter button JS to call `setAttribute('aria-pressed', 'true'/'false')` alongside class toggling | ✅ Resolved |
| 2026-04-01 | apd-reviewer | 4 value cards placed in `grid--3` creates an orphaned single card on the last row at desktop breakpoint | Use `grid--4` for 4 equal items; `grid--3` is only appropriate for multiples of 3 | ✅ Resolved |

</lessons_learned>
