# framemark registry mirror

A static copy of the public data of the [framemark](https://github.com/Yca18/framemark) trust
registry at <https://registry.framemark.io>: the transparency log (every entry and its latest
signed tree head) and the signed segment manifests, bucketed for private lookups.

It is served at **<https://mirror.framemark.io>** by GitHub Pages from the `gh-pages` branch,
and refreshed every hour by [`.github/workflows/mirror.yml`](.github/workflows/mirror.yml),
which runs `framemark mirror sync`.

**Health.** [`.github/workflows/health.yml`](.github/workflows/health.yml) checks every 10
minutes that the registry answers `/healthz` and that this mirror synced within the last 3
hours. A failed run emails the repo owner.

**What uses it.** The framemark CLI, SDK and browser extension read from the registry, and from
this mirror only when the registry doesn't answer (roadmap #26). Writes (registering, anchoring,
publishing) still need the registry.

**Why it needs no trust.** Everything here is verified by the reader exactly as it is when it
comes from the registry: the tree head against the log key pinned in the clients, every Merkle
proof, every manifest's signature. A tampered or stale copy can make a check fail or lag (by up
to an hour), but it can't make a forged video verify. The sync itself refuses a head that
isn't signed by the pinned key or isn't consistent with the copy already here.

**History.** Each change is a commit on `gh-pages`, so the branch is also a public archive of
the log over time.

To run your own mirror, see `framemark mirror sync --help`.
