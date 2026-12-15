# Changelog

## Unreleased


### ⚠ BREAKING CHANGES

* **ide:** the shared token `AXON_IDE_TOKEN` is removed. `/api/ide` now needs a user access key. An admin makes one key for each developer on the dashboard Users page. A call with the old token gets `401`.
* **auth:** a token on `/mcp` is checked on every call, also when OAuth is off. A token whose user is deleted or disabled, and an OAuth token with no user, is refused.
* **admin:** `POST /admin/usage/clear` and `POST /admin/usage/reset` are admin only.
* **db:** a migration adds the tables `user_api_keys` and `access_audit_events`. It must run before the server starts. The Docker image runs it; outside Docker `npm start` and `npm run start:http` now run `npm run db:migrate` first. Without it the server logs an error at start and `/api/ide` answers `503`.
* **mcp:** with `MCP_REQUIRE_AUTH` off (the default) a call with no token is read-only: it can use the read tools but no write tool. Give each client an access key, or set `MCP_ANONYMOUS_ROLE=user` to keep the old behaviour.
* **usage:** "Reset database" empties the usage tables only. A backup no longer holds `usage.db`, and a restore never writes it.


### Features

* **auth:** user access keys (`axk_...`): made by an admin for one user, stored as a sha256 hash, shown one time, with a readable prefix, an optional expiry, a last-used time and revoke. One key works on `/api/ide` and on `/mcp`
* **auth:** new role `readonly`: no commit on `/api/ide`, no write tools on `/mcp` (`executeAxonCode`, `commitAxonFunction`, `queryHaystack` and others), read only on the dashboard API
* **auth:** a user can be disabled; a disabled or deleted user loses the dashboard, the keys and the OAuth logins at once
* **auth:** access record: one row for each `/api/ide` call and each commit, with the user and the key prefix
* **dashboard:** Users page: access keys per user (create, copy once, list, revoke), Read-only role, Disable and Enable. Sessions page: an Access keys tab with all keys and the recent IDE and commit activity
* **ide:** IDE API under `/api/ide` (list projects, export functions, commit one function); see docs/api/IDE-API.md
* **ide:** `commitAxonFunction` takes an optional `expectedMod`; a stale write returns a conflict and commits nothing


### Bug Fixes

* **commit:** a commit without `doc` keeps the stored doc (it was cleared)
* **commit:** the function name is validated, and `$`, CR and tab in source are escaped in the Axon literal
* **commit:** the local copy (`func/<name>.axon`, `.trio`, sync metadata) is updated after a good commit
* **sync:** a first sync records `mod`, and a later sync sees a changed source also when the old copy holds no `mod`
* **sync:** a func whose name from the server is not a valid function name (for example a path) is skipped and counted as an error; it is never written to disk
* **ide:** `expectedMod` must carry a time zone; a date-time with no zone is refused (it was read as the local time of the server)

## [1.1.1](https://github.com/Project-SandStar/AxonMcpServer/compare/v1.2.1...v1.1.1) (2026-12-15)


### Features

