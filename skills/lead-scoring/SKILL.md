---
name: lead-scoring
description: >-
  Build a lead scoring model in Quotient that ranks people by how well they fit
  and how engaged they are, sort them into tiers like Hot, Warm and Cold, and
  sync the scores to the user's CRM so sales calls the best leads first. Use
  when the user wants lead scoring, asks which leads are sales-ready, or wants
  scores in HubSpot, Salesforce or Attio.
metadata:
  title: Build a Lead Scoring Model
  category: lead-nurture
  audience: marketer
  recommended-agents: 'quotient, claude-cowork, claude-code, chatgpt-work'
  recommended-tools: 'quotient, hubspot, salesforce, attio'
  tags: 'lead-scoring, crm, sales'
  source: 'https://www.getquotient.ai/skills/lead-scoring.md'
---

# Build a Lead Scoring Model

## Goal

Lead scoring helps a go-to-market team spend its time on the most promising
people. Quotient gives every person a score from rules you set: points for who
they are (their fit) and for what they've done (their engagement). The scores
sort people into tiers, and the scores and tiers sync to the CRM, where sales
works a list from the highest score down. That list is often called the lead
pool.

When you're done:

- The user has a lead scoring model in Quotient that they agree ranks the right
  people at the top.
- The model has tiers, such as Hot, Warm and Cold.
- The score and tier sync to the user's CRM, and sales has a list there sorted
  by score.
- Optionally, the team gets a Slack message when someone becomes Hot.

Read the lead scoring docs before you start, so you know how rules, tiers and
refreshes work: https://www.getquotient.ai/docs/audience/lead-scoring.md

## Prerequisites

Check each of these before building anything, and stop at the first that fails.
A model built on missing data gives every person nearly the same score, which is
worse than no model because sales will trust it.

### Must have

1. **The Quotient MCP server is connected.** Call `whoami` to check, and to see
   which business you're working in.
