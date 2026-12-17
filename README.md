# bioTriage-data

Literature snapshots of [bioTriage-Open](https://haonl-7.github.io/bioTriage/),
mirrored daily by `.github/workflows/sync.yml` from the public site repository
(`haonL-7/bioTriage`).

## Layout

```
channels/<channel>/papers.json       latest snapshot per channel (<= 60 papers)
evidence/news.json                    evidence-monitor snapshot
corpus/<domain>.json                  retrieval corpus built from the snapshots
snapshots/<YYYY-MM-DD>/<channel>.json daily copy, kept for history
```

Each paper carries `title`, `abstract`, `journal`, `doi`, `pub_date`, `source`,
`summary`, `significance` and `tags`. Grading follows MS1 / MS2 / MS3 on the site.

## Notes

- The workflow runs at 03:30 Beijing time (19:30 UTC), after the site build.
- Snapshots accumulate; prune or squash `snapshots/` if the repository grows.
- No secrets are required: the site repository is public and this workflow only
  writes to its own repository.
