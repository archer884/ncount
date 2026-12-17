# ncount — agent notes

A small Rust CLI that computes word/paragraph stats from Markdown, treating
`<!-- -->` HTML comments and `[^footnotes]` as noise. Written to replace a
slower C# version; startup + full-book run is single-digit milliseconds
(~8ms against a full novel), so "high performance" here means "doesn't
interrupt flow state," not raw throughput at scale.

Real test fixtures: the user's actual manuscript lives outside this repo at
`/home/archer/Documents/books/eos-2024/src/*.md` — nine chapter/note files
with real headings, comments, and footnotes. Prefer running against those
over inventing synthetic fixtures; `resource/sample.md` in this repo is a
smaller canned sample for quick checks.

## Pipeline (main.rs)

`cli::Args` flattens a single `CommonArgs`, which carries `paths`,
`--filter`/`-f`, `--verbose`/`-v`, `--watch`/`-w`, and (with the
`progress` feature) `--progress`/`-p` and `--days`. `-w` → `tui::run`
(see "TUI" below); `-p` → `progress::run` (see "Progress chart" below);
neither → `run_once` (classic one-shot table, below).
(Dropping the earlier `tui` subcommand also retired the clap-disambiguation
spike it needed — a literal `tui` first token vs. the `paths: Vec<String>`
positional — since there's no subcommand to disambiguate anymore.)

`run_once` (classic one-shot mode, `main.rs`):

0. With no paths (or just `-`), the text is read from stdin instead —
   `noclip v | ncount` for counting a single excerpt. A terminal stdin
   is an error (`Error::NoInput`) rather than a silent wait for EOF.
   Text before the first heading (all of it, for a typical excerpt) is
   reported as an `(untitled)` row (`document::UNTITLED`; `Document::iter`
   yields a headless document only when it holds paragraphs, so
   skipped-level placeholders stay hidden). This restored behavior lost in
   2020's `83c279d` "Make headings non-optional"; the TUI shows the same
   row as a top-level leaf that never parents the headings after it.

1. `materialize_files()` resolves paths/globs to files and **sorts** them,
   because non-Windows readdir order is inode order, not name order.
2. `filter::TextFilter::lex()` — a lexer/bundler pipeline (see below) turns
   each file's raw text directly into a stream of heading/paragraph events,
   skipping comments/footnotes/notes as it goes rather than materializing a
   separate cleaned copy of the text first.
3. `document::DocumentBuilder::apply()` consumes that event stream and
   builds a tree of `Document`s keyed by Markdown heading level (`#` depth).
   Word counts come from `count_words()` (`pub(crate)`, used by both
   `document.rs` and `filter.rs`), which fast-paths pure-ASCII text through
   a hand-rolled tokenizer and falls back to `unicode_words()` for anything
   else (see below).
4. `fmt::StatFmt` — walks the finished `Document` tree, optionally filters
   to a subtree by heading (case-insensitive prefix match), and renders a
   `prettytable` table to stdout, with a running cumulative word total.

### The lexer/bundler rewrite (`filter.rs`)

Replaced the original design (one regex `replace_all` producing a fully
materialized cleaned string, then `document.rs` doing `.lines()` +
per-line heading/word parsing) with a pipeline the user specifically
designed to avoid a bug they'd hit in an earlier attempt at this: a
comment/footnote landing in the *middle* of a line must not fragment that
line into two separate paragraphs. Went through two iterations — the
second (`Chunks`, current) came from the user directly after seeing the
first (`Fragments`, a per-line lexer) turn out performance-neutral; both
are recorded here since the reasoning behind the second design only makes
sense in contrast to the first.

**Current design — `Chunks` (coarse lexer) + `Lines` (boundary-merging bundler):**

- **`Chunks`** (private iterator in `filter.rs`): walks the raw text via
  `regex::Regex::find_iter` (scan only, no allocation), yielding the
  surviving text *between* matches as a single `&str` slice each — unlike
  a per-line lexer, one chunk can span many real lines; it only splits at
  a removed span. Cost scales with how many comments/footnotes exist
  (typically a handful in a whole book), not with line count (thousands).
- **`Lines`** (private iterator in `filter.rs`): runs ordinary
  `str::lines()` — a well-optimized std primitive — over the bulk of each
  chunk, and only does the "hard" work (per the user's own description of
  what made their earlier attempt tricky) at the two ends of each chunk.
  That work reduces to one check: does the chunk end with `\n`? If yes,
  its last line was already cleanly terminated before the next match even
  started, so the next chunk starts a genuinely new line. If no, the match
  spliced two textual halves together inline (a comment sitting
  mid-sentence), so the next chunk's first line gets merged onto this
  chunk's dangling last line before either is classified or counted. A
  `pending_mode: LineMode` (`Undecided` / `Heading(CompactString)` /
  `Paragraph(u32)`) plus a `pending_non_whitespace: bool` carry across
  chunk boundaries to make that merge possible; every other line within a
  chunk is unambiguous and gets classified/counted directly.
- **`DocumentBuilder::apply`** (`document.rs`) unchanged by either
  iteration — it only ever consumed `LineEvent`s, never cared how they
  were produced.
- Skip-blank-line semantics, heading text reassembly through an inline
  comment, and the zero-word-but-non-blank-line case (`"---"`) all carry
  over unchanged from the first iteration (see the test list below) —
  swapping `Fragments` for `Chunks` didn't change any observable behavior,
  only how cheaply it gets there.

**Validation (repeated for this second iteration, not assumed from the first):**
all 24 tests (18 original + 6 lexer-specific, unmodified from the first
iteration) still pass without changes, confirming the rewrite is
behavior-preserving. Also re-ran the full differential check — old
(`replace_all`) vs. new (`Chunks`/`Lines`) binaries built side by side via
`git stash`, diffed over the user's whole real book, every file
individually, and `resource/sample.md` — byte-identical in every case.

**Performance — better than the first iteration, still not a clear win,
reported honestly:**

| | original (`replace_all`) | `Fragments` (1st, per-line) | `Chunks` (2nd, per-match) |
|---|---|---|---|
| `lex`/`filter` + `apply`, mean of 30 runs | ~2.37ms | ~2.49ms | ~2.43ms |

The second design cut the gap to the original roughly in half (from ~5%
slower to ~3% slower) by moving the boundary-merge bookkeeping from
"once per line" (~3,135 times in the real book) to "once per match"
(a few dozen times) — exactly the mechanism the user predicted. It didn't
fully close the gap or overtake the original in wall-clock terms; on this
corpus, `str::lines()` + a plain `starts_with('#')` check per line is
apparently about as fast as this gets without also restructuring
word-counting itself. Allocation traffic (measured the same way as the
first iteration, via a temporary counting `#[global_allocator]`) should
carry over essentially unchanged from the first design's ~31% reduction
in total bytes allocated, since `Chunks` still never materializes a
cleaned copy of the text — not independently re-measured for this second
iteration, since the mechanism (chunks are slices of the original text,
same as fragments were) doesn't change that story.
- `libsw` dependency removed — it was only ever used for the old
  `filter_text`'s per-call debug timing, which doesn't map cleanly onto a
  lazy iterator API (there's no single "elapsed time for filtering" moment
  to log anymore; the work is spread across however many `.next()` calls
  the caller makes).

## TUI (`src/tui.rs` + `src/tui/`)

`ncount -w <paths> [-f ...]` — an interactive, auto-refreshing
alternative to the classic one-shot table, built on `ratatui` + `crossterm`
+ `notify`/`notify-debouncer-mini`. Reuses `document.rs`/`filter.rs`
completely unchanged; `fmt.rs` stays the renderer for the classic path only.

- **One `Document` per resolved file** (`tui/app.rs::App::files`), each
  built through its own fresh `DocumentBuilder` — confirmed earlier in this
  session that a builder is safe to use per-file rather than folded across
  a whole directory. This is what makes watch-mode refresh cheap: a
  file-change event only rebuilds *that* file's `Document`
  (`App::reload`), not the whole tree.
- **`App::reload` is infallible by design** (fixed 2026-07-24, after a real
  crash): the watcher fires on *any* event for a tracked path, including a
  plain delete, and the old `read_to_string()?` propagated straight out of
  the event loop — so `rm`'ing a watched chapter (or Helix's temp+rename
  save getting its events split across debounce batches mid-dance) killed
  the whole TUI with "No such file or directory (os error 2)". Now a failed
  read is retried after 10ms and again after 75ms (covers the
  unlink/rename gap of an editor's atomic save; anything still unreadable
  after that has been gone longer than a save dance, and the directory
  watch fires a fresh event the moment the path exists again — inotify *is*
  the recovery mechanism, no polling loop needed). A file still unreadable
  after the retries just drops out of the table — rows vanish, no status
  message, per explicit user instruction: a missing file is not an error,
  same as a glob not matching under `watch ncount src/*` — and reappears
  when a later reload succeeds. `LoadedFile.document` is an `Option` for
   exactly this reason, and `rows()` clamps the selection so it can't dangle
   past a table that shrank under it. Since 2026-08-14 the clamped cursor
   also *snaps back* (fixed after real helix usage: rapid saves
   occasionally outlast the retries, and the sticky clamp left the
   selection on whatever row inherited the index when the file came
   back): when the selected row vanishes because its file hid, `rows()`
   records its `(path, heading)` in `deferred_selection` — the same
   keyed-restore mechanism the pinned-exception fold flow uses, located
   via a `last_rows_keys` snapshot of the previous projection since
   indices are ambiguous once rows shift — and restores it when the
   reload succeeds. Explicit navigation during the gap cancels the
   restore (the navigators already cleared `deferred_selection`); a file
   that returns with the heading renamed gives up rather than deferring
   forever; and while the file is gone the cursor rides a clamped
   surviving row instead of hiding. `App::load` (startup) is deliberately
   the opposite: strict, first try, no retries, no hiding — every path must
   read cleanly or the program exits.