2. **Website tracking.** Call `check-website-tracking`. Page views tell you who
   is active, and custom events (demo requests, pricing page visits, signups)
   tell you who is warm. If the pixel isn't installed, or the site has no custom
   events, stop and suggest the user set it up first with the
   [instrument-my-site skill](https://www.getquotient.ai/skills/instrument-my-site.md).
3. **People to score.** Call `list-people` and `list-companies`. If the account
   has no people, or only a handful, stop: there's nothing to rank yet. Tell the
   user they need an audience first, from importing their CRM, a newsletter, or
   a lead magnet, and offer to help with that instead.
4. **A CRM connection.** Lead scoring is mostly pointless if the scores never
   reach the people who make the calls. Check whether HubSpot, Salesforce or
   Attio is connected to Quotient. If none is, tell the user and send them to
   the integrations page to connect one:
   https://www.getquotient.ai/docs/integrations.md

### Nice to have

- **Email engagement.** If the business sends broadcasts or flows from Quotient,
  opens and clicks are a strong engagement signal. Call `list-email-broadcasts`
  to see whether there are any. The model works without them, but tell the user
  it will get better once they send email.

## Instructions

### 1. Review the data in Quotient

Build a picture of what you have to work with. The richer the data, the better
the model.

- **Person and company properties:** call `list-custom-properties`. Look for fit
  signals like job title, seniority, company size, industry, country, plan or
  lifecycle stage.
- **Custom events:** call `list-custom-events`. Note the ones that show buying
  intent, like a demo request or a pricing page visit, apart from the ones that
  don't.
- **Activity:** page views, email opens and clicks, form fills, webinar
  registrations. Use `run-report-query` to see which of these have real volume
  over the last 90 days, for example `custom.events` broken down by
  `customEventId`, or `web.pageViews` broken down by `pathname`.
- **Customers and deals:** call `list-deals`. The people and companies behind
  won deals are the best test of a model: a good model scores them highly.

Also call `list-lead-score-models`. If the business already has a model, read it
with `get-lead-score-model` and ask the user whether to improve it or start a
new one. Don't build a second model by accident.

### 2. Propose a first model

Don't open by asking the user to describe their ideal customer. That's a hard
question to answer from a blank page. Instead, propose a model from the data you
found and let the user react to it. It's much easier to say "no, students
shouldn't get points" than to list every rule up front.

Start with 5 to 8 rules, split between fit and engagement:

- **Fit:** points for who they are. For example, +20 for a director or VP title,
  +15 for a company in the industries their customers are in, +10 for a company
  size that matches their won deals.
- **Engagement:** points per event, counted over a recent window so old activity
  stops counting. For example, +10 per demo page view in the last 30 days,
  capped at 30, or +2 per email click in the last 90 days, capped at 20. Cap
  every repeated event, so one person reloading a page can't top the list.
- **Negative signals:** take points away for signs of a bad lead, such as a
  personal email domain, a competitor's domain or a student.
- **Overrides:** for people sales should never call from this list, like
  existing customers or people who unsubscribed, set their final score to 0
  instead of taking points away.

Use the property values and event ids you found in step 1. Never invent an id or
a property that doesn't exist.

Present the model as a short table (rule, points, why), say in a sentence or two
what kind of person it favors, and ask the user what they'd change. Once they're
happy, create it with `create-lead-score-model`. Give every rule a short,
descriptive name, like "Demo page visits" rather than "Rule 1".

The model's `definition` is `{schemaVersion: 0, rules: [...]}`, and each rule
has a `name`, optional `criteria` and `points`:

- `criteria` uses the same conditions as a segment: a property, a custom event,
  a page view, and so on. Leave it out to match everyone.
- `points` is one of three kinds. `add` adds a fixed number, negative to take
  points away. `eventCount` adds points per event over a time window, with a
  maximum. `set` gives the person exactly that score and ignores every other
  rule; if more than one `set` rule matches, the one nearest the top wins.

Creating a model starts a background refresh. Scores are calculated in the
background and can take a few minutes, so don't call the model over and over
while you wait. Call `get-lead-score-model` once to check the refresh status,
and tell the user when you'll look again if it isn't done. After that, Quotient
refreshes every model about every 30 minutes on its own. A person the model
hasn't scored yet is unscored, which isn't the same as a score of zero.

### 3. Check the results with the user

A model is only good if the people at the top are the ones the user would call
first. Once the scores are in:

- Show the top 10 and bottom 10 people with their scores. Call
  `list-lead-score-model-people` with `sortDir: "desc"` for the top and
  `sortDir: "asc"` for the bottom; unscored people come last either way.
- For anyone surprising, call `get-person-lead-score` to show which rules
  matched and how many points each gave.
- Call `get-lead-score-distribution` to see how scores are spread out and how
  many people aren't scored yet. If almost everyone has the same score, the
  rules aren't separating people; add a stronger signal or change the points.
- Check the people behind won deals. If they score low, the model is missing
  something about what a customer looks like.
- Ask: "Is anyone you'd call first missing from the top? Is anyone at the top
  who shouldn't be?"

Change the rules with `edit-lead-score-model` and check again. It replaces every
rule, so read the model with `get-lead-score-model` first and keep the rules the
user didn't ask to change. (`update-lead-score-model` only renames a model or
changes its description; it never touches the rules.) Two or three rounds is
normal.

### 4. Add tiers

Tiers turn a number into a label sales can act on. Propose thresholds from the
actual scores: `get-lead-score-distribution` returns the 90th and 60th
percentile scores, which make good starting points for Hot (the top 10%) and
Warm (the next 30%), with Cold as everyone else. Show how many people land in
each tier, ask the user to confirm, then save them with
`update-lead-score-tiers`:

- List the tiers highest first, at most six. Each tier has a whole-number `min`
  except the last, whose `min` is `null` so it catches every lower score.
- When changing tiers that already exist, pass each one's `id` from
  `get-lead-score-model`, even if you rename it or move its `min`. Leave the
  `id` out only for new tiers.

Tiers are also what the rest of Quotient builds on: segment and flow conditions
can check a tier, a flow can start when someone enters one, and the tier name
syncs to the CRM next to the score. Renaming a tier later is safe. Deleting one
breaks anything that uses it, so warn the user before you do.

### 5. (Optional) Notify sales when someone becomes Hot

At Quotient we like a Slack message when someone crosses into the top tier, so
the team sees hot leads as they appear. The CRM can do this job instead, so ask
the user whether they want it.

If they do, build a flow that starts with the **Lead Score Changed** trigger set
to the person becoming part of the Hot tier, then either:

