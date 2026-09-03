# code-sommelier

Static analysis of a git repository, reported as a wine tasting card.

> **Work in progress.** The tool runs and is tested. It is not finished. The
> scoring model, the tasting material and the output are still changing, so
> numbers and wording will change between commits. See [Status](#status).

## Install

```bash
pipx install git+https://github.com/MithrilBytes/code-sommelier
```

Python 3.11 or newer. No runtime dependencies.

## Use

```bash
sommelier taste ./some-repo
```

`taste` is the only command. `PATH` defaults to the current directory.

| Flag | Effect |
|---|---|
| `--json` | full metrics and judgement as JSON |
| `--sober` | plain metrics table, no tasting notes |
| `--seed N` | override the seeded line selection |

Line selection is seeded on the repository name, so the same repository
produces the same card.

Exit code 0 for any completed tasting, including bare directories and
repositories with no commits. Exit code 1 if the path cannot be read.

## The card

```
CODE SOMMELIER                                   tasting no. 86

The label    todo-app. JavaScript, 3 files, 955 lines. It exists, which is the
             strongest thing that can be said for it so far. 1 secrets files,
             tracked, versioned, and backed up with admirable diligence to
             every clone that has ever been made. .env among them. 12 of the 20
             files here are vendored, which is 60 percent of the repository.
             The sommelier will pretend not to have seen that.
Vintage      2019 to 2019, 3 commits. The arithmetic is not flattering. 7.6
             years old. Age is not the same as improvement.
Nose         todo-app has no .gitignore of any kind, not even a copied one.
             Everything it has ever produced by accident is a candidate for the
             permanent record, and across 20 files the record has been keeping.
             37.7 markers per thousand lines. That is not a list of tasks, it
             is a diary. No README. The reader is expected to deduce 955 lines
             of intent from first principles.
Palate       3 files, 955 lines, nesting to depth 2. One file, src/legacy.js,
             contains 900 lines against an average of 318.3. Nobody decided
             this. It accumulated.
Structure    5 javascript dependencies, unlocked. Two people installing this on
             the same day will not get the same project.
Finish       The last word on the matter is fix login again. Nothing has been
             committed for 2,479 days. The last was 2019-11-03. This is not a
             project, it is a preserve. 33 percent of the history says fix, 1
             of 3 commits. At some point that stops being maintenance and
             starts being the shape of the thing.
Verdict      8 of 8 dimensions were measured. They give 60 points. Below
             average.
Pairing      Pairs with a second opinion, which the sommelier does not offer.
```

## What it measures

| Course | Metric |
|---|---|
| The label | languages, frameworks, file counts, committed sediment |
| Vintage | first and last commit dates, age, shallow clones |
| Nose | README, LICENSE and `.gitignore` presence and quality, TODO density, debug prints |
| Palate | file count, largest file, average length, maximum nesting depth, longest function |
| Structure | dependency counts per ecosystem, manifest against lockfile |
| Finish | commit count, fix ratio, longest silence, bus factor |

Indentation depth and function length are proxies for complexity, not
cyclomatic complexity. `--sober` prints them raw.

The file inventory comes from `git ls-files --cached --others
--exclude-standard`, so ignored build output is excluded and uncommitted work
is included. Vendored directories are pruned separately. The sediment course
uses a committed-only view instead. `--sober` and `--json` report which
inventory was used, and the card notes it when git was unavailable and the
counts came from a filesystem walk.

Missing input is reported as a finding rather than an error. A repository
lacking a README, a dependency manifest, a recognised language or a git history
still produces a card and exits 0.

## The score

One hundred point scale, six bands.

| Band | Meaning |
|---|---|
| 96 to 100 | Exemplary |
| 90 to 95 | Outstanding |
| 80 to 89 | Sound |
| 70 to 79 | Average |
| 60 to 69 | Below average |
| 50 to 59 | Unacceptable |
| no score | Refused, with a reason |

Below 90 the score is a deduction from defects. Reaching 90 additionally
requires passing every gate: tests present, README above a length floor,
licence present, `.gitignore` present, no committed secrets or operating system
cruft, a lockfile covering declared dependencies, complete history, more than
one author, and a commit cadence that is not dormant. Failing any gate caps the
score at 89.

The score covers eight dimensions: documentation, hygiene, testing, structure,
body, markers, history and authorship. A dimension whose inputs were not
measured is dropped from the denominator, which is printed beside the score.
Dropped dimensions also add to the deduction, and gates fail when their
evidence is absent. A shallow clone therefore scores at or below a full clone.

An analyzer that stopped at the time budget counts as not measured rather than
as measuring nothing.

A repository with no source files, or with fewer than half its source files
attributable to a language, is refused a score. The card prints the reason.

## Develop

```bash
python -m unittest discover -s tests -t .
mypy --strict sommelier tests
```

Tests use `unittest` from the standard library. CI runs both gates on Python
3.11, 3.12 and 3.13.

## Contributing

Tasting lines live in `sommelier/lines.py`. Each must:

- cite a metric, using only the facts its finding key provides in
  `judge.KEY_FACTS`
- survive `tests/test_style.py`, which rejects em-dashes, en-dashes, emoji,
  exclamation marks, and any template citing a number that was never measured

Every finding key needs at least three lines.

Thresholds live in the `BANDS` table in `judge.py`. Measurement code lives in
`collect.py` and contains no output text.

### Commit and pull request titles

Subject line only, no body or footer. Imperative, lower case, 50 characters or
fewer, one logical change. Allowed prefixes: `add`, `fix`, `rm`, `docs`,
`test`, `perf`.

```
add commit gap detection
fix vintage on shallow clones
rm unused nesting scanner
test em-dash ban
```

## Status

Everything above is implemented and tested. The following is not.

**Not built**

- Grammar-based line generation. Lines are drawn from a flat list, so about a
  fifth of the sentences printed across ten test repositories also appear on
  another repository's card.
- Per-detector precision figures, and the rule that a low-confidence detector
  may print a number but not prose.
- Calibration against a reference population. Scores order within a band by
  deduction only.
- The leaderboard.

**Known gaps**

- Eleven findings across the ten pinned test repositories are measured and
  judged but never printed, because a finding reserves every fact it might cite
  before the sentence is chosen.
- The attribution threshold for refusing a score is not calibrated.
- The dependency gate checks that a lockfile exists, not that it agrees with
  the manifest.
- Lines in `lines.py` are placeholder material pending a rewrite.

## Licence

MIT.