- **`tui/watch.rs`** watches the *parent directories* of resolved files
  (not the exact file paths) via `notify-debouncer-mini`, 300ms debounce —
  required because editors save via write-temp-then-rename (confirmed with
  helix/vim's pattern in a driver test: renaming a new inode over the
  watched path still fires a debounced event when the directory is
  watched). Events are filtered down to the tracked path set and delivered
  through a plain `mpsc::Receiver<DebounceEventResult>` (the crate has a
  builtin `DebounceEventHandler` impl for `mpsc::Sender`, so no manual
  callback/channel plumbing was needed). The tracked set is replaceable
  (`set_tracked`) because live glob patterns change membership (below),
  and the watched dirs additionally include each pattern's literal prefix
  (`cli::pattern_base_dir`) so a pattern matching nothing at startup still
  sees its first match arrive.
- **Live glob patterns** (added 2026-07-24): `ncount -w 'src/chapter.*'`
  — *quoted*, so the pattern survives to argv. An unquoted glob is
  expanded by the shell before exec and its membership is frozen forever;
  the program fundamentally cannot distinguish those args from hand-typed
  paths, so the user-facing rule is "in watch mode, quote your globs."
  `cli.rs` gained a watch-mode-only partition,
  `CommonArgs::watch_sources()`, applying the same literal-vs-glob test as
  `materialize_files` (path exists → literal, else → glob) but returning
  globs unexpanded as `WatchSource::Pattern`s.   `materialize_files` itself
  is deliberately untouched: run-once behavior, zero-match error
  included, must not change (explicit user instruction).   One thing
  `expand_pattern` does NOT mirror... actually no longer anything: both
  it and `materialize_files` absolutize the pattern before calling
  globwalk, because with `max_depth(1)` a relative pattern containing a
  directory component (`src/chapter.*`) matches nothing at all — the
  depth budget is spent before the walk reaches the matches (bare `*.md`
  and absolute patterns are unaffected). Surfaced 2026-07-24 as "quoted
  globs don't work in fish" — fish was passing the pattern through
  correctly; the bug was shell-independent and covered by zero tests
  because every test/fixture had used absolute patterns. Fixed in
  watch mode's `expand_pattern` first, then in `materialize_files` the
  same day once the user ruled the run-once instance a regression;
  zero-match handling in run-once (still an error) deliberately
  unchanged. The TUI
  re-expands patterns once per event-loop tick (`App::sync_patterns`,
  which early-returns when there are no patterns): newly matching files
  are added, no-longer-matching pattern files drop out of the set
  entirely, literal-arg files are never dropped (they hide via `reload`
  as before). A pattern may match zero files at startup — the
  files-must-exist-at-startup rule is relaxed for pattern args only, per
  user. Per-tick re-expansion (rather than reacting to specific event
  kinds) keeps membership self-healing regardless of event ordering; cost
  is one directory scan per pattern per 150ms tick, trivial next to the
  per-tick redraw. Known edge: a pattern whose literal prefix dir doesn't
  exist yet can't be watched — it still gains files via sync, but their
  content won't live-refresh (no events) until restart. Directory args
  are *not* live (resolved once at startup); only glob patterns are.
