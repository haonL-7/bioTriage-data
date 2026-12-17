# bioTriage-data

Daily snapshots of the literature published by
[bioTriage-Open](https://haonl-7.github.io/bioTriage/).

Mirrored by `.github/workflows/sync.yml`: it clones the site's `gh-pages` branch
(what visitors actually receive), copies the data files, keeps a dated copy under
`snapshots/<YYYY-MM-DD>/` and prunes anything older than 90 days.

## Layout

```
channels/<channel>/papers.json       latest snapshot per channel (<= 60 papers)
evidence/news.json                    evidence-monitor snapshot
corpus/<domain>.json                  retrieval corpus
snapshots/<YYYY-MM-DD>/<channel>.json daily copy, kept for 90 days
```

Each paper carries `title`, `abstract`, `journal`, `doi`, `pub_date`, `source`,
`summary`, `significance` and `tags`. Grading follows MS1 / MS2 / MS3 on the site.

## Notes

- The workflow runs at 19:30 UTC (03:30 Beijing), after the site build.
- No secrets are required: the site repository is public and this workflow only
  writes to its own repository.
