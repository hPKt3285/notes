# Limiting a workflow with a paths filter

A workflow that starts on every push spends most of its runs on commits that touch nothing
it reads. `paths` narrows the trigger to the files the job actually uses:

    on:
      push:
        paths:
          - 'README.md'
          - 'scripts/**'
          - '.github/workflows/readme.yml'
      pull_request:
        paths:
          - 'README.md'
          - 'scripts/**'
          - '.github/workflows/readme.yml'

The same list has to be repeated under `pull_request`; a filter written only under `push`
leaves pull requests running on everything.

Two things that are easy to get wrong:

- **Quote the globs.** `*` at the start of an unquoted YAML value is read as an alias
  marker, so `paths: [*/**]` fails to parse instead of matching anything.
- **Required checks and paths filters do not mix.** A run that the filter skips is not
  reported at all, so a pull request waiting on that workflow as a required check sits
  with "Expected — Waiting for status to be reported" and never finishes. On a small
  repository where the workflow is not required, the filter is a free saving; on one where
  it is required, the workflow should run on everything and let a job decide internally.

The change is only visible by watching the Actions tab: commits that touch other files
produce no run, not a skipped one.