- **Filtering** mirrors the CLI's fallback exactly: try `get_heading()`
  against each file's `Document` in order, first match wins; no match shows
  a status-line warning (in-app equivalent of the CLI's stderr warning) and
  falls back to showing everything. `-f`/`--filter` just seeds the initial
  value; `f`/`/` opens a live text-input (vim/helix-style) to replace it at
  runtime, `Enter` applies, `Esc` reverts to whatever was active before.
- **Tree folding and per-row stats** — the CLI's `-v` is accepted (for
  `CommonArgs` flag-compatibility) but *ignored* in the TUI, per explicit
  instruction. The initial view contains only top-level headings. `l`/`→`
  unfolds the selected section when it has children; `h`/`←` folds it again.
  Fold state is keyed by `(file path, heading text)`, not row index, so live
  pattern membership changes cannot scramble it. A folded section's Words
  value is its whole subtree total; an unfolded section's Words value is only
  its direct paragraphs, while Total remains the running total over the
  visible structural rows. `v` toggles the separate pin state. A pinned
  descendant remains visible as an exception when an ancestor is folded, but
  does not add a second copy of its words to the running Total. `h`/`←` on an
  unpinned leaf folds its parent and selects that parent; on a pinned exception
  it preserves the pinned selection. `l`/`→` on the pinned exception reopens
  the parent and restores the row. The renderer swaps between compact (`§ Words Total`) and
  verbose (`§ Count¶ Avg¶ Long¶
  Words Total`) table headers when any row is selected or pinned. Compact rows
  use the otherwise-empty detail-column space for their headings; selected and
  pinned rows retain the normal constrained heading cell.
