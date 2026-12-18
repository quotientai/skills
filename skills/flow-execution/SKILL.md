---
name: flow-execution
description: >-
  Test and debug flows. Reads runs, failed steps, webhook requests, why a flow
  didn't run, and analytics.
metadata:
  title: Flow Execution Skill
---

# Flow runs and testing

A flow has one trigger and steps executed in order. A run is one pass through a flow for the person, company or deal the trigger fired for, called its subject.

## Finding flows

list-flows browses all flows; search-flows finds them by words in their name or a fragment of their slug, best match first. Both filter by status (ACTIVE or INACTIVE), owner and campaign. Neither returns definitions: use get-flow to read the latest saved trigger and steps.

## Drafts and what's live

Every save is a draft: it adds a version but never changes what live runs do, even on a published flow. A flow's publishedVersion is the version live runs use; when it is behind latestVersion, the flow has changes that aren't live yet. An INACTIVE flow starts no runs at all.

## Showing the user a step

get-flow-node reads one step, or the trigger: its definition, and a url that opens the flow on it with its details in the side panel. Pass executionId to read the step as a past run executed it, with the url opening that run. Use it after building or changing a step the user will want to check, and when pointing them at a step that failed in a run. Share its url in your reply. Don't call it for every step you touch: one call, on the step that matters, is enough.

Load flow-skill to change a flow, once you know what to fix, or to publish it.

## Debugging runs

list-flow-executions browses a flow's runs newest first; follow nextCursor for older ones. It returns live runs unless you pass mode TEST, which returns test runs instead. get-flow-execution reads one run, with its trigger values and metadata. list-flow-step-executions takes a run's id in executionIds for that run's steps, or a step's id in stepIds for every run of one step across the flow; get-flow-step-execution reads what a step produced.

Both lists take errorContains, which matches text in a stop reason. A stop reason says why something stopped, not only how it failed: never report a cancelled run as a failure.

get-flow returns a flow's current definition, but a run executed the version in its flowVersionId. A stepId missing from the current definition means the flow was edited after that run.

Once you've found the step that explains a run, link the user to it with get-flow-node, passing the run's id as executionId.

## When a flow didn't run

list-flow-trigger-skips explains why a flow did not run: when a flow has no runs, use it to tell a trigger that fired and declined from one that never fired, and treat its counts as lower bounds. Check first that the flow is ACTIVE, and that the change the user expects is in its publishedVersion rather than only in a draft.

## Webhook deliveries

list-webhook-deliveries is the delivery history: every request the endpoint received and what was decided about it, newest first. Start there for "my provider is sending and nothing happens". The outcome and reason are the whole diagnostic: a bad signature, a filtered event and an unpublished flow each leave a row, where the sender only ever saw an HTTP status. Then get-webhook-delivery for the runs one delivery actually started.

A delivery keeps no request body or headers: its outcome, reason and detail are the whole record, and detail never echoes a payload value. A run the request started does keep its body, headers and query, with credentials already stripped, in the run's trigger values from get-flow-execution. The endpoint is public and receives personal data, so show a payload only when the user asks for it.

An empty history does not mean nothing was sent. A request leaves no row at all when its webhook id resolves to nothing (an invented id, or one retired by a rotation) or, during a flood, once the first request over the rate limit has been recorded. So counts under-report under load, and a provider still posting to a rotated-away URL leaves no trace here at all. When the history is empty, have the user confirm the URL in their provider matches the current one rather than concluding their provider is silent. A new URL does not fix a webhook that isn't firing.

## What runs, skips and deliveries record

The run tools return these values as stored. A step's or trigger's own error and skip codes, and what each of its config fields means, are in its reference from get-flow-reference.

### Run statuses

- **RUNNING**: still going; a step may be waiting, like a DELAY or an AGENT step
- **COMPLETED**: it reached the end
- **FAILED**: a step, or the engine itself, failed; the outcome says which
- **CANCELLED**: something stopped it from outside, and the outcome says what; with an endedByStep outcome, a step ended it instead (see ENDED). Not a failure
- **ENDED**: a step ended it on purpose, like an UPSERT_PERSON step with no usable email or a person who was erased, or the trigger's record was gone when the run started. Stored as CANCELLED with an endedByStep outcome until ENDED can be written. Not a failure

A run's outcome says how it finished, by kind:

- **completed**: it reached the end
- **stepFailed**: a step failed; the outcome names the step, its error code and whether the failure was retriable
- **endedByStep**: a step ended the run on purpose, and says why
- **cancelled**: it was stopped, and the outcome says by what
- **engineFailed**: the engine failed around a step rather than in it; the outcome carries the message

A cancelled outcome also says what stopped the run:

- **user**: a teammate stopped the run
- **flowArchived**: the flow was archived
- **flowDeactivated**: the flow was turned off
- **system**: Quotient stopped a run it could not resume, like one with no pinned version

### Step statuses

