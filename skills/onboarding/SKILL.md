---
name: onboarding
description: >-
  Get a new business started with Quotient from inside the user's agent: install
  the pixel, connect social accounts and the CRM, set up email DNS, write the
  first brand memories, and build the first email template. Use when the user
  has just signed up, or asks how to get started with Quotient.
metadata:
  title: Onboarding
  category: getting-started
  audience: 'marketer, developer'
  recommended-agents: 'claude-cowork, claude-code, chatgpt-work'
  recommended-tools: 'quotient, hubspot, cloudflare, webflow'
  tags: 'onboarding, setup'
  source: 'https://www.getquotient.ai/skills/onboarding.md'
---

# Onboarding

> Outline only. We're iterating on the content of this skill; each section below
> lists what it will cover.

## Goal

- A new business has everything in Quotient it needs to start marketing.
- The user did it all from their agent, without the in-app onboarding.

## Prerequisites

- The Quotient MCP server is connected.
- Decisions only the user can make: which social accounts and CRM to connect,
  and which domain to send email from.

## Instructions

### 1. Install the pixel

- Read the
  [instrument-my-site skill](https://www.getquotient.ai/skills/instrument-my-site.md)
  and follow its steps 1 and 2.

### 2. Connect accounts

- Walk the user through connecting social accounts and the CRM in Quotient's
  integrations settings.

### 3. Set up email DNS

- Find the sending records in Quotient and add them at the user's DNS provider,
  with a browser if there's no API.

### 4. Write brand memories

- Load `memory-skill` with `get-skill`, then write the business's brand, voice,
  and audience with `create-memory`.

### 5. Build the first email template

- Ask Quotient's own agent with `a2a-send-message` to build a template from the
  brand memories.

## Related skills

- [instrument-my-site](https://www.getquotient.ai/skills/instrument-my-site.md)
- [lead-scoring](https://www.getquotient.ai/skills/lead-scoring.md)
