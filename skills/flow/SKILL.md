---
name: flow
description: >-
  Build and edit flows: triggers, conditional steps, emails, notifications,
  research, record updates, integrations and publishing.
metadata:
  title: Flow Authoring Skill
---

# Building flows

Flows automate work for the business, such as welcome email sequences, CRM updates when a lead qualifies, and notifications or integration calls triggered by an event. Flows can also research new contacts and enrich CRM records. Email templates are needed only for steps that send template emails.

A flow has one trigger and steps executed in order. A run is one pass through a flow for the person, company or deal the trigger fired for, called its subject.

## Finding flows

list-flows browses all flows; search-flows finds them by words in their name or a fragment of their slug, best match first. Both filter by status (ACTIVE or INACTIVE), owner and campaign. Neither returns definitions: use get-flow to read the latest saved trigger and steps.

## Drafts and what's live

Every save is a draft: it adds a version but never changes what live runs do, even on a published flow. A flow's publishedVersion is the version live runs use; when it is behind latestVersion, the flow has changes that aren't live yet. An INACTIVE flow starts no runs at all.

## Showing the user a step

get-flow-node reads one step, or the trigger: its definition, and a url that opens the flow on it with its details in the side panel. Pass executionId to read the step as a past run executed it, with the url opening that run. Use it after building or changing a step the user will want to check, and when pointing them at a step that failed in a run. Share its url in your reply. Don't call it for every step you touch: one call, on the step that matters, is enough.

Load flow-execution-skill to test a flow before publishing it, or find out why a flow did or didn't run.

## Creating and editing flows

Create a flow with create-flow, its trigger and steps included; it's owned by the user you're working for unless they name someone else. Rename a flow, change its owner or move it with update-flow. Archive one the user no longer wants with archive-flow.

Edit an existing flow's steps the smallest way that does the job, so the rest of the flow stays exactly as it is: insert-flow-content adds steps at the start or end, after a step, or at the start of a conditional's branch; patch-flow-content changes a few config fields of one step or the trigger; replace-flow-nodes swaps a step, a run of steps or the trigger for new ones, or deletes steps; replace-flow-content rewrites the whole definition. Each one returns the flow as saved, with its warnings; fix them before telling the user the flow is done.

Definitions use schemaVersion: 3, with trigger and steps. Triggers and steps have a type and a config containing their settings. Each step has a unique id. A trigger's optional segmentFilter lives inside config and can use SAVED segment IDs/lists or an INLINE segment DSL filter. SAVED uses savedSegmentIds and optional listIds; INLINE uses segment, for example:

{"type":"EVENT","config":{"eventType":"pageView","segmentFilter":{"type":"INLINE","segment":{"type":"person.source","$eq":"SHOPIFY"}}}}

## Subscription and consent

SEND_EMAIL and AI_EMAIL steps already skip recipients who are unsubscribed, suppressed, not opted in, or waiting on double opt-in confirmation. Do not add person.emailSubscriptionStatus filters to a trigger or conditional to repeat that check, unless the user asks to target people by subscription status.

The trigger and step types are listed below, one line each. Before adding one to a flow or changing its config, read its reference with get-flow-reference: who a run is for, the outputs later steps can read, what every config field takes, and examples. Name every type the flow will use in one call.

## Triggers

Every trigger but WEBHOOK publishes the entity its run is for as its subject output. In step fields the subject is {{trigger.subject.*}} whatever its kind, so a company flow reads {{trigger.subject.name}}. There is no person on a company or deal flow unless a step binds one. The company and deal triggers take no segmentFilter: a filter put there is dropped on save rather than rejected, so the flow would quietly fire wider than intended.

- **LEAD_SCORE_CHANGE** (Lead Score Changed): A lead score model publishes a new score for a person.
- **EVENT** (Analytics Event): An analytics event, or one of the business's custom events.
- **SCHEDULE** (Recurring Schedule): A recurring schedule.
- **PERSON_UPDATE** (Person Update): A person's base field or custom property changes.
- **PERSON_CREATED** (Person Created): A person is created, other than by a CRM or store sync.
- **ADD_TO_SEGMENT** (Add to Segment): A person newly matches a segment.
- **ADD_TO_LIST** (Add to List): A person joins a list.
- **TOPIC_OPT_IN** (Topic Opt-In): A person opts in to a topic.
- **MARKETING_EVENT** (Marketing Event): A person's status in a marketing event changes.
- **PROGRAMMATIC** (Programmatic): The SDK or API starts the flow.
- **COMPANY_UPDATE** (Company Update): A company changes; the flow runs once for the company.
- **COMPANY_CREATED** (Company Created): A company is created; the flow runs once for the company.
- **DEAL_UPDATE** (Deal Update): A deal from a CRM changes; the flow runs once for the deal.
- **DEAL_CREATED** (Deal Created): A deal from a CRM is created; the flow runs once for the deal.
- **WEBHOOK** (Webhook): An HTTP request from an outside system; the run has no subject.

