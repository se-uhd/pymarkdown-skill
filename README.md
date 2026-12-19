# pymarkdown-skill

A vendored Python Markdown linter, packaged for sync into multiple
[Agent Skills](https://agentskills.io/home). Each consuming skill plugs
in its own schema check; the linter core, the vendored code of PyMarkdown,
and the licensing scaffolding are maintained here in one place.

## What it gives a skill

- `lint_markdown.py` wraps [PyMarkdown](https://github.com/jackdewinter/pymarkdown),
  vendored pure-Python under `_vendor/` so users do not have to `pip install`
  anything.
- The pre-pass catches findings PyMarkdown silently accepts: CRLF line
  endings, unclosed fenced code blocks, unclosed YAML frontmatter.
- `fix_markdown.py` runs PyMarkdown's auto-fix in place, then lints the
  file as `lint_markdown.py` does.
- `check_baseline.py` verifies that the skill's own `lint_markdown.yaml`
  still carries the baseline rules shipped here.
- `refresh_vendored_code.py` rebuilds `_vendor/` and `_vendor/NOTICE` from the
  upstream wheels. It honors `LICENSE_LABEL_OVERRIDES` for wheels that
  misdeclare their license and falls through to `bundled_licenses/`
  when a wheel ships no LICENSE file at all.

## How it ships

Skills do not depend on this repo at runtime. Instead, the canonical
files are copied into each skill's `scripts/` directory by `sync-linter.sh`:

```bash
sync/sync-linter.sh --target /path/to/skill/scripts/
```

The sync overwrites the paths on a list hardcoded in the script:
`lint_markdown.py`, `fix_markdown.py`, `refresh_vendored_code.py`,
`check_baseline.py`, `_vendor/`, and `bundled_licenses/`. Each skill owns
`check_schema.py`,
`lint_markdown.yaml`, and `tests/`, which are never on that list.
`sync/.syncignore` records them, and the script refuses to run if the
two sets ever overlap or if a `.syncignore` entry is nested inside a
synced directory. The target directory must contain a
`check_schema.py` for sync to run; that is the marker that says "this
is a skill".

A `.pymarkdown-skill-version` file (release version plus upstream HEAD
SHA, with a `-dirty` suffix when synced from an uncommitted tree) is
dropped at the target so drift against upstream is detectable.

## The customization seam

Each consuming skill provides one Python file next to the synced
linter: `scripts/check_schema.py`. The linter loads it at startup via
`importlib`; if missing, the linter runs without skill-specific checks.

```python
# scripts/check_schema.py, one per skill
SKILL_NAME = "ai-slop"   # shown in --help

def check_schema(text, path):
    # return list of (line_no, rule_id, message) tuples
    ...
```

Contract:

- `SKILL_NAME` is a string. Used only for the `--help` description line.
  Optional; if absent, `--help` reads "Lint a Markdown file via the
  vendored code of PyMarkdown." and "Fix a Markdown file via the
  vendored code of PyMarkdown."
- `check_schema(text, path)` takes the raw file body (a `str`, with
  CR/CRLF preserved) and a `pathlib.Path` for the file under lint, and
  returns a list of `(int, str, str)` tuples: line number (1-indexed),
  short rule id (kebab-case is the convention used by existing schemas),
  and a human-readable message. The linter merges these findings with
  its own pre-pass and PyMarkdown findings and sorts by line number.
- The `path` argument is unused by the current skill schemas but is
  passed so future schemas can read or cross-reference sibling files.

That is the entire extension surface. The synced `lint_markdown.py` and
`fix_markdown.py` are never patched by a skill.

## Repository layout

```text
src/
  lint_markdown.py            canonical linter; loads check_schema.py if present
  fix_markdown.py             applies the auto-fixes, then lints
  refresh_vendored_code.py    maintainer-only; rebuilds _vendor/ and NOTICE
  check_baseline.py           asserts a skill yaml carries the baseline
  lint_markdown.default.yaml  baseline PyMarkdown config (informational)
  vendor-requirements.txt     exact pins of the vendored packages
  _vendor/                    vendored code + NOTICE
  bundled_licenses/           LICENSE texts for wheels that ship none
sync/
  sync-linter.sh
  .syncignore
tests/
  run_smoke_suite.py          subprocess tests for the canonical CLI
```

## Refreshing the vendored code

Maintainer-only. End users never run this.

```bash
python3 src/refresh_vendored_code.py --requirements src/vendor-requirements.txt
python3 src/refresh_vendored_code.py --version pymarkdownlnt==0.9.40
```

The first command rebuilds the tree from the exact pins in
`src/vendor-requirements.txt`. The second installs the given PyMarkdown
release, or the latest one without `--version`, and resolves its
dependencies afresh. Either way the script creates a clean venv,
installs with `--no-binary :all:` and with optional C extensions turned
off, copies the resolved tree into `_vendor/`, replaces `pyjson5/` with
a stdlib shim (the CLI is always invoked with `--no-json5`), strips
`__pycache__`, asserts no compiled extensions landed, and regenerates
`_vendor/NOTICE` from each package's dist-info plus the manual entries
in `bundled_licenses/`. It then rewrites `src/vendor-requirements.txt`
with the versions it vendored. If any package yields no license text,
the script aborts before touching `_vendor/`.

Dependabot (`.github/dependabot.yml`) checks every week for new
releases of the pinned packages and of the workflow actions. A pull
request for the vendored packages changes only the pins, so the smoke
test that compares them with `_vendor/NOTICE` fails until the tree is
rebuilt with the first command on that branch. A new PyMarkdown release
can add rules that are on by default, so run the consuming skills'
documents through the rebuilt linter before syncing it into them. A new
rule that reports only source formatting, which renders the same, goes
into `WRAPPER_DISABLED_RULES` in `lint_markdown.py`, so the skills do
not have to change their configs.

## Testing

```bash
python3 tests/run_smoke_suite.py
```

The suite is subprocess-based: it shells out to `lint_markdown.py`,
`fix_markdown.py`, `check_baseline.py`, and `refresh_vendored_code.py` against temp-directory
fixtures. Each consuming skill covers its schema check in its own
test suite.

## License

First-party content is MIT-licensed. See [`LICENSE`](LICENSE).

Third-party software bundled under `src/_vendor/` is distributed
verbatim under its own licenses (currently MIT, BSD-3-Clause, and
PSF-2.0). [`src/_vendor/NOTICE`](src/_vendor/NOTICE) is the
authoritative per-package list, with attribution and full license
texts.
