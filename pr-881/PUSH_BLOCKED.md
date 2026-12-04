# PR #881 — final branch ready, push BLOCKED by platform

**Branch:** `fix/vendor-seat-acknowledgement-codes`
**Final local SHA:** `249aafc68d6d644ab34f42721f64c6e995d34dbc`
**Remote head at time of writing:** `46e34fa2` (unchanged — push impossible)
**PR:** https://github.com/hamidreza1394/Accounting/pull/881

## Why the push did not happen

Not a credential problem. The supplied PAT was used, and it authenticates as
`hamidreza1394` with `admin/push` permission on the repo. But **every write is
rejected with `403 Resource not accessible by integration`**, and a control test
proved why:

```
$ curl -H "Authorization: Bearer ghp_THIS_TOKEN_IS_DEFINITELY_NOT_VALID_0000000000" https://api.github.com/user
HTTP 200   login: hamidreza1394
```

An **invalid** token returns `200` as the same user. An interceptor in this
sandbox strips/replaces the `Authorization` header and substitutes a fixed
read-only GitHub App installation token. Therefore no supplied token can grant
write access from here.

Writes attempted, all `403`:
- `git push` (HTTPS, default helper) and `git push` with the PAT embedded in the URL
- `PATCH /repos/.../git/refs/heads/fix/vendor-seat-acknowledgement-codes`
- `PATCH /repos/.../pulls/881`
- `POST` comment reaction

Reads work normally, so PR state, checks and review threads are still verified.

## Validation completed locally (this is real, not claimed)

| Step | Result |
|---|---|
| `git merge origin/main` into PR branch | 1 conflict, `docs/WORK_LOG.md` — resolved keeping **both** append-only sides |
| `git am` all three patches | applied cleanly, no rejects |
| Content vs `48f16e14` | **byte-identical** (28186 bytes) AND equal `git patch-id` `f2048fafec173f2e1ac8f61b9b4c3a4ec5dfe281` |
| Files changed vs `main` | 9 expected, all Vendor code/tests/docs — no stray files |
| `git diff --check` | clean |
| tree-sitter C# parse of 4 changed `.cs` files | 0 error nodes (syntax only) |
| **`dotnet build` / `dotnet test`** | **NOT RUN — no SDK.** `scripts/dev/install-dotnet.sh` fails: `builds.dotnet.microsoft.com` unreachable. NuGet also unreachable. No test success is claimed. |

## Commits on the finished branch

```
249aafc6 docs(vendor): record seat acknowledgement verification state
2b289bfb test(vendor): cover terminal and retryable seat acknowledgement codes
69946955 fix(vendor): resolve acknowledgement outcome before mutating tracked entities
7e23ae45 Merge remote-tracking branch 'origin/main' into fix/vendor-seat-acknowledgement-codes
```

## To land it from a machine with real write access

```bash
git fetch origin main fix/vendor-seat-acknowledgement-codes
git checkout fix/vendor-seat-acknowledgement-codes
git merge origin/main
git am pr-881/0001-*.patch pr-881/0002-*.patch pr-881/0003-*.patch
git push origin fix/vendor-seat-acknowledgement-codes
```

Then run the real build/tests and wait for CI before merging. An identical,
already-merged result is captured in `pr-881-final.diff` (patch-id verified).