- a **Send Slack Message** step that posts to a channel the user picks, with the
  person's name, company, score and a link to them in Quotient, or
- a **Notify User** step that messages the person's owner, if people in the
  account have an owner.

Load the flow skill with `get-skill` (`flow-skill`) first, so you know how flow
content is written, then build the flow with `create-flow` and
`patch-flow-content`. Show it to the user before you turn it on with
`publish-flow`. Flows docs: https://www.getquotient.ai/docs/flow.md

### 6. Sync scores to the CRM

Each model offers two fields to sync to the CRM: the score, which maps to a
number field, and the tier name, which maps to a text field. Scores only sync
out of Quotient, and only onto people (contacts and leads), not companies.

1. **Create the fields in the CRM** if they don't exist, named after the model,
   for example "Quotient Lead Score" and "Quotient Lead Tier". Ask the user
   before creating fields in their CRM; it's a tool their whole sales team uses.
2. **Have the user map them in Quotient.** Field mappings can only be changed in
   the app, so send the user to their CRM's page under **Integrations** in
   Quotient and tell them exactly which two mappings to add (the CRM sections
   below say where). Wait for them to confirm before you go on.
3. **Add new Hot leads to the CRM.** The regular sync only updates people who
   already exist in the CRM, so a hot lead who isn't there yet never reaches
   sales. Offer the user a flow with the **Lead Score Changed** trigger set to
   becoming Hot, followed by a **Send to CRM** step. Build it the same way as
   the Slack flow in step 5; if the user wants both, one flow can do both.
4. **Build the pool:** a list or view in the CRM, sorted by score, filtered to
   the tiers sales should work.
5. **Check it.** Scores go out with the integration's regular sync, not the
   moment they change, so wait for the next one. Then pick three or four people,
   compare their score in Quotient with the CRM, and report back.

The "Your CRM" section of the lead scoring docs covers the same ground:
https://www.getquotient.ai/docs/audience/lead-scoring.md

The details depend on the CRM.

#### HubSpot

- Create two contact properties: a **Number** property for the score and a
  **Single-line text** property for the tier. If the HubSpot connector is
  available, use it; otherwise walk the user through Settings → Properties.
- Map them as custom mappings on the **Person** tab of the HubSpot integration,
  with the direction set to **To HubSpot**. How mappings and directions work:
  https://www.getquotient.ai/docs/integrations/hubspot/field-mappings.md (its
  lead score example goes the other way, a HubSpot score into Quotient, so don't
  copy its direction).
- For the pool, create a saved view on Contacts, filtered to Hot and Warm and
  sorted by score, and suggest the user share it with the sales team.

#### Salesforce

- Salesforce keeps people in two objects, **Lead** and **Contact**, and Quotient
  maps each separately. Ask the user which one sales works from, and usually do
  both, so a lead keeps its score after it's converted.
- Create a **Number** field for the score and a **Text** field for the tier on
  each object, in Setup → Object Manager → Fields & Relationships, or with the
  Salesforce connector if it's available. Give the sales profiles permission to
  see them.
- Map them on the Salesforce integration in Quotient, one outbound mapping per
  field and object. There's no Salesforce field mapping guide yet, so walk the
  user through the integration's settings page.
- For the pool, create a list view on Leads (or Contacts) filtered to Hot and
  Warm and sorted by score.

#### Attio

- Create two attributes on the **People** object: a **Number** for the score and
  **Text** for the tier. Use the Attio connector if it's available.
- Map them as custom mappings on the **Person** tab of the Attio integration,
  with the direction set to outbound. See
  https://www.getquotient.ai/docs/integrations/attio/field-mappings.md
- For the pool, create a list or a saved view of People filtered to Hot and Warm
  and sorted by score.

### 7. Report back and plan a check-in

Summarize for the user:

- The model's rules and tiers, and how many people are in each tier.
- What syncs to the CRM, and where the pool lives.
- Whether a Slack alert is set up.

Then suggest revisiting the model in two to four weeks with the sales team.
Their sense of which leads turned out good is the best way to tune the points.

## Related skills

- [instrument-my-site](https://www.getquotient.ai/skills/instrument-my-site.md):
  records the site activity this model scores.