- **Navigation**: `j`/`k`/`↑`/`↓` move the `ratatui::widgets::TableState`
  selection (which drives scroll-into-view automatically — no hand-rolled
  scroll math). `PgUp`/`PgDn` scroll the viewport by one page *without*
  moving the cursor off its screen row: the offset advances by one page
  and the selection is re-placed at the same on-screen position
  (`app.rs::page_down`/`page_up`, page size from `tui.rs::page_size`,
  recomputed per keypress from the terminal height minus the footer and
  the table header). This relies on ratatui's `Table` only re-deriving the
  offset when the selection leaves the viewport, so a manually-set offset
  with a visible selection is left intact. `q`/`Esc`/`Ctrl-C` quit.
  Ctrl-C needed explicit handling since raw mode intercepts the signal
  (crossterm never delivers a SIGINT in raw mode — it arrives as a normal
  key event with `KeyModifiers::CONTROL`).
- **Shortcuts dialog** (added 2026-08-14): the footer no longer lists the
  keybindings (it was too busy) — it shows the word count flush left and
  `? shortcuts` flush right on opposite ends of the bottom row (since
  2026-08-15, replacing a `NNN words  |  ? shortcuts` pipe-separated
  single string; rendered by `render.rs::render_footer`, which splits the
  footer into two `Min(0)` halves so each end aligns independently —
  filter input and status messages still render full-width left-aligned).
  `?` opens a centered modal (`Mode::Help` in `app.rs`, rendered by
  `render.rs::render_help`: a `Clear` + bordered `Paragraph` whose lines come
  from `help_lines()`, sized by `help_area` to fit content and clamp to small
  terminals). Any key press dismisses it — including `q` and Esc, which only
  quit from `Normal` mode. Verified via the pty/pyte driver approach.
