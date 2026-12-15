---
name: instrument-my-site
description: >-
  Install Quotient analytics on a website or web app: add the tracking pixel,
  create custom events for the actions that matter and fire them in code, and
  call identify() where visitors reveal who they are. Use when the user wants to
  track page views, measure conversions, attribute site activity to marketing
  campaigns, or says their Quotient analytics are empty.
metadata:
  title: Instrument My Site
  category: analytics-and-measurement
  audience: 'developer, marketer'
  recommended-agents: 'claude-code, claude-cowork, codex, grok-build'
  recommended-tools: 'quotient, webflow, framer, wordpress, google-tag-manager'
  tags: 'analytics, website, attribution'
  source: 'https://www.getquotient.ai/skills/instrument-my-site.md'
---

# Instrument My Site

> Outline only. We're iterating on the content of this skill; each section below
> lists what it will cover.

## Goal

- Every page on the user's site records page views in Quotient.
- The site's key conversions are tracked as custom events.
- Known visitors are identified, so their activity is attributed to them and to
  the marketing that brought them in.

## Prerequisites

- The Quotient MCP server is connected. If it isn't, stop and walk the user
  through signing up and connecting it before anything else.
- Access to the site: its codebase (coding agents), or its site builder or tag
  manager (agents with a browser).
- Decisions only the user can make:
  - Which actions count as conversions.
  - Whether the site needs a cookie consent banner before tracking starts.

## Instructions

### 1. Check what's already installed

- Call `check-website-tracking` to see whether the pixel is already firing.
- Call `list-custom-events` to see which events already exist.

### 2. Install the pixel

- Work out how the site is built: static HTML, React, Next.js, or a site
  builder.
- Install the right way for that stack and link to the matching guide:
  - Script tag:
    https://www.getquotient.ai/docs/analytics/on-site-tracking/custom-website.md
  - React and Next.js: https://www.getquotient.ai/docs/sdk/react.md
  - Webflow, Framer, WordPress, Wix, Google Tag Manager: the matching page under
    https://www.getquotient.ai/docs/analytics/on-site-tracking.md
- Deploy, then call `check-website-tracking` again to confirm page views arrive.

### 3. Find the actions worth tracking

- Read the site's routes, forms, and buttons.
- Propose a short list of events to the user (e.g. `demo_requested`,
  `signed_up`, `pricing_viewed`), and ask before creating them.

### 4. Create and fire custom events

- Call `create-custom-event` for each event the user approves.
- Fire each event in code at the moment the action completes.
- Docs: https://www.getquotient.ai/docs/analytics/custom-events.md

### 5. Identify visitors

- Call `identify()` on sign in, sign up, and every form that collects an email
  address.
- Docs: https://www.getquotient.ai/docs/analytics/identifying-users.md

### 6. Verify and report back

- Trigger each event once and confirm it shows up in Quotient.
- Summarize for the user what was installed, which events exist, and where
  `identify()` is called.

## Related skills

- [lead-scoring](https://www.getquotient.ai/skills/lead-scoring.md): uses these
  events to score leads.
- `/marketing-dashboard`: reports on the traffic and conversions recorded here.
