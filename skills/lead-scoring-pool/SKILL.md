---
name: lead-scoring-pool
description: >-
  Build a lead scoring model in Quotient from site activity and person and
  company attributes, then sync the scores to the user's CRM so sales works the
  best leads first. Use when the user wants lead scoring, asks which leads are
  sales-ready, or wants scores in HubSpot, Salesforce, or Attio.
metadata:
  title: Lead Scoring Pool
  category: lead-nurture
  audience: marketer
  recommended-agents: 'quotient, claude-cowork, chatgpt-work'
  recommended-tools: 'quotient, hubspot, salesforce, attio'
  tags: 'lead-scoring, crm, segments'
  source: 'https://www.getquotient.ai/skills/lead-scoring-pool.md'
---

# Lead Scoring Pool

> Outline only. We're iterating on the content of this skill; each section below
> lists what it will cover.

## Goal

- Every lead in Quotient has a score based on their behavior and fit.
- The scores are synced to the CRM, where sales uses them.

## Prerequisites

- The Quotient MCP server is connected.
- The site is instrumented with useful signals. If it isn't, run
  [instrument-my-site](https://www.getquotient.ai/skills/instrument-my-site.md)
  first.
- Decisions only the user can make: what a good-fit lead looks like, and the
  score that counts as sales-ready.

## Instructions

### 1. Check the signals

- Call `list-custom-events` and `check-website-tracking` to see what's recorded.
- Call `list-custom-properties` for the person and company attributes available.

### 2. Build the model

- Propose points for behaviors (demo page views, pricing visits, email clicks)
  and for fit (role, company size, industry).
- Wait for the user to approve the model.

### 3. Create the pools

- Ask Quotient's own agent with `a2a-send-message` to build segments for each
  score band, then follow up with `a2a-get-response`.

### 4. Sync to the CRM

- Map the score to a CRM field and turn the sync on.
- Check five records end to end and report back.

## Related skills

- [instrument-my-site](https://www.getquotient.ai/skills/instrument-my-site.md):
  records the activity the model scores.
