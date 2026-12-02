# AGENTS.md

Project guidance for **Learning Computational Thinking with Scratch** — an
MkDocs Material intelligent textbook for elementary students (grades 3–5).

## Content generation

Before generating content for chapters, labs, lesson plans, quizzes, the FAQ, or
any other student-facing text, read
[`CONTENT-GENERATION-GUIDE.md`](CONTENT-GENERATION-GUIDE.md). It defines the
audience, the voice rules, and how to use the learning mascot.

The teacher's guide, instructor's guide, and other instructor-facing content do
**not** use the mascots described in `CONTENT-GENERATION-GUIDE.md`.

## Learning mascot

The mascot is **Cody the CoderDojo Turtle** — gender-neutral, referred to by name
or as *they/them*. The source of truth for Cody's appearance and voice is
[`docs/img/mascot/character-sheet.md`](docs/img/mascot/character-sheet.md).

The seven pose images are generated from code, not hand-drawn or AI-generated:

```bash
python3 scripts/generate-mascot.py /tmp/cody-svg
```

See the character sheet for the full rasterisation and cropping steps. Do not
edit the PNGs directly — change `scripts/generate-mascot.py` and regenerate, and
update the character sheet in the same commit.

## Building

This book builds with both MkDocs and [Zensical](https://github.com/zensical/zensical),
the Rust-based successor to MkDocs from the Material for MkDocs team. Zensical
is the one that actually deploys the live site.

```bash
mkdocs build --strict   # authoritative check: catches nav/link breaks
zensical build           # the faster builder, used for local iteration and CI
```

**Never start or kill `mkdocs serve` or `zensical serve`** — the author runs
whichever one in their own terminal so they can watch the console for rebuild
errors. If you run `mkdocs serve` anyway, `hooks/mkdocs_serve_warning.py`
prints a warning that relative `<iframe src>` MicroSim embeds won't render
correctly there; use `zensical serve` instead.

The site is published automatically by GitHub Actions
(`.github/workflows/docs.yml`) on every push to `master`, running
`zensical build --clean`. `mkdocs gh-deploy` is no longer used.
