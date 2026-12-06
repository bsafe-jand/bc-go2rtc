# Intent: sync upstream v1.10.0 into develop (keep the map-race fix)

## Problem

Production go2rtc (stock 1.9.14) crash-loops on `fatal error: concurrent map iteration and map
write` in `apiHandler` (28 of these plus one `concurrent map read and map write` in 6 h on
6 Dec 2026; 1,411 restarts). Upstream v1.10.0 (29 Nov) still iterates `app.Info` unlocked in
`apiHandler`; upstream PR 2444 closed unmerged, issue 2443 open.

## Change

- Per docs/FORK.md: branch `sync/upstream-v1.10.0` from `develop`, `git merge --no-ff v1.10.0`.
  Upstream has no equivalent fix, so the fork change stays.
- Proof: `go test -race` on `internal/api`, `internal/app`, `internal/streams` passes; the same
  tests on stock v1.10.0 handlers fail (data races, `concurrent map writes`).

## Out of scope

Image build and push, the registry, camera-stream-services PR 58 (digest update follows this).

## Pull request

Jan, 2026-12-06: push and open the PR into `develop`, then rally to `master` (fork has no deploy).
