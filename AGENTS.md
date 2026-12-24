# Publishing Literary Notes

Keep the collection index in publication order, newest first. Add each note to the author’s page in document date order. Assign the next unused collection number and keep it stable. Use TEMPLATE.md as a guide. Check the primary evidence, label any conjecture, and verify every link and translation. Whenever a PDF is present, keep its findings and corrections in sync with the web edition.

## Project identity

Use only **Literary Notes** for the byline, PDF author, Git author and Git committer. Leave both Git emails empty. Keep personal details, machine paths, private URLs, signatures and contact information out of all public files, metadata, commit messages, tags, release notes and discussions. Retain the names of historical subjects and bibliographic credits. Never put private terms in a tracked filter.

On every new checkout, apply these local settings before committing.

```sh
git config --local user.name 'Literary Notes'
git config --local user.email ''
git config --local user.useConfigOnly true
git config --local commit.gpgsign false
git config --local tag.gpgsign false
git config --local core.hooksPath .githooks
```

Commit with `TZ=UTC git commit`. Inspect both identities and the complete outgoing history, including earlier revisions, before pushing. Use the local Git workflow so the repository’s pre-push check runs. Avoid web edits, automatic signatures, and tools that supply a personal identity. The check requires Python 3 and Poppler for PDF inspection. It supplements manual review of names, image metadata, PDF properties, and embedded links. If a check fails, keep that revision local and resolve the issue before publishing.