* **admin:** add key routes, the disabled switch, the access record routes and a read-only guard ([ef9a53a](https://github.com/Project-SandStar/AxonMcpServer/commit/ef9a53acd254df7caacca38b1e85979a3a8fe045))
* **auth:** add the user key store, the access record, the shared bearer check and the MCP role rule ([644fc76](https://github.com/Project-SandStar/AxonMcpServer/commit/644fc76f4b45f352676a073e15e4fa41319c6fea))
* **auth:** add user_api_keys and access_audit_events tables ([856737c](https://github.com/Project-SandStar/AxonMcpServer/commit/856737cdb2b30ab60494c604d2fe15a0cf720bef))
* **auth:** identify MCP users per session and persist their project ([f49290f](https://github.com/Project-SandStar/AxonMcpServer/commit/f49290f08c3fd0f6fddaef9b008261bc25427cc6))
* **dashboard:** access keys on the Users page and the Sessions page ([02949e9](https://github.com/Project-SandStar/AxonMcpServer/commit/02949e94b9dc6cc705dd8858ab370f0fd3729608))
* **ide:** /api/ide routes; commitAxonFunction uses the shared commit ([06ac935](https://github.com/Project-SandStar/AxonMcpServer/commit/06ac9359fc141e59c770cb74694c6c8488f7d8ad))
* **ide:** check a user access key on /api/ide and /mcp, remove AXON_IDE_TOKEN ([ed2a8a3](https://github.com/Project-SandStar/AxonMcpServer/commit/ed2a8a30edda72b7019192615aabdc66c14c0911))
* **ide:** shared function commit with stale-write check; local copy reader ([b2f97c5](https://github.com/Project-SandStar/AxonMcpServer/commit/b2f97c55560e8b405525a96c0f5ddacf890fe05f))
* **plugin:** Claude Code plugin, installable from git and the Project Sandstar MCP marketplace ([ee8a2f4](https://github.com/Project-SandStar/AxonMcpServer/commit/ee8a2f46e88d932e214109adf539408556613d2f))
* **skyspark:** keep each client's project behind mcp-proxy and across restarts ([997acea](https://github.com/Project-SandStar/AxonMcpServer/commit/997acea6d3bab99091f40a2079e4750433e4b93b))
* **skyspark:** per-session project scope, pooled logins, reauthenticate tool ([742c43d](https://github.com/Project-SandStar/AxonMcpServer/commit/742c43dcc9bae2bfd91c7b3b6bbb57ab163542f4))
* **users:** add the readonly role, a disabled flag and lookup by id ([1b2163c](https://github.com/Project-SandStar/AxonMcpServer/commit/1b2163c0284a9ac4f0c27d051d0f16fb9bcac2f6))
* **workflows:** instance-level shared workflows in globalWorkflow/ ([d491cd7](https://github.com/Project-SandStar/AxonMcpServer/commit/d491cd76e5ef1d4979da37d5f3962fae365ae0b0))
* **workflows:** load per-project workflows from workflows/proj ([a02ba86](https://github.com/Project-SandStar/AxonMcpServer/commit/a02ba863f93f9a3ff842131694789399d554d3f2))
* **workflows:** saveProjectWorkflow tool; show project workflows on switch ([97c6d87](https://github.com/Project-SandStar/AxonMcpServer/commit/97c6d87d043d1ec4ace301e5c7ec252f6f7e4334))


### Bug Fixes

* **admin,ide:** last-admin check, escaped names, records for dropped calls ([04632c8](https://github.com/Project-SandStar/AxonMcpServer/commit/04632c8dd37c5630ca7b0e8780c3cab7ce2120a4))
* **auth:** a call with no token is read-only on /mcp by default ([7dcc15b](https://github.com/Project-SandStar/AxonMcpServer/commit/7dcc15b80c599babd8b4034e929830c1ce91246b))
* **auth:** log in again on 403, which SkySpark sends for a token from before a restart ([0326f26](https://github.com/Project-SandStar/AxonMcpServer/commit/0326f266a4be3ad40b7872e4156731935ee2e17e))
* **backup,usage:** restore and reset never touch the keys ([affb4ba](https://github.com/Project-SandStar/AxonMcpServer/commit/affb4badbce37f07da7fa9a8b44648c2a5d7f9b0))
* **config:** ignore *.example.json instances and coerce non-array projects ([065ae51](https://github.com/Project-SandStar/AxonMcpServer/commit/065ae5105b5fb814f00bca57d07c525190a6f30d))
* **dashboard:** rebuild so project workflow ids (with slashes) are ([8a32a1e](https://github.com/Project-SandStar/AxonMcpServer/commit/8a32a1e8dd150a71fc4fac36be2fc77257248859))
* **ide:** read the commit reply as a one-row grid; fewer store reads ([c77cf87](https://github.com/Project-SandStar/AxonMcpServer/commit/c77cf87511ebbc577a0d4d641885a1611cd85f17))
* **ide:** sync skips func names that are paths; expectedMod needs a time zone ([a0ac3ea](https://github.com/Project-SandStar/AxonMcpServer/commit/a0ac3ead1c4ed4d1bf6473ba2e8602e52a37f344))
* **keys,db:** a saved project per key; migration runs with npm start ([fd22b80](https://github.com/Project-SandStar/AxonMcpServer/commit/fd22b80657448279421515c67448b86558f8a297))
* **plugin:** rebuild dist with the fav-creation and bassgMilesight workflow skills ([4dfa048](https://github.com/Project-SandStar/AxonMcpServer/commit/4dfa048e18237018e58152f608577d4431834101))
* **skyspark:** honor queryHaystack select; per-session setBy; session wording ([7e01a81](https://github.com/Project-SandStar/AxonMcpServer/commit/7e01a818cf357947b4509efb80cbcf0baacec7c5))
* **skyspark:** quote queryHaystack CSV fields and write plain numbers ([d9ad541](https://github.com/Project-SandStar/AxonMcpServer/commit/d9ad5419a44a3b73b75c72f17cdfc5493dc8b6d6))


### Miscellaneous Chores

* release 1.0.0 ([c5b5e54](https://github.com/Project-SandStar/AxonMcpServer/commit/c5b5e54d680c3231b4df86069969d7931a530224))

## [1.2.1](https://github.com/Project-SandStar/AxonMcpServer/compare/v1.2.0...v1.2.1) (2026-10-27)


### Bug Fixes

* **dashboard:** rebuild so project workflow ids (with slashes) are URL-encoded; fixes "API error: Not Found" on /dashboard/workflows

## [1.2.0](https://github.com/Project-SandStar/AxonMcpServer/compare/v1.1.1...v1.2.0) (2026-10-25)


### Features

* **workflows:** instance-level shared workflows in globalWorkflow/ ([d491cd7](https://github.com/Project-SandStar/AxonMcpServer/commit/d491cd76e5ef1d4979da37d5f3962fae365ae0b0))
* **workflows:** load per-project workflows from workflows/proj ([a02ba86](https://github.com/Project-SandStar/AxonMcpServer/commit/a02ba863f93f9a3ff842131694789399d554d3f2))
* **workflows:** saveProjectWorkflow tool; show project workflows on switch ([97c6d87](https://github.com/Project-SandStar/AxonMcpServer/commit/97c6d87d043d1ec4ace301e5c7ec252f6f7e4334))


### Bug Fixes

* **plugin:** rebuild dist with the fav-creation and bassgMilesight workflow skills ([4dfa048](https://github.com/Project-SandStar/AxonMcpServer/commit/4dfa048e18237018e58152f608577d4431834101))

## [1.1.1](https://github.com/Project-SandStar/AxonMcpServer/compare/v1.1.0...v1.1.1) (2026-10-19)


### Features

* **plugin:** Claude Code plugin, installable from git and the Project Sandstar MCP marketplace ([ee8a2f4](https://github.com/Project-SandStar/AxonMcpServer/commit/ee8a2f46e88d932e214109adf539408556613d2f))

## [1.1.0](https://github.com/Project-SandStar/AxonMcpServer/compare/v1.0.0...v1.1.0) (2026-10-01)


### Features

* **auth:** identify MCP users per session and persist their project ([f49290f](https://github.com/Project-SandStar/AxonMcpServer/commit/f49290f08c3fd0f6fddaef9b008261bc25427cc6))
* **skyspark:** keep each client's project behind mcp-proxy and across restarts ([997acea](https://github.com/Project-SandStar/AxonMcpServer/commit/997acea6d3bab99091f40a2079e4750433e4b93b))
* **skyspark:** per-session project scope, pooled logins, reauthenticate tool ([742c43d](https://github.com/Project-SandStar/AxonMcpServer/commit/742c43dcc9bae2bfd91c7b3b6bbb57ab163542f4))


### Bug Fixes

* **auth:** log in again on 403, which SkySpark sends for a token from before a restart ([0326f26](https://github.com/Project-SandStar/AxonMcpServer/commit/0326f266a4be3ad40b7872e4156731935ee2e17e))
* **config:** ignore *.example.json instances and coerce non-array projects ([065ae51](https://github.com/Project-SandStar/AxonMcpServer/commit/065ae5105b5fb814f00bca57d07c525190a6f30d))
* **skyspark:** honor queryHaystack select; per-session setBy; session wording ([7e01a81](https://github.com/Project-SandStar/AxonMcpServer/commit/7e01a818cf357947b4509efb80cbcf0baacec7c5))
* **skyspark:** quote queryHaystack CSV fields and write plain numbers ([d9ad541](https://github.com/Project-SandStar/AxonMcpServer/commit/d9ad5419a44a3b73b75c72f17cdfc5493dc8b6d6))

## [1.0.0](https://github.com/Project-SandStar/AxonMcpServer/compare/v1.0.0...v1.0.0) (2026-06-08)


### Miscellaneous Chores

* release 1.0.0 ([c5b5e54](https://github.com/Project-SandStar/AxonMcpServer/commit/c5b5e54d680c3231b4df86069969d7931a530224))
