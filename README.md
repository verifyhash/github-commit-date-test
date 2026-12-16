# GitHub commit date test

**The 2005, 2015 and 2024 dates in this repository are deliberately false.**
Everything here was really created on 2026-12-16. This is a demonstration and
contains no research results.

## Result

| Shown by GitHub | Value | Set by |
|---|---|---|
| Commit dates | 2005, 2015, 2024 | the committer (false) |
| Release `created_at` | 2024-02-20T14:20:00Z | follows the false commit/tag date |
| Release `published_at` | 2026-12-16T15:54:13Z | GitHub |
| Repository `created_at` | 2026-12-16T15:54:06Z | GitHub |
| First push, activity log | 2026-12-16T15:54:12Z | GitHub |

GitHub's API answers, reduced to the relevant fields, are in `evidence/`.

## What this means

A git commit date, or a release's `created_at`, is not proof of when something
was released. VerifyHash does not accept either as proof of a release date, and
this applies to our own repositories too.

The times GitHub records itself were not changed by this test. They are better
evidence, but release files can normally be changed after publication, so
`published_at` alone does not prove what a release contained on that day.

## Repeat it yourself

    GIT_AUTHOR_DATE="2005-06-01T12:00:00+0000" \
    GIT_COMMITTER_DATE="2005-06-01T12:00:00+0000" \
    git commit -m "Test"
