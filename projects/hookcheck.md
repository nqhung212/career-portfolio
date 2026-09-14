# HookCheck

A webhook inspection tool for developers and QA engineers. Create a temporary inbox, send an event, and inspect the original request alongside PASS/FAIL checks for the HTTP method, headers, and JSON fields.

**Technology:** TypeScript · Node.js · Fastify · PostgreSQL · Nunjucks · JavaScript · Docker · Playwright

## Workflow

1. Create an inbox and save its management link.
2. Configure expectations and send a webhook to the capture endpoint.
3. Inspect the body, metadata, and individual check results.
4. Correct the sender and compare the new receipt with the original failure.

Changing expectations affects future requests. Earlier receipts keep the rules and results recorded when they arrived. History, deletion, expiry, and request/storage limits keep each inbox temporary and bounded.

## Engineering decisions

### Preserve what actually arrived

Webhook debugging requires the original bytes, including malformed JSON and binary content. A raw HTTP reproduction found that the initial parser path handled POST bodies but missed GET and HEAD bodies. A bounded stream reader on capture routes addressed that gap while management APIs retained normal JSON parsing.

The investigation exercised 140 method, content-type, and framing combinations, plus timeouts, disconnects, and parser isolation. This also exposed a separate deployment issue: an external tunnel could return a successful HEAD response while dropping its body. Local capture correctness and external delivery therefore remain separate checks.

### Keep access and persistence consistent

The capture endpoint permits sending events; a separate management capability permits inspection and deletion. PostgreSQL transactions keep stored receipts, rule results, and quota accounting together. Successful capture acknowledgements follow commit, and expiry is checked after acquiring locks. These choices address concurrent requests and failures during storage.

### Verify recovery with retained data

Local rollback rehearsals used two distinct application images against retained synthetic data, including failed migration and startup paths. Captures were compared byte-for-byte after rollback, another capture was written using the older runtime, and all receipts were checked again after forward recovery. An encrypted backup/restore rehearsal separately checked recovered data and invalid archives.

## Verification and current status

**Local MVP implemented; no public demo yet.**

The recorded 14 September 2026 hardening checkpoint (`dd8d4e1`) passed 26 automated tests with no skips using real PostgreSQL and Chromium, plus build, specification validation, raw HTTP probes, and local container/restore/rollback checks. These are dated development results, not production reliability metrics.

Public deployment still requires external transport verification, monitoring and alert delivery, off-host backups, and recovery checks. Real developer/QA sessions and product validation have not yet been completed.

[Back to portfolio](../README.md)