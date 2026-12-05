# The mobile API client is generated from the backend's OpenAPI spec

Decided on 2026-12-05 (gtfs-platform/mobile#6). Concerns `backend` and `mobile`.

## Decision

- The contract between `backend` and `mobile` is the OpenAPI spec that the backend produces from its code (springdoc, served at `/v3/api-docs`).
- `mobile` keeps a **snapshot** of that spec in its repository (`core/api/openapi/gtfs-api.json`, keys sorted) and generates its client from it at build time: Retrofit interfaces and kotlinx.serialization models, made by OpenAPI Generator. The generated code is never edited and never committed.
- An API change reaches the app in one pull request in `mobile`: the refreshed snapshot (`core/api/openapi/update.sh` against a running backend) together with the code that adapts to it.
- Nothing about the API is written by hand in `mobile`: no model, no path, no parameter name.

## Why

- One source of truth. A field renamed in the backend breaks the app's build when the snapshot is refreshed, not a user's screen later.
- A snapshot rather than a download at build time: the build is hermetic, CI needs no running backend, and a change of the API is a diff that can be reviewed.
- Generated at build time rather than committed: committed output drifts from its source and invites hand edits.
- The agent building a screen reads typed interfaces instead of guessing the JSON.

## Checked on the real spec

The client was generated from the spec of `backend` at `develop` b537cf5 and tested against responses recorded from the backend running with the Łódź feed, and against the running backend itself.

- Correct: paths, query parameters (dates, sort enums), response models, UTF-8, error status with the problem body.
- Small: three interfaces and five data classes, nothing else.
- Weak, and all of it comes from the spec, not from the generator: every response field is nullable because the spec marks nothing as required; operations are named after controller methods (`findAll`, `findAll1`); error responses are not described.

## What it asks of the backend

The quality of the client is the quality of the spec, so the spec is part of the API and is kept as carefully as the JSON itself.

- Make the spec say what the API guarantees (required fields, operation names, media types, errors): gtfs-platform/backend#11.
- Publish the spec as a file, so a change to the API shows as a diff in the backend's pull request and `mobile` no longer needs a running backend to refresh its snapshot: gtfs-platform/backend#12.

Until both are done the snapshot is refreshed by hand and goes stale silently; the app treats missing fields defensively.

## Rejected

- **Hand-written models and Retrofit interfaces:** they drift from the backend without anyone noticing, and an agent writes them from what it believes the JSON to be.
- **Fabrikt** as the generator: it produces no Retrofit client, and Retrofit is the app's network stack (`mobile/docs/decisions/stack-and-libraries.md`).
- **Downloading the spec at build time:** the build would need a running backend and would change without a commit.
- **A shared Kotlin library of models published by the backend:** the backend is Java, and it would tie the app's release to the backend's build.

## Not verified

- A spec with polymorphic types, file uploads or authentication: the API has none yet.
- OpenAPI Generator calls its OpenAPI 3.1 support beta; on this spec the output was correct.
