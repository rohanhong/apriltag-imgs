# Agent Instructions

Shared instructions for every AI agent tool working in this repository. This
file is the single source of instructions; edit it, never an adapter file.

## Project

AprilTag-imgs (fork): an unofficial fork of
[AprilRobotics/apriltag-imgs](https://github.com/AprilRobotics/apriltag-imgs),
which holds pre-generated images of every AprilTag 3 tag family. The fork adds
agent instructions, documentation, and SVG archives of every tag; the tag
images and the upstream script are unchanged.

- `tag<Family>/`: one directory per tag family, each holding one PNG per tag
  (`tag<bits>_<hamming>_<id>.png`, 8 to 11 pixels wide), a `mosaic.png`, and an
  `alltags.ps` PostScript sheet. About 159,000 PNG files in total: never list
  these directories recursively or read them in full; count or sample them.
- `tag_to_svg.py`: converts one tag PNG into an SVG (Python 3 and Pillow).
- `scripts/tags_to_svg.py`: the fork's batch converter. It imports
  `tag_to_svg.py` and writes every tag of every family as an SVG, sized per
  cell (`--cell`, default 2mm, so a 10 x 10 tag is 20mm wide).
- `svg/<Family>.tar.gz`: tracked, reproducible archives of those SVGs
  (entries `<Family>/<name>.svg`), built at the default `--cell=2mm`, which
  the README size table documents. Regenerate them with the batch converter
  after any change to the tags or `tag_to_svg.py`; build other sizes into
  another `--out` directory. Rerunning with the same inputs, Python, and
  zlib build gives byte-identical archives; another zlib build (for example
  zlib-ng) may change the compressed bytes, not the SVGs.
- `svg/<Family>/`: the loose SVGs, git-ignored, about 159,000 files and
  1.4 GiB in total: same rule as the tag directories, never list or read them
  in full. They hold whatever the last run that wrote loose files produced
  (`--no-files` leaves them as they were); the script never deletes them.

## Commands

There is no build and no test suite.

- Convert a tag to SVG (needs `pip install Pillow`):
  `python3 tag_to_svg.py tagStandard52h13/tag52_13_00007.png tag52_13_00007.svg --size=20mm`
- Rebuild every tag into `svg/` (loose files and the tracked archives; about
  2.5 minutes, `--help` lists the options):
  `python3 scripts/tags_to_svg.py`
- Build another size outside the tracked archives:
  `python3 scripts/tags_to_svg.py --cell=5mm --out <dir>`
- Unpack one family's SVGs: `tar -xzf svg/tag36h11.tar.gz -C svg`
- Rescale a tag with ImageMagick:
  `convert <small_marker>.png -scale <percent>% <big_marker>.png`
- Check for non-ASCII text outside the README files:
  `LC_ALL=C git grep -nI '[^[:print:][:space:]]' -- . ':!README.md' ':!docs/i18n'`
  prints nothing.

## Conventions

- Commits and branching follow `.gitmessage` (see its `Workflow:` and
  `Adopted:` lines).
- The trunk is `master`, as upstream names it, on origin and locally. The
  skills and `.gitmessage` say `main`: read every `main` there as `master`,
  with the same rules (see the Trunk name note in `.gitmessage`). Never
  create a `main` branch.
- Use the `git-*` skills for git operations. `.gitmessage` is normative for
  the repository's commit and merge messages; the `git-commit` skill's
  `references/message-spec.md` is its detailed reading and defers to
  `.gitmessage` on any conflict.
- General skills (`git-*`, `repo-*`, `hf-*`, `py-env-setup`) are installed
  per user, not in this repository (see Layout).
- `README.md` is canonical English; each translation
  (`docs/i18n/README.<locale>.md`) changes in the same change set. The
  `repo-docs` skill owns the front-page documents (README, and when added
  CONTRIBUTING, CODE_OF_CONDUCT, SECURITY), their translations, the header
  images in `.github/assets/`, and the settings record `.github/settings.yml`.
  README files may use emoji and non-English text.
- `.github/settings.yml` records the GitHub "About" panel (description,
  website, topics). GitHub does not read it: change the file first, then
  apply it on GitHub by hand; a change made on GitHub is copied back into the
  file.

## Fork rules

This repository is a fork, so these rules protect the upstream license and
attribution. They override any skill step that conflicts with them.

- `LICENSE` is the upstream BSD-2-Clause text with the University of
  Michigan copyright notice. Keep it byte-identical: never replace it, never
  add or remove a holder, and never let `repo-docs` treat it as residue. Its
  first condition requires keeping the notice in every redistribution.
- The fork's own additions (agent instructions, docs, `scripts/`, and the
  `svg/` archives generated from the upstream images) are offered under the
  same BSD-2-Clause terms. Do not add another license file or notice without
  an explicit opt-in from the maintainer.
- Leave the upstream content as it is: the `tag<Family>/` directories and
  `tag_to_svg.py`. Changes to them belong upstream, which is in maintenance
  mode and accepts no new functionality.
- Never present the fork as the official project, and never imply that the
  University of Michigan, the APRIL Robotics Laboratory, or the upstream
  maintainers endorse it. Use no upstream logo or branding; link the upstream
  repository by name.
- Sync from upstream through the `upstream` remote: `git fetch upstream`
  (`git-fetch` and `git-pull` work only with `origin`), then invoke
  `git-merge` with source `upstream/master`.

## Layout

- `AGENTS.md` (this file): instructions. A tool that does not read it gets
  a thin adapter that imports it, never a copy: `CLAUDE.md` holds only the
  `@AGENTS.md` import, which is how this file reaches Claude Code.
- Skills: this repository ships none. General skills are installed per user,
  not here. A project-specific skill, if one is ever needed, goes in
  `.agents/skills/<name>/SKILL.md`; a tool that reads skills only from its
  own directory then gets a relative link, `.<tool>/skills -> ../.agents/skills`
  (the `repo-init` skill creates and repairs these links).
