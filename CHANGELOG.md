# Changelog

This plugin carries its own semver, separate from any Graphon service release.

- **Major** — a breaking change: a removed skill, a renamed MCP tool the
  skills call, or a changed install contract.
- **Minor** — a new skill or a new capability.
- **Patch** — a fix to skill text, a manifest, or the hook, with no behavior
  change for a reader who already followed the skill.

## 4.16.0

- The search skill documents metadata facets: `get_facets` (and `graphon facets`)
  aggregates distinct values, matching object counts, and numeric or time min
  and max bounds across 1 to 20 listed metadata fields, and `search_objects`
  (and `graphon search --facet`) returns inline facets alongside ranked hits.


## 4.15.0

- The storage skill raises the object metadata limit from 256 KiB to 1 MiB
  (1,048,576 UTF-8 bytes). It first shipped as 4.8.0.


## 4.14.0

- The search, app search, and troubleshoot skills use `read_segments`,
  `POST /read-segments`, and `graphon read-segments`. They read
  `matchedSegments` and `segment` in place of `spans` and `span`. `read_spans`
  is deprecated and still works.


## 4.13.0

- The troubleshoot skill gives the correct cause and fix for
  `request_too_large`.

## 4.10.0

- The app search skill describes a `run.progress` event as `stage` and
  `label`. Research progress no longer has `step` and `totalSteps`. Show
  `label`, and do not branch on `stage`.

## 4.7.0

- `search_objects` and `graphon search` support `effort` (`low`, `medium`,
  `high`), `include: ["metadata"]`, and `metadataFields` projection, and
  default to including object metadata and highlights.
- `graphon ask` defaults to including highlights.
- Datasets expose ready `metadataFields` and support the `entertainment`
  category.

## 4.5.0

- The storage skill teaches typed UTF-8 JSON object metadata. Use
  `--metadata-json` on `graphon objects put` and `graphon objects sync`, or
  typed `metadata` on `write_object` and `replace_object`.
- The storage skill teaches in-place metadata updates with
  `graphon objects metadata patch`, `graphon objects metadata set`,
  `update_object_metadata`, and `replace_object_metadata`.

## 4.4.0

- The storage skills keep files that search must not return, such as site
  images, out of search with the tag `graphon:noindex=true`. The storage
  skill lists the new indexing state `excluded`, and the app-storage skill
  shows the SDK line. Tag keys that start with `graphon:` are reserved.

## 4.3.1

- The app-search recipes build each part of a `paths` entry that comes from
  app data with `pathText` (TypeScript) or `path_text` (Python), which puts a
  `\` before each `\` and `*`: an entry reads `\` as an escape and `*` as a
  prefix mark. If you copied `tenantPrefix` or `tenant_prefix` from 4.3.0,
  escape the org id the same way, and build a narrowed folder as the tenant
  entry plus the escaped folder name.

## 4.3.0

- The search skills scope a call with `paths`: an `include` and an `exclude`
  list of keys, folders (`reports/`), and key prefixes (`acme-*`), with `\*`
  for a literal `*`. They no longer name `keys` or `keyPrefix`, which still
  work. The app-search recipes scope each tenant with
  `paths: { include: ['orgs/<org id>/'] }`, and narrow a search with a folder
  under the tenant folder in its place.

## 4.2.4

- No change to skills, the manifest, or the hook.

## 4.2.2

- The `assets` folder README states what the folder holds.

## 4.2.1

- The plugin names Graphon's new domains: the MCP server at
  `https://api.graphon.ai/mcp`, the docs at `https://docs.graphon.ai`, the
  installer at `https://get.graphon.ai`, and S3 at
  `https://{workspaceId}.storage.graphon.sh`. The old names still work for
  now, so an installed plugin keeps working until it updates.

## 4.2.0

- The storage skill teaches the new empty job: `empty_bucket` returns a job
  at once, and `get_job` reports `progress` and the retained keys in
  `result.retained`. It teaches `delete_objects` for up to 1000 keys in one
  call, and the bucket recovery window: a deleted bucket stays restorable
  until `recoverableUntil`, `list_buckets` with `state=deleted` finds it,
  and `restore_bucket` brings it back.

## 4.1.1

- The troubleshooting skill covers the plan caps: `plan_limit_reached` for
  monthly queries and users, and `QuotaExceeded` for a write to a workspace
  whose storage is full. It drops `storage_quota_exceeded`, which Graphon no
  longer returns.

## 4.1.0

- The search skill teaches how to find a dataset that Graphon curates:
  `list_datasets` and `get_dataset`, `graphon datasets list` and
  `graphon datasets get`, and `GET /datasets`. It explains `access.state`.
- The entry skill names datasets, so a question about a dataset loads the
  search skill.
- The troubleshooting skill covers `dataset_access_required`, a `not_found`
  dataset id, `temporarily_unavailable`, and the errors that `read_spans`
  puts on one span: `not_found`, `invalid_span`, and `content_unavailable`.

## 4.0.0

- The query tools (`search_objects`, `answer_question`, `read_spans`, and
  `start_research`) take `target` in place of `bucket`, and their HTTP routes
  take `target` in place of `bucketId`. The tools take a bucket name, a bucket
  id, or a dataset id. The routes take a bucket id or a dataset id. The search
  skills teach `target`.

## 3.0.0

- `read_spans` replaces `read_span`, and `graphon read-spans` replaces
  `graphon read-span`. The search skill teaches them. One call reads up to 50
  spans and returns one result for each span, in order.