- **Terminal safety**: a panic hook (installed in `tui::mod`'s
  `init_terminal`) disables raw mode and leaves the alternate screen before
  the default panic handler runs — without it, a bug in the TUI leaves the
  user's shell stuck. Verified end-to-end (not just by reading the code) by
  driving the compiled binary through a real pty (Python + `pyte`, since no
  tmux/screen was available in this environment) — confirmed clean
  `\x1b[?1049l\x1b[?25h` (leave-alt-screen + show-cursor) in the raw output
  tail after `q`, and exit code 0 after both `q` and Ctrl-C. Pty-driver
  notes for future verification (learned the hard way, 2026-07-24): set
  the pty winsize or ratatui draws into a 0×0 area; read the pty
  *continuously* or the 64KB buffer back-pressure stalls the redraw loop;
  assert against single-token needles because ratatui's diff renderer
  skips unchanged space cells, splitting multi-word strings across cursor
  movements; and force a full redraw with a SIGWINCH resize when checking
  for content that merely *stayed* on screen (diff frames never re-emit
  unchanged cells).
- Module layout deliberately mirrors the existing `fmt.rs` + `fmt/heading.rs`
  pattern already in this codebase: `src/tui.rs` (entry point, terminal
  setup/teardown, event loop) + `src/tui/{app,render,watch}.rs`, **not**
  `src/tui/mod.rs` — this project's explicit preference is no `mod.rs`
  files (2018-style module paths only).

## Progress chart (`src/progress.rs` + `src/progress/`, feature `progress`)

`ncount -p <paths> [--days N] [--goal N] [-f ...]`: a *static* chart (printed once,
not part of the TUI, per user) of words added and words cut per day, read
from the git history of the repo the paths live in. Added 2026-10-28;
switched from net change to both sides 2026-11-09 (see "Added and cut").

- **Feature-gated, off by default** (`progress = ["dep:gix", "dep:jiff",
  "dep:globset", "dep:similar"]`), to keep the base binary lean: 2.9MB →
  4.2MB release, 144 → 236 crates (`similar`, added later, is one
  zero-dependency crate). The `-p`/`--days` fields on `CommonArgs` are
  `#[cfg(feature = "progress")]`, so a build without the feature doesn't
  advertise them. It's a flag, not a subcommand, to avoid reviving the
  subcommand-vs-`paths`-positional clash that dropping `tui` retired.
- **gix, not shelling out to `git`**: chosen by the user for robustness
  (no dependence on the user's git config, pager, color, or date
  settings, or on `git` being installed), not speed. Measured beforehand:
  shelling out would have been ~50–75ms of git work for 110 days. The
  user ruled out C libraries (so no git2/libgit2); gix with
  `default-features = false, features = ["sha1"]` has no `cc`/`cmake`/
  `-sys` crates in its build graph (zlib via pure-Rust `zlib-rs`).
  `pack-cache-lru-static` was tried and made no measurable difference.