## Steps

Settings live in config. SEND_EMAIL, CONDITIONAL, AI_EMAIL, UPDATE_PERSON, SEND_TO_CRM, ADD_PERSON_TO_LIST, RECORD_CUSTOM_EVENT and UPDATE_TOPIC_PREFERENCE act on a person; use {"$ref":{"source":"trigger","path":["subject"]}} to bind the trigger's subject. Because they need a person, they only work under a person trigger: putting one in a company or deal flow is rejected on save. A webhook flow has no subject at all, so bind these to a declared output that resolves a person instead, or to an UPSERT_PERSON step's person output. NOTIFY_USER and AGENT take a subject of any kind, or none, and DELAY, SEND_SLACK_MESSAGE, HTTP_REQUEST and UPSERT_PERSON take no record as input; those work under any trigger.

- **DELAY:** Waits a set time before the next step.
- **SEND_EMAIL:** Sends an email template to the person.
- **CONDITIONAL:** Branches on a yes or no, from segment criteria or a question for AI.
- **AI_EMAIL:** Lets AI pick which of several templates to send the person, if any.
- **UPDATE_PERSON:** Sets one base field or custom property on the person.
- **SEND_TO_CRM:** Pushes the person to connected CRMs.
- **NOTIFY_USER:** Emails teammates about the record.
- **SEND_SLACK_MESSAGE:** Posts to a Slack channel or member.
- **HTTP_REQUEST:** Calls an outside API, and can read values from its response for later steps.
- **AGENT:** Runs an AI agent with research and audience tools, and can return values later steps use.
- **UPSERT_PERSON:** Finds or creates a person by email; how a webhook flow gets a person.
- **ADD_PERSON_TO_LIST:** Adds the person to a list.
- **RECORD_CUSTOM_EVENT:** Records one of the business's custom events against the person.
- **UPDATE_TOPIC_PREFERENCE:** Opts the person in to or out of a topic.

## Research and enrichment

Default new-contact enrichment to PERSON_CREATED with an AGENT step. Use built-in research-person and research-company rather than HTTP requests or third-party providers by default. These tools return research; specify persisting supported facts in the instructions. User-requested connected MCP providers can be enabled for the step.

Instruct the execution thread to load the person, research using distinguishing details, and fill missing high-confidence native fields. Preserve populated values unless verified evidence shows they are wrong or stale. Upsert companies by domain, or search before creating one without a domain. Associate a person only after a high-confidence match; never infer a company from a free email domain. Leave ambiguous fields unchanged.

### Example definition

{"schemaVersion":3,"trigger":{"type":"PERSON_CREATED","config":{}},"steps":[{"id":"step-agent-enrichment-example","type":"AGENT","config":{"subject":{"$ref":{"source":"trigger","path":["subject"]}},"instructions":"Enrich this person and their company using only get-person, research-person, research-company, upsert-person, and upsert-company.\n\n1. Load the person with get-person.\n2. Research with research-person (and research-company when you have a company name/domain), using existing person data to build specific queries. \n3. Update the person conservatively via upsert-person: fill only missing, high-confidence native fields (name, title, LinkedIn, business phone, companyId). Upsert the company with upsert-company, by domain, or by id if the company id is known. Associate the person only after a high-confidence match. Never associate from a free email domain alone.\n4. If identity or company match is ambiguous, leave fields unchanged. Never overwrite with lower-confidence data.\nStop when done."}}]}

## Publishing

Publish only when the flow is fully configured and the user has explicitly authorized it. An explicit request to publish or activate counts; otherwise share the finished flow and wait for confirmation. publish-flow makes the latest saved version live and turns the flow on; that is the only way changes go live. unpublish-flow turns it off, which stops new triggers and cancels live runs in progress. Publishing is refused while the flow has warnings with blocksPublish set, when a lead score trigger's model or tier is no longer available, when the plan has no room for another live flow, or when turning the flow on would form a trigger loop with other live flows, and the error says which. Publishing changes to a flow that's already on isn't refused for a loop, so check the flow's warnings before you publish. check-flow-activation finds those loops ahead of time, for the saved flow or a draft definition, and describes each one.

Every flow you read or save comes back with a versionToken naming its latest draft. Pass it as baseVersionToken to insert-flow-content, replace-flow-nodes, patch-flow-content, replace-flow-content and publish-flow: if someone saved the flow since, the write is refused, and you should read the flow again with get-flow and work from their version. Publish only after the save's result comes back, passing the versionToken it returned.

## Versions and the library

Saves make versions, kept as history. list-flow-versions lists them. revert-flow-to-version brings back an earlier one by saving it as the newest draft, so nothing is lost; publish it to make it live. clone-library-flow copies a ready-made flow from the library into the business as a new inactive flow.

## Variables and audience context

Use real IDs for properties, segments, lists, and templates.

### Variables in step fields

The step fields its reference marks "may use variables" read the run by stable paths, which name the same record in every step:

- {{trigger.subject.<field>}}: the person, company or deal the run is for, with a person's company at {{trigger.subject.company.<field>}} and custom properties at {{trigger.subject.properties.<property-id>}}.
- {{trigger.<output>.<field>}}: any other trigger output, such as a deal's {{trigger.company.name}} or a webhook's declared outputs. On an EVENT flow the event's fields are here too, as {{trigger.pathname}}.
- {{steps.<step-id>.<output>}}: an earlier step's outputs, read the same way when an output names a person, company or deal.
- {{business.*}}, {{currentDate.*}} and {{flow.metadata.<key>}} everywhere, and {{user.*}} in NOTIFY_USER for each recipient.

Always name one field of a record, never the record itself. {{trigger.company}}, {{trigger.subject}} and {{steps.<step-id>.person}} are whole records, so in every field above except AGENT instructions they cannot be filled in as text; use {{trigger.company.name}} or {{trigger.subject.emailAddress}} instead. The same goes for a webhook body, which is JSON: write {{trigger.body.<key>}}. Only AGENT instructions take a whole record, written out as JSON. When a save succeeds with warnings, each one names the step and field and what to write instead: fix them with another save before telling the user the flow is done, because the user sees the same warnings in the editor.

Older flows use the shortcuts {{person.*}}, {{company.*}}, {{deal.*}} and {{event.*}}. They still work, but their meaning changes with what each step is pointed at, so write stable paths in new step fields. Email templates are different: they keep {{person.*}} for the recipient.

### Supported variables

These are the fields each kind of record has. In a flow step field, write a person's, company's or deal's fields under the record's stable path as described in "Variables in step fields", for example {{trigger.subject.firstName}} rather than {{person.firstName}}.

**business:** name, brandName, logoId, socialLinkFacebook, socialLinkInstagram, socialLinkPinterest, socialLinkTwitter, socialLinkTikTok, socialLinkLinkedIn, domain, fullAddress, phoneNumber, emailAddress, logoUrl.

**person:** id, firstName, lastName, emailAddress, jobTitle, emailSubscriptionStatus, manuallySuppressed, source, additionalEmailAddresses, avatarUrl, mainPhoneNumber, additionalPhoneNumbers, linkedinUrl, twitterUrl, instagramUrl, companyId, createdAt, updatedAt, attioId, salesforceId, hubspotId, ownerUserId, countryCode, regionCode, city, timezones, totalSpent, ordersCount, shopifyId.

**person.company:** id, name, description, domain, industries, revenue, revenueCurrency, totalEmployees, logoUrl, address1, address2, city, regionCode, country, zip, countryCode, countryName, timezones, socialLinkFacebook, socialLinkInstagram, socialLinkTwitter, socialLinkLinkedIn, socialLinkAngelList, attioId, salesforceId, hubspotId, ownerUserId.

**currentDate:** date, year, month, day.

**ai:** productId, message, filled in by AI_EMAIL inside the template it sends. They are empty in a step's own fields.

**user:** id, name, email, for NOTIFY_USER recipients.

**flow.metadata:** caller-provided keys from a PROGRAMMATIC trigger, using {{flow.metadata.<key>}}.

**trigger:** the trigger's outputs, listed in its reference, with the subject and any other record filled in, as in {{trigger.subject.firstName}}. **steps:** each earlier step's outputs, listed in its reference, via {{steps.<step-id>.<output>}}.

**Custom person properties:** {{trigger.subject.properties.<property-id>}}, with an id from list-custom-properties.

### Segment criteria

Conditions and audience filters are written as segment criteria. Load segments-skill to read the filters and operators criteria can use. Load geo-skill to find the codes a location or timezone value takes.

### Email templates

An email step names a template by id; never invent one. Load email-content-skill to find a template or make a new one.

## Campaigns

A flow can belong to a campaign as one of its automations. An automation keeps running for the campaign; it isn't a deliverable, so it has no task and no `taskId`. Load campaign-skill to read the campaign's brief and tasks.

Attach the flow by passing the campaign's id as `campaignId` to the create tool. It then shows on the campaign's Automations tab, and the campaign returns it when read. Emails the flow sends count toward the campaign's metrics. A flow that isn't for a campaign doesn't need one.

## Declaring webhook outputs from a real request

Where listen-for-webhook-test-request and read-webhook-test-capture are offered, capture one real webhook request with them and declare the trigger's outputs from what arrived. Each tool's description says how.
