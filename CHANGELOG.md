# Changelog

Published images are `kaiucsd/argus-feder:<version>`. A version listed here is a
**release**; `-rc` tags are internal development builds, are not published as
releases, and are not listed.

## A note on what came before 0.2.0

This file starts at 0.2.0 because that is as far back as the record goes. The
earlier versions were built before the build inputs were kept in this
repository, and much of what changed in them lived in a skills tree that was
not under version control — between 0.1.17 and 0.1.19 there is not a single
commit covering it. Rather than reconstruct those entries from image dates and
guesswork, they are listed below with their publication dates and nothing else.
An invented changelog is worse than an absent one.

---

## 0.2.2 — 2026-12-04

**`nproc` reports the CPUs you were allocated, not 1.**

Launching on JupyterHub with four CPUs, `nproc` answered `1`, so an ordinary
parallel script that sizes itself from it ran on a single core. The same pod on
minimal-jupyter answered `4`. The CPU request was always being honoured — only
`nproc` was wrong.

The cause was `ENV OMP_NUM_THREADS="1"`, set here to stop the numerical
libraries fanning out a thread per core inside every worker of a parallel
fetch. GNU `nproc` reads that variable and reports it, so pinning OpenMP
silently capped what the whole container believed it had. Measured in a 0.2.1
pod: `nproc` 1, `nproc --all` 80, affinity 4, and `OMP_NUM_THREADS= nproc` 4.

Of the thread variables only `OMP_NUM_THREADS` does this. `MKL_NUM_THREADS`,
`NUMEXPR_NUM_THREADS` and `OPENBLAS_NUM_THREADS` reach the same libraries and
leave `nproc` alone, so the pinning now goes through those and the intent is
unchanged.

The build asserts it three ways, one of them behavioural: the image is run with
`--cpuset-cpus=0-3` and asked `nproc`, which must answer 4. A grep could not
have caught this — the variable was set deliberately, and reading the
Dockerfile tells you nothing about what `nproc` does with it.

Not fixed here, and worth knowing if you size a worker pool: `os.cpu_count()`
still reports the node's CPU count rather than your allocation.
`len(os.sched_getaffinity(0))` is the call that returns what you were given.

## 0.2.1 — 2026-11-11

**The `%%ask` progress trail no longer sends you to the end of the notebook.**

0.2.0 said collapsing "no longer throws the view to the end of the notebook".
On one path it still did, and this is that path: a run long enough that
JupyterLab trims the output area and offers **Show More Outputs**. Clicking it
rendered the whole trail at once, and when the cell finished the viewport was
at the end of the notebook, with no cells in it.

The cause was the trail being one notebook output per tool call. JupyterLab
renders at most 50 of those and hides the rest behind that button; clicking it
grew the cell by thousands of pixels, and collapsing then took all of it away
in a single step — leaving the browser holding a scroll position past the end
of a document that had just become much shorter.

0.2.0 tried to put that right afterwards, with a script that measured where you
were looking and moved the scroll back once the trail folded. That script is
gone. What replaces it:

- the trail is one output, updated in place, so the 50-output limit is never
  reached and the Show More Outputs button cannot appear
- while the agent works, the trail is a panel of fixed height that scrolls on
  its own. Every tool call is still there to watch, and the cell stays the same
  size whether the run makes five calls or a hundred and sixty
- the fold now happens once the answer, its maps and the review verdict are all
  on screen, so the cell grows by the answer before it shrinks by the trail and
  your place in the notebook survives

The panel is 420 px tall; `SAGE_TRAIL_LIVE_HEIGHT = 700` in a cell changes
that, and `SAGE_FOLD_PROGRESS = False` turns the fold off altogether.

Also in this release:

- `%model --default` now restores the NRP endpoint and `NRP_API_KEY`, and not
  just the default model name. Switching to another provider with
  `%model --name nrp:<model> --url ... --api-key-env ...` repointed the `nrp`
  block itself, and `--default` then left it repointed while reporting success
  — so the cell said it was back on NRP while every request still went
  somewhere else.

---

## 0.2.0 — 2026-11-02

**The `%%ask` progress trail now folds away once the answer is rendered.**

Before this, a long agent run left its entire progress trail expanded above the
answer, so the thing the reader wanted was pushed off the screen by the record
of how it was reached. The trail is now collapsed once the answer appears, with
a control to reopen it.

Getting that right took most of the release, because folding content in a
notebook output fights the browser:

- the trail is hidden by attribute rather than by moving it into `<details>`,
  which was reflowing the output
- the fold control is shown only after the answer exists, not for the whole run
- collapsing no longer throws the view to the end of the notebook, and no
  longer moves the reader at all when they are looking somewhere else
- the scroll correction is no longer erased before the browser runs it
- the fold survives a notebook reopened in a new pod, where saved output is
  untrusted and no JavaScript runs
- the item count stays stable across repeated collapses
- the fold no longer folds seconds before the answer arrives

Also in this release:

- `%fdp_login` no longer prints a bare `True` under its own message
- the build script's rc cleanup no longer misses a tag when the other name in
  the pair had already been removed by hand, which was leaving a 7 GB image
  behind on a shared machine

## Earlier releases

Publication dates only; see the note above.

| Version | Published |
|---|---|
| 0.1.19 | 2026-10-29 |
| 0.1.18 | 2026-10-21 |
| 0.1.17 | 2026-10-06 |
| 0.1.16 | 2026-10-06 |
| 0.1.14 | 2026-09-29 |
| 0.1.13 | 2026-09-29 |
| 0.1.12 | 2026-09-25 |
| 0.1.11 | 2026-09-24 |
| 0.1.10 | 2026-09-22 |
| 0.1.9 | 2026-09-22 |
| 0.1.8 | 2026-09-21 |
| 0.1.7 | 2026-09-08 |
| 0.1.5 | 2026-08-16 |
| 0.1.4 | 2026-08-12 |
| 0.1.3 | 2026-08-09 |

---

## Keeping this file

A release sync prints the sequence that includes editing this file:

```
scripts/sync_feder_argus.sh --release=X.Y.Z
```

Add the new version at the top before committing, so the `vX.Y.Z` tag points at
a tree whose changelog already describes it. Entries say what changed for
someone using the image, not which files moved.