- **PENDING**: parked, waiting to resume: a DELAY waiting out its time, or an AGENT step working
- **RUNNING**: running now
- **COMPLETED**: finished; its outputs are what later steps read
- **FAILED**: it failed; its error says why
- **CANCELLED**: the run was stopped while this step was pending or running
- **ENDED**: this step ended the run on purpose

### Step errors

A failed step's error has a code, a message written for a person, and whether it was retriable. A retriable failure looked temporary, like a service that was down, so running it again later may work. A failure that wasn't retriable fails the same way every time, so the flow or the data has to change. Its source says where it failed:

- **handler**: the step's own work failed
- **engine**: the engine failed around the step: resolving its inputs or person, or checking its outputs
- **external**: a parked step was failed from outside, like an AGENT step's thread failing

Every step can fail with these codes. A step's own codes are in its reference.

- **UNKNOWN**: nothing anticipated this failure. The only shared code that is retriable
- **BIND_FAILED**: an input's $ref or template could not be resolved, often because an earlier step's output was missing
- **OUTPUT_INVALID**: the step produced outputs that don't match its contract
- **FEATURE_DISABLED**: the step needs a feature the business doesn't have. Only older runs have it
- **SUBJECT_MISSING**: the step needs a person who isn't there, usually because the person was deleted after the run started. Its reason says which
- **SIMULATED_CHANGE_REFUSED**: test runs only: a change an earlier step simulated can no longer be made

### Trigger skips

A skip records why a trigger fired and the flow did not run. Its kind says whether that is a problem:

- **noMatch**: the trigger fired and this flow correctly did not apply. Routine, not a problem
- **error**: the flow was meant to run and could not. Worth fixing

Its scope says how it was counted:

- **subject**: one row per person or record it happened to
- **flow**: one row for the whole flow, because the reason is the same for everyone

Every trigger can skip with these codes. A trigger's own codes are in its reference.

- **CONFIG_INVALID**: the flow's saved trigger config no longer parses, so nothing could be checked
- **TRIGGER_TYPE_MISMATCH**: the SDK or API started a flow whose trigger is a different type: the caller named the wrong flow
- **SUBJECT_NOT_FOUND**: the record the event named no longer exists
- **SEGMENT_REJECTED**: the person is not in the trigger's segmentFilter
- **ALREADY_RUNNING**: the flow is already running for this person, and runs don't stack
- **DUPLICATE_EVENT**: a run for this event already exists, usually from a retry
- **TRIGGER_VALUES_INVALID**: the trigger matched, but the values the run would start from could not be built
- **FLOW_INACTIVE**: the flow was turned off between the event arriving and the run starting
- **UNKNOWN**: nothing anticipated this

### Webhook deliveries

Each delivery has an outcome:

- **TRIGGERED**: the request started the flow
- **SKIPPED**: the request was valid and correctly started nothing
- **FAILED**: the request was refused; the sender or the trigger needs fixing

Why a request was skipped:

- **FILTERED**: a filter excluded it
- **DUPLICATE**: its idempotency value was seen before
- **RATE_LIMITED**: over the rate limit. Only the first request over the limit is recorded
- **NO_CONSUMER**: the flow is not published
- **UNRESOLVED_REFERENCE**: a required reference matched no existing record, like an email nobody in the audience has

Why a request failed:

- **INVALID_SIGNATURE**: the request's credential didn't match the trigger's auth, usually a wrong or rotated secret
- **MALFORMED_REQUEST**: the body was not valid JSON, or was nested too deeply
- **REQUEST_TOO_LARGE**: the body was too large
- **OUTPUT_CONTRACT_VIOLATION**: the request didn't match the trigger's declared outputs, like a required property it didn't carry

## Analytics

For how a flow is doing, get-flow-execution-summary counts its runs by stored status: total, completed, failed and cancelled, with the completion rate. A run a step ended on purpose is still stored CANCELLED, so the cancelled count includes ended runs; to tell them apart, list the cancelled runs and read each outcome. get-all-step-analytics counts each step's live runs, keyed by step id, but only for these step types:

- **CONDITIONAL**: how many runs took each branch, as counts and percentages
- **SEND_EMAIL**: emails sent and delivered, opens and clicks, with the delivery, open and click rates
- **AI_EMAIL**: runs that sent an email and runs that haven't, which includes runs still going, and how often each template was picked
- **DELAY**: runs and an average wait, taken over every run, so it reads low while some are still waiting
- **UPDATE_PERSON**: runs, completed runs and a failure count that is every run not completed, including ones still going or cancelled, and the success rate

It leaves every other step out. To count another step's runs, list them with list-flow-step-executions by its stepIds and statuses, and read the total count.

## Testing

Before relying on an HTTP_REQUEST step, send its request once with test-http-request-step; {{variables}} are sent as written. Where start-flow-test and rerun-flow-test are offered, they test a saved flow without publishing it. Each tool's description says how.

Before you start or re-run a test, read the flow with get-flow for its versionToken, and look up the real id of the person or record to test with. Never send a placeholder or a guessed id: the test is refused, or runs on the wrong record.
