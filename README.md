# mapdb-shattered

Map database for **GemStone IV Shattered (GSF)**. Deliberately a standalone
repo — not a fork of [elanthia-online/mapdb](https://github.com/elanthia-online/mapdb) —
so Shattered and Prime room data can never cross-contaminate through an
accidental PR target.

Seeded 2026-07-23 from a live Lich GSF map file (23,404 rooms).

## Layout

- `mapdb.json` — the full map in Lich format (StringProcs inline as `;e` strings)
- `gs/rooms/{id}/room.json` — one file per room, `{"room": {...}}` wrapper,
  exactly the format `cartographer.lic --submit` writes

## Workflow

Client side (on a Shattered character):

```
;cartographer --source Nisugi/mapdb-shattered
;cartographer --download
... map edits in memory ...
;cartographer --submit --rooms 123,456
```

With cartographer v1.7.0+ the `--source` override is also the default
`--submit` target, so submissions land here — never in a Prime mapdb fork.

Releases carry `mapdb.json` as an asset (legacy/inline-proc format; no
`stringprocs.tar.gz`). To cut a new release after merging room PRs,
regenerate `mapdb.json` from the merged `gs/rooms` tree and tag.
