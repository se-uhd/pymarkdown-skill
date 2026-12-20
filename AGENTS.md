# AGENTS.md

Maintainer guidance for pymarkdown-skill. The skills that consume the linter,
such as ai-slop-skill, copy it with `sync/sync-linter.sh`.

## Commits

- Run `python3 tests/run_smoke_suite.py` before every commit. The suite must
  pass.
- Commit messages follow the general writing rules of ai-slop-skill. Write the
  message to a file and run `scan_commit_message.py` from
  `plugins/ai-slop/scripts/` of ai-slop-skill on it in a command of its own.
  Judge each warning, and commit and tag in a later command. A warning does
  not stop a chained `git commit`.

## Releases

Ask the maintainer before the release commit, the tag, and the push.

1. Rename the heading `## Unreleased` of `CHANGELOG.md` to
   `## X.Y.Z - YYYY-MM-DD`, and set `VERSION` to `X.Y.Z`.
2. Commit the release with the subject `Release X.Y.Z`.
3. Tag the commit with a signed annotated tag:
   `git tag -m "Release X.Y.Z" vX.Y.Z`. Push `main` and the tag.