- **Chart rendering uses ratatui's `Chart` widget** (`GraphType::Bar`,
  `Marker::Braille` for every dataset), already a dependency, rendered into an
  off-screen `Buffer` and dumped as text (`chart::to_text`, ANSI only on a
  TTY). The user preferred an existing charting library over hand-rolled
  drawing for maintainability. Two ratatui layout facts the code relies
  on: y labels are padded to a fixed `LABEL_WIDTH` so each day's column is
  known up front, and ratatui caps the label gutter at a third of the
  area's width, so `bar_width` enforces `MIN_PLOT_WIDTH` (otherwise a
  one- or two-day chart truncates labels and shifts every column).
  Height is a fixed 10 rows (`PLOT_ROWS`), 40 braille dots of
  resolution. Terminal-height sizing (up to 30 rows) was tried
  2026-10-28 and dropped by the user: compact is more useful than tall.
  Gains rise above the zero line, cuts hang below it, and a day can have
  both. The two halves are **two `Chart`s stacked into one buffer** (the
  upper one has no x labels, so ratatui draws no x axis for it): canvas
  layers replace each other a whole cell at a time, so in one chart a
  day's gain and cut bars would clobber each other in the cell holding
  zero. `split_rows` shares the rows in proportion to the window's most
  added vs. most cut (one scale for both), except that gains always keep
  at least half: a purge day otherwise flattens every drafting day. Each
  half's extreme reaches its edge, so heights only compare within one
  chart. All datasets share one marker on purpose (user's call, 2026-10-28): with
  half-block bars over a braille zero line, gains started at the middle of
  the zero row, below the line's dots. Braille cells are two dots wide, so
  x bounds are in dots (`[0, 2 × plot − 1]`, mapping exactly) and each
  day fills both dot columns of its cells. A side with no words gets no
  bar, only the zero line (always `⣀`, the bottom dot row of the upper
  half).
- **Daily goal** (user's spec, 2026-10-28; ported onto added/cut
  2026-11-10): a day with ≥ `--goal` words *added* (default 500,
  `progress::DEFAULT_GOAL`: the user's own daily target, made settable for
  other authors) is a success regardless of what it cut, and the summary
  line counts them (`· 7 days at 500+`). `--goal` is an `Option` like
  `--days`, defaulted in `progress::run` rather than via clap, must be
  ≥ 1, and reaches `chart::render` as a parameter. Its added bar is
  `SUCCESS` yellow (ordinary gains `RISE` cyan, cuts `FALL` red; yellow
  vs. blue chosen because it survives red-green color blindness). The goal
  is marked on the upper half's y scale with a yellow `┤` tick and label
  (`+500` by default). ratatui only spaces axis labels evenly, so
  `mark_goal` writes them into the rendered buffer at the row the canvas
  maps the goal to (same rounding formula as ratatui's braille grid),
  skipping the label if that row already holds the top or zero label. The
  upper half's top is `max(most added, goal)`, and that (not the raw most
  added) is what `split_rows` gets, so the mark is visible even when no
  day reached it, and a cuts-only window still gives gains half the rows
  instead of the one-row zero line.
- **Added and cut** (`progress/diff.rs`, 2026-11-09, the user's idea):
  net change hid drafting, since beat sheets (hundreds of words, in plain
  text) are deleted as their scenes are written. Oct 5 in the real book:
  +3,452 / −3,604, which the net chart showed as a −152 dip. Each day is
  diffed against the day before, the charted files concatenated in path
  order (so `-f` diffs just the section's paragraphs):
  1. Paragraphs first (by exact text). A paragraph deleted in one place
     and inserted unchanged in another counts as neither, which covers
     reordered scenes and renamed files: `chapter.05.md` →
     `defunct.05.md` sorts elsewhere and showed as ±41k before this.
  2. Each remaining changed run is diffed word by word, so the
     Yeneth → Ismay rename costs a word per mention, not a paragraph.
     Tokens are `unicode_words()` over the paragraph text, whose pieces
     (split by inline comments) are joined by `\n`, a hard UAX#29
     boundary, so the token count equals `count_words`'s count exactly.
  3. Inside a changed run, an equal stretch shorter than `MIN_KEPT` (3)
     words with changes on both sides counts as cut-and-rewritten: plain
     word diffs match the scattered "the"/"she"/"Aria" between a beat
     sheet and its scene and undercount both (120–875 words a day on the
     real book; `git diff --word-diff` has the same flaw).
  Added − cut equals the net change by construction; `History::change`
  `debug_assert`s it, and a debug build over all 400 days (`src`,
  `src/chapter.*`, `-f 'Chapter IV'`) never trips it. `similar` with
  `Algorithm::Histogram` and words interned to `u32`: Myers on `&str` was
  ~2.5× slower (large beat sheet → scene runs), and totals differ by
  under 0.5%. Text moved *out* of the charted set (scenes from a chapter
  into `defunct-scenes.md` under `src/chapter.*`) is a real cut.
- **Day semantics** (`progress/history.rs`): first-parent chain from HEAD,
  committer dates (amend keeps author date; committer date is when the
  words landed), local time zone via `jiff::tz::TimeZone::system()`, a
  4am rollover (`DAY_ROLLOVER`). Each past day is the tree of the first
  chain commit whose day is ≤ it. Today reads the *working tree*, so
  uncommitted words count. Days before the first commit are `None`
  (rendered blank, no zero line). The first day with data is a baseline
  with no bar. Default sizing trims leading `None` days; an explicit
  `--days` keeps them. `--monthly`/`-m` (2026-12-17, conflicts with
  `--days`) is just an explicit window of `today.day()` days, so it
  charts the 1st through today (rollover-adjusted `Clock::today`, so at
  2am on the 1st it's still last month's last day) and keeps blanks the
  same way `--days` does. A missing parent (shallow clone) ends the walk
  quietly.
- **Membership**: every path argument resolves to (directory, name
  selector), the same one-level reach as run-once's directory args and
  `max_depth(1)` globs. The *same* selector is applied to each historical
  tree and to today's directory listing, so the two can't disagree and
  fake a jump on today's bar. Literal paths that don't exist any more
  still match in history (`canonicalize_lenient` keeps them comparable to
  the canonical workdir). Symlinks are skipped in both (a symlink's blob
  is its target path). Overlapping args count a file once (run-once
  doesn't dedupe; deliberate difference).
- **`-f`** follows the TUI's per-file first-match-wins rule, so counts
  can be cached per blob. The section's paragraphs are located through
  `Document::find_heading` (`get_heading`'s match as an index into the
  headings in document order) and run until the next heading at its level
  or above. It falls back with the usual warning only when
  no charted day matches at all.
- **Caching**: a lexed `diff::Version` (paragraph texts + counts) per blob
  ID and a `Day` per tree ID, so a day whose tree didn't change is free
  and a commit that touched one chapter re-reads one file. Working-tree
  files are hashed as blobs (`gix::objs::compute_hash`) so an uncommitted
  but unchanged file is the same version. The lexer is generic over what a
  paragraph carries (`filter::Paragraph`: `u32` for the table/TUI, `Text`
  for the chart), so the run-once path is unchanged (re-timed: same
  ~4.3ms). Real book (release): ~24ms for 30 days, ~113ms for 110, ~251ms
  for 400; reading history is ~70ms of the 110, diffing ~40ms. Before
  diffing: ~20 / ~68 / ~168ms, about two-thirds word counting, one-third
  gix object reads. Parallel counting is the remaining lever if it ever
  matters.
- **Validated** by a differential against run-once: every one of 400 days
  (205 distinct commits) of the real book, each compared with plain
  `ncount` over a `git archive` of `git log --first-parent -1
  --before='<day+1> 04:00'` (committer date, like the code). Zero
  mismatches. The `-f 'Chapter IV'` total also matches run-once's filtered
  table. Tests (`progress/history.rs`) build throwaway repos with the
  `git` CLI (test-only dependency on `git`), with the global and system
  config isolated and committer dates pinned.

## Known issues

Fixed (2026-07-13), since the user confirmed the filter-fallback was the
only one of these actually hit in real usage — the other two were fixed
opportunistically since they were small and already understood:

- `Paragraphs::min` / `OverallStats::min` deleted. They were always 0
  (defaulted via `Default`, and `0.min(p) == 0` for all `p`), and never
  read anywhere in `fmt.rs` — dead and broken, so removed rather than fixed.
- `StatFmt::apply_filter` (fmt.rs) now `eprintln!`s a yellow warning to
  stderr (`no heading matching "..." found; showing everything`) when
  `--filter <heading>` matches nothing, instead of silently falling back
  to the full document. Fallback behavior (still shows everything)
  unchanged — only the silence was the bug, per the user. Coloring uses
  `owo-colors` (`OwoColorize::yellow()`), added as a dependency in place
  of hand-rolled ANSI escapes — zero-dependency crate, chosen by the user
  over `colored` and the already-transitive `anstyle`/`anstream` for a
  nicer `.yellow()` call site.
- Clippy lifetime-elision warning in `document.rs` (`iter(&'_ self) ->
  Box<dyn Iterator<Item = DocumentStats> + '_>`) fixed by spelling out
  `DocumentStats<'_>` explicitly. Not a real bug — clippy got stricter
  since this code was last touched.
- **Added a unit test suite** (`#[cfg(test)] mod tests` in `document.rs`
  and `filter.rs`, 18 tests total) as a characterization safety net before
  touching word-counting — covers heading/level tree building, paragraph
  aggregation, the "text before the first heading is invisible" quirk (see
  below), `get_heading` prefix matching, and comment/footnote/note
  stripping. Run with `cargo test`.
- **Added an ASCII fast path for word counting** (`document.rs`:
  `count_words` / `ascii_word_count`), profiled and measured, not just
  theorized:
  - Profiling the real binary (temporary `Instant` timers, since reverted)
    against the user's actual book showed `DocumentBuilder::apply`
    (tree-building + word counting) at ~83% of total runtime, dwarfing
    disk I/O (~1%) and comment/footnote regex filtering (~13%).
    `unicode_words()`'s full UAX#29 segmentation was the dominant cost
    within that.
  - Checked for a drop-in faster crate first (`finl_unicode`) — its
    Cargo features (`categories`, `grapheme_clusters`) show it doesn't
    implement word-boundary segmentation at all, so no substitute exists.
  - Empirically classified every ASCII punctuation character's
    join-two-words behavior against real `unicode_words()` output (only
    `' . : , ;` ever join, and only a single occurrence between the right
    adjacent-character classes — hyphens/em-dashes never join, so
    "co-authored" is 2 words but "don't" is 1). Wrote `ascii_word_count`
    to that spec, with `count_words` falling back to `unicode_words()` for
    any line containing a non-ASCII byte (rare in prose: 6 of 3,135 lines
    in the user's real book).
  - Validated with a differential test (`ascii_word_count_matches_unicode_words`,
    40 synthetic edge cases, and `..._over_sample_fixture` against
    `resource/sample.md`) asserting equality against `unicode_words()`
    directly, so it stays correct-by-definition if that crate ever changes.
    Also spot-checked against all 2,963 real paragraph lines in the user's
    book (111,418/111,418 words matching) before committing.
  - **Net result: ~8.06ms → ~3.13ms per run on the user's real book, a
    2.57x end-to-end speedup**, confirmed via interleaved cold-process A/B
    (not a single measurement) with byte-identical table output. The
    user's call: not worth it for flow/performance on this machine, but
    worth having for portability to slower runtime environments.

Still open (lower priority per user — not yet hit in real usage):

- **Real panic, not theoretical**: `fmt/heading.rs` truncates long headings
  with `&heading[..48]`, a byte-index slice. Any heading whose 50-byte
  window splits a multi-byte UTF-8 character (em dash, curly quote,
  accented letter — all normal in prose) crashes the whole run with
  "byte index is not a char boundary." Reproduced locally with a
  47-ASCII-char + em-dash heading; confirmed panic on real output. Needs a
  char-boundary-aware truncation (e.g. `unicode-segmentation` grapheme
  truncation, or scan back from the byte cutoff to a valid boundary).
- **Heading-out-of-order tree building** (`Document::new_document` /
  `last_document`): headings are always attached via `self.root.new_document(level)`
  (root-relative, not relative to the current node), and skipping levels
  (e.g. `#` straight to `###`) synthesizes headless placeholder documents
  as phantom parents. This is intentional per the code comments ("left as
  an exercise to the reader") and real manuscripts in the test fixture
  don't currently trigger it, but it's a sharp edge if heading levels ever
  get used non-sequentially.
- No test suite exists (`grep -rn '#\[test\]' src/` is empty). Given the
  panic above was only caught by manually crafting input, some unit
  coverage on `document.rs` (tree building) and `fmt/heading.rs`
  (truncation) would have caught it for free.

## Conventions observed

- Modules are thin and single-purpose (`cli`, `document`, `filter`, `fmt`,
  `log`, `error`); `fmt::heading` is a private submodule of `fmt`.
  Keep that shape — don't collapse things back into `main.rs`.
- Errors go through `thiserror` via a single `error::Error` enum
  (currently just wraps `io::Error`); `main.rs` prints and exits 1 rather
  than panicking, except where `document.rs`/`fmt/heading.rs` still panic
  on bad input (see above) — that's a deviation from the project's own
  error-handling convention, not a deliberate design choice.
- `tracing` is opt-in via `RUST_LOG`/`LOG` env var (see `log::init`); it's
  a no-op subscriber otherwise, so `tracing::debug!` calls in the hot path
  are effectively free and fine to leave in place.
- Release profile is tuned for a small fast binary (`lto = true`,
  `codegen-units = 1`, `panic = "abort"`) — consistent with the "don't
  break flow state" goal; keep new dependencies lean for the same reason.
  `ratatui` is added with `default-features = false, features = ["crossterm"]`
  rather than its default `all-widgets` feature set, for the same reason —
  only `Table`/`Paragraph` and a crossterm backend are actually used.
- **No `mod.rs` files, ever** — explicit user preference. A module with
  submodules is always `name.rs` + `name/*.rs` (2018-style paths), e.g.
  `fmt.rs` + `fmt/heading.rs`, `tui.rs` + `tui/{app,render,watch}.rs`,
  `progress.rs` + `progress/{history,chart}.rs`.