- `read_spans` takes `include` in place of `representation`: `text` (the
  default), `raw`, and `object`. A span that cannot be read has an `error` on
  its own result. An image comes back as image content, audio as audio
  content, and other files as embedded resources.
- Pages count from 1, so page 1 is the first page. The search skills say so.
- `search_objects` and `POST /search` take `resultType` in place of
  `resultUnit`, and `graphon search` takes `--result-type` in place of
  `--unit`.

## 2.4.0

- Search modes are `hybrid` (the default) and `keyword`. The search skills
  teach `--mode keyword` for exact words, and no longer teach `fast` or
  `standard`.
- The app search skill teaches that Answer waits for the answer and returns 200. It no longer teaches `waitSeconds` or a 202.
- Answer stores nothing. `answer_question` and `POST /answer` return no `id`
  and no `expiresAt`, and there is no answer to read again. `get_research`
  and `graphon research get` read research runs only, and a run has no
  `mode` field. The search skills teach this.
- The search skills give the Answer limit: an answer or an error within
  about 2 minutes.
- The app search skill teaches that a source whose object version is gone has
  `versionId` and `span` null, and shows its key with no link.

## 2.3.0

- Search results and answer sources hold spans instead of locations with a
  snippet. A span names `pages`, `chars`, `seconds`, or the whole `file`, and
  holds no text.
- The search skill teaches `read_span` and `graphon read-span`, which return
  the content of one span.
- `read_span` takes `representation`. Agents send `representation: "text"` to
  read words: the text of a document, or the speech of a recording. `next` is
  the input of the next read, with the same representation.

## 2.2.0

- Research takes no mode. The search skills no longer teach `ultra`,
  `recall`, a research `mode` field, or `graphon research start --mode`. The
  API returns 400 `invalid_request` for a research request that sends `mode`.
- A question that asks for every match still goes to `start_research`, not
  `answer_question`.

## 2.1.1

- The search skill now says that pages count from 0, so page 0 is the first
  page.

## 2.1.0

- `create_bucket` and `graphon buckets create` take a name alone. A call that
  omits provider, location, or indexing gets gcp, the US multi-region, and
  indexing enabled. All three stay fixed after creation.
- `graphon-storage` has a "Create a bucket" section. It tells the agent to
  report the provider and the location, and to name the choice the user has.
  The agent asks first only when the user named a region, a country, a
  compliance rule, or a cloud.
- `graphon buckets locations` lists every provider and location.
- Every Graphon Storage error carries a request id, and the CLI prints it at
  the end of the error message. `graphon-troubleshoot` says so.

## 2.0.1

- `get_run` is `get_research` again, and the run routes keep their
  `/research` paths. A run id starts with `rsc`, as it did before. The rename
  that 2.0.0 announced is withdrawn: nothing else in that release changes.
- A run id issued while 2.0.0 was out starts with `qry` and no longer reads.
  Start the run again.

## 2.0.0

- `get_research` reads a run of any mode. Every question answers as a query
  run, so `answer_question` and `start_research` both produce a run that
  `get_research` reads until it expires.
- A finished run stays readable until its `expiresAt`, not one hour: one
  day for an answer, seven days for research.
- `result_too_large` now carries `retryWith`: the call that returns a smaller
  result. For a run it names `get_research` with the cited sources only.
- `search_objects`, `answer_question`, and `start_research` take `keys` and
  `keyPrefix`, so a question can be scoped to some objects of a bucket
  instead of naming a file inside the question text.
- A slow tool now reports progress while it works, so a client no longer
  drops the call before the answer arrives.

## 1.3.1

- The search skill now says which research mode answers a question that asks
  for every match. A question that starts with "find all", "list every", or
  one of the other openings wants `recall`.

## 1.3.0

- When more than one Graphon server is signed in, an agent now asks which one
  to use before its first write. A single signed-in server behaves as before.

## 1.2.1

- The README says that the CLI searches a bucket, answers a question from it,
  holds a chat, and runs research. It named only files, folders, and keys
  before. No skill changed, so an agent behaves as it did in 1.2.0.

## 1.2.0

- Two new skills for retrieval: `graphon-search` runs search, answers, chat
  turns, and research over a bucket. `graphon-app-search` writes a search
  endpoint, an answer endpoint with citations, a chat loop, and a research
  stream into the user's app.
- The `graphon` skill routes to both, and keeps one short table of the three
  operations.
- The skills name the new CLI commands `graphon search`, `graphon ask`,
  `graphon chat`, `graphon research start`, and `graphon research get`.
- `graphon-troubleshoot` covers a research run that expired, and the indexing
  message that the new commands print.

## 1.1.0

- `graphon-migrate` copies from S3, R2, GCS, and MinIO with
  `graphon objects sync --from`. It no longer needs rclone or a second API
  key. The source keys come from `AWS_ACCESS_KEY_ID` and
  `AWS_SECRET_ACCESS_KEY`.
- `graphon-migrate` copies Azure Blob Storage to a local folder first, then
  syncs the folder.
- The check after a copy is a second dry run that must report nothing left to
  upload.

## 1.0.0

First release.

- Six skills: `graphon`, `graphon-setup`, `graphon-storage`,
  `graphon-app-storage`, `graphon-migrate`, `graphon-troubleshoot`.
- The Graphon MCP server, registered from `.mcp.json`.
- A session start hook that installs the Graphon CLI when it is missing, and
  adds it to the session PATH.
