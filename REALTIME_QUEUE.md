# QuIntake live queue

A legal-aid receiver needs to see new submissions as they arrive. A page that only shows new applicants after a manual refresh is not an operational intake system.

This document defines the queue behavior for a production implementation. The `demo/` folder includes a local-only version so two browser tabs can show the idea in realtime. The demo uses browser storage and `BroadcastChannel`; it is not a production transport.

## What the receiver sees

The receiver’s queue should show, without a page refresh:

- a newly received intake;
- when it arrived;
- its current status;
- the organization’s configured routing signals;
- language or access needs;
- whether a human has acknowledged it;
- whether more information is needed;
- whether delivery failed or needs retry.

Do not show more personal information than the staff member is authorized to see. The queue is not the place to display an entire narrative or every document by default.

Recommended statuses:

`submitted → received → human_review → more_information → referred → acknowledged → accepted_for_screening → closed`

Also support:

`delivery_failed`, `expired`, `revoked`, `rejected_as_incompatible`, and `withdrawn`.

Each status needs a plain-language label, who may set it, a timestamp, a reason when appropriate, and the next action.

## Production transport

Use an authenticated server-to-client channel:

- **Server-sent events (SSE)** are a good default when the server mainly sends queue updates to staff.
- **WebSockets** are useful when staff actions and presence must also be pushed immediately.
- A short polling fallback is acceptable only when a real-time channel cannot be maintained; it must use a cursor or `updated_since` value and must not reload the page.

The browser should connect to a tenant-scoped endpoint such as:

`GET /api/organizations/{organizationId}/queue/stream`

or:

`wss://app.example.org/realtime/queue`

The server must authenticate the staff member before opening the stream and must filter every event by organization, role, queue, and matter authorization. Never rely on a queue ID sent by the browser as proof of access.

## Event contract

Send small, versioned events. Do not push full narratives or documents into a queue event.

Example:

```json
{
  "type": "intake.received",
  "version": "1",
  "eventId": "evt_01J...",
  "organizationId": "org_123",
  "intakeId": "intake_456",
  "status": "received",
  "receivedAt": "2026-12-12T17:00:00Z",
  "summary": {
    "area": "Housing",
    "jurisdiction": "New Jersey",
    "language": "English",
    "accessNeeds": ["Plain language"],
    "urgencyReviewRequired": true
  },
  "cursor": "queue_00000042"
}
```

Supported event types should include:

- `intake.received`;
- `intake.updated`;
- `intake.status_changed`;
- `intake.revoked`;
- `intake.expired`;
- `intake.delivery_failed`;
- `queue.policy_changed`.

Every event needs an idempotent `eventId` and an ordered or resumable cursor.

## Connection behavior

The staff client should:

1. open the stream after login;
2. display a visible Connected, Reconnecting, or Offline state;
3. keep the last cursor;
4. reconnect with exponential backoff;
5. request missed events from the last cursor;
6. deduplicate by `eventId`;
7. apply events in order;
8. show a non-blocking “new applicants” indicator if staff are reading an older queue view;
9. fall back to a cursor-based refresh when the stream cannot recover;
10. never silently claim realtime delivery while offline.

The server should send heartbeats, enforce connection limits, close streams after authorization changes, and record delivery failures without logging sensitive content.

## Staff actions

When a staff member opens or claims an intake, use a server-side command:

`POST /api/intakes/{intakeId}/claim`

The server must check authorization, write the audit event, update the status in one transaction, and publish `intake.status_changed`. If two staff members claim at once, one must receive a clear conflict response; neither should see a false success.

Use the same pattern for:

- acknowledge;
- request more information;
- assign to a queue or staff member;
- refer;
- accept for screening;
- close;
- revoke or mark withdrawn.

## Reliability rules

The queue must survive:

- duplicate delivery;
- out-of-order delivery;
- a browser tab closing during an action;
- a staff member losing network access;
- a server restart;
- a notification provider outage;
- a database transaction succeeding while event delivery is delayed.

Use an outbox or equivalent transactional event pattern: write the intake/status change and its pending event together, then publish from the outbox. Keep delivery retries idempotent. Rebuild a queue from the database if the realtime stream is unavailable.

## Privacy and audit rules

A queue update is sensitive client information. Therefore:

- authenticate before subscribing;
- scope the stream to the staff member’s organization and role;
- send only minimum routing data;
- do not include documents, full narratives, access tokens, or secrets;
- protect browser caches and screenshots;
- log access and staff actions;
- make revocation remove or mask data according to policy;
- define retention for queue events separately from matter records;
- test that one organization cannot subscribe to another organization’s stream.

## Acceptance tests

The feature is ready for a pilot only when these pass with synthetic data:

- A new intake appears in an authorized receiver’s queue without refreshing.
- A second tab sees the same update and does not create a duplicate row.
- An unauthorized staff member cannot subscribe or see the intake.
- A status change appears in every authorized view.
- A disconnected client shows Offline/Reconnecting and later catches up from its cursor.
- Duplicate and out-of-order events do not corrupt the queue.
- Claiming an intake concurrently produces one winner and one clear conflict.
- Revocation updates the queue and prevents unauthorized access to the packet.
- No full narrative, document, token, or secret appears in the queue event.
- Audit logs contain the subscription, view, claim, and status-change actions.


## Administrator metrics without PII

Do not calculate administrator metrics by sending the queue’s applicant-level records to the browser. Build a reporting projection or aggregate query on the server.

Safe examples:

- total submissions during a reporting period;
- counts by queue status;
- broad time-to-acknowledge buckets;
- delivery failure count;
- broad language/access demand with small groups suppressed;
- broad service-area counts with small groups suppressed.

Unsafe default exports include names, contact details, narratives, matter IDs, document names, exact locations, exact timestamps, rare categories, or staff activity that exposes a person’s situation. Use a minimum-group threshold, suppress small groups, and show the suppression count. Every export and print view must state its period, filters, generated time, organization, and that it contains no applicant-level information.

The dashboard should be a separate administrator permission. Seeing service health does not grant permission to open an applicant’s intake.
