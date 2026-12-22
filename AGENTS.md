# tree-sitter-gnuplot

Grammar for gnuplot 6.x: `grammar.js` plus the external scanner `src/scanner.c`. Setup, commits and PR rules: `.github/CONTRIBUTING.md`. Deferred designs: `docs/deferred.md`. Measurements behind the size rules: `docs/audit-2026-07.md`.

## Build and test

```bash
tree-sitter generate                # after any grammar.js change
tree-sitter test                    # full corpus
tree-sitter test --include "name"   # subset by partial match (-f is not a flag)
npm run gen:keywords                # after touching keyword tables; CI diffs keywords.json
```

- Never edit `src/parser.c`, `src/grammar.json` or `src/node-types.json` by hand, but commit them with the `grammar.js` change: they are tracked.
- `tree-sitter parse` and `test` recompile the parser into `~/.cache/tree-sitter` (about a minute cold). Warm it before timing a hang.
- Goal: zero ERROR/MISSING on valid gnuplot. Recovery also inserts zero-width nodes that print without a MISSING label; find them with `perl -ne 'print if /\[(\d+), (\d+)\] - \[\1, \2\]/'`.
- When an error cascades, fix the root, usually a hungry `prec.right` repeat that eats the next statement.
- gnuplot syntax: Context7 `/websites/gnuplot_info_docs_6_0`, then real gnuplot. Real gnuplot wins over the spec.

## Keywords and abbreviations

- Every keyword goes through `reg()`/`key()` or a scanner table row. `key()` with `aka = undefined` yields a node named by its matched text, which queries cannot capture: always give an alias. `K.l/r/t/b/c` are unaliased regexes, so alias them at each use.
- **Verify `min_chars` by resolution, never by acceptance.** gnuplot accepts an ambiguous prefix and silently resolves it to the first table entry. Probe with `gnuplot -e 'set <opt> <prefix>; show <opt>'` and keep the shortest prefix that still reports the keyword.
- `GOPT_KWS` is one global table for every generic body. A row's `min_chars` is the shortest value valid in any body, not the strictest. Only two things are bugs: a row that resolves to a different keyword than gnuplot, or one stricter than gnuplot everywhere (`docs/audit-2026-07.md` §8).
- First match wins, so order matters for equal-prefix families, and some rows are unreachable behind earlier ones. Simulate the matcher before trusting a minimum.
- Builtin function words (`int`, `exp`, `log`, `min`) never get rows. Common variable names (`out`, `do`, `name`, `eps`, `input`, `in`, `r`) stay rowless or need 4 or more characters. `reset` and `raise` have no rows because they are commands on a following line.
- When gnuplot's `no` form is shorter than the protected bare word, add an explicit row (`nologfile` 5 beside `logfile` 4).
- `right` has minimum 1 in `label_opts` and 2 in `style_opts` on purpose: a 1-character `r` there collides with the `filledcurves` radius keyword.

## Generic option bodies

About 60 set/show bodies, the terminal options and the tics options share `_gopts` / `_gopts_style`.

- An unlisted sub-keyword degrades to an identifier and silently ends the body early, with no ERROR node. When an option misparses, add the `GOPT_KWS` row.
- Alias the shared body, never clone it (`t_opts: $ => $._gopts_style`). A clone costs about 1 MB of parser.c and 400 states.
- Gate optional bodies with `_gval_sep` at the call site, or a command word on the next line gets swallowed. `_gval_bind` is the separate token for the two value-binding sites inside `_gopts`; it lets the scanner refuse to bind `font`.
- Unit suffixes live inside the `number` token (`10cm`). Free-floating unit words measured catastrophically.
- In the keyword peek, `-` and `+` are deliberately not treated as operators (`levels incremental -20`). A dot directly after the word is string concatenation; a dot after whitespace starts a number.
- Peeked row tokens can include trailing spaces. Consumers trim leaf text.
- Do not convert these to the generic body: `x*range`, label, datafile, pm3d, table, nonlinear, paxis, multiplot, overflow, vgrid, monochrome.

## Command newline gate

Every `cmd_*` wraps its argument tail in `optional(seq($._gval_sep, <tail>))`, so a newline, `;`, `#` or EOF after the keyword ends the command.

- Use `_gval_tail` for tails that can start with a range block (plot, splot, vfill, fit, stats).
- Every aliased or GLR sibling of a gated rule must shift the same gate, or the fork is lost silently. That is why `_set_multiplot` and `_unset_multiplot` have a mandatory gate.
- `cmd_undefine` has no gate: its `token.immediate` tail is already bounded by the newline.
- Bare commands (`set`, `plot`) parse as valid by design.

## External scanner

- `externals` in `grammar.js` must match the scanner enum order exactly.
- `scan_keywords()` reads the word once per scan call, then tries commands, plot styles and style attributes. The lexer does not reset between sub-scanners.
- `skip_whitespaces` must mirror the extras regex `/\s|\\|;/`. The `;` in extras is intentional.
- `is_assignment_context` looks ahead with `consume()`, never `skip()`, which yields zero-length nodes after `mark_end`.

## Parser size

- The unit of cost is one statement-start token, about 208 KB of parser.c. Changes that move neither `TOKEN_COUNT` nor `LARGE_STATE_COUNT` are nearly free.
- Keywords belong in the scanner. Each one moved to the grammar costs about 85 KB and 21 MB of generate RAM.
- Merge tokens only when continuation and precedence are identical. Not mergeable: `*`, `<<`/`>>`, `^`/`|`, `&&`/`||`.
- The `_eos` terminator redesign is refuted (+44 to 48 % states). Do not retry it.
- Measure with `/usr/bin/time -l tree-sitter generate`, the STATE/SYMBOL/TOKEN counts in `src/parser.c`, its size, and the corpus. Diff `src/node-types.json` to prove the tree did not move.

## Precedence and conflicts

- The PREC table mirrors gnuplot's own parser, verified pair by pair against 6.0.5. The published spec table is wrong.
- A shift/reduce on a comma inside one rule is decided by the production's outer precedence. Split the rule into per-length productions (`position`).
- `optional($.named_rule)` that silently skips: extract an inline rule plus a singleton conflict (`_paxis_label`).
- `label` tags use `_tag_atom`, without strings, arrays or functions: strings conflict with `label_opts`, and `sprintf(...)` must parse as the label expression.

## Aliases and queries

- Alias names (`cmd`, `opt`, `arg`, `axis`, `flag`, `mod`, `coord`, `attr`, `plt_st`, `st_opt`, `name`) are public API for `highlights.scm`, `keywords.json` and gnuplot-lsp's semantic tokens. Renaming one is a breaking change, and a new one also needs the tier whitelist in `scripts/gen-keywords.mjs`.
- An alias means clause family plus function, never the keyword string. The same word in two families gets two aliases (`set title` is `arg`, plot `title` is `attr`).
- Queries compile lazily, so dead anonymous captures fail only when used. After removing literals, run `tree-sitter query queries/highlights.scm <file>`.
- `system`, `complex`, `def_var` and `fontspec` are uncaptured on purpose: a node-level capture would override their children.

## Releases

- release-please bumps versions and publishes to npm, crates.io and PyPI in one workflow run through OIDC trusted publishing. Never bump by hand.
- A file outside `extra-files` in `.release-please-config.json` never updates. `tree-sitter.json` stays out on purpose: bumping it desyncs the version stamp in parser.c and fails CI's generate-diff check.
- The Makefile version marker has no space before `#`.
- `package-{npm,crates,pypi}.yml` are vendored from tree-sitter/workflows with upstream PR #54 applied. Delete them if it merges.
- Keep the `tree-sitter-cli` devDependency current. The crates job needs `generate: false`.
- `main` accepts pull requests only.
