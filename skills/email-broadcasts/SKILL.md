---
name: email-broadcasts
description: >-
  List, search, read, create and edit email broadcasts, choose who they go to,
  their sender and topic, and schedule, launch or test-send them.
metadata:
  title: Email Broadcasts Skill
---

# Email broadcasts

A broadcast sends one email once, to saved segments (dynamic audiences) or lists (static audiences).

## Drafting and editing

Produce a complete first draft for a requested broadcast: create it, then write its whole email. Read existing content before making targeted node edits; preserve node IDs and unaffected sections. A broadcast's email has four content edits: replace-email-broadcast-content, replace-email-broadcast-nodes, insert-email-broadcast-content, patch-email-broadcast-content. Load email-content-skill to read the format an email is written in before writing or editing one, and to reuse the business's templates and components.

## Finding and reading

Use search-email-broadcasts to find an existing broadcast by its name, subject or what it says when you know what it is about but not its id, for example to open, edit or duplicate it. Use list-email-broadcasts to browse broadcasts, optionally by status, owner or campaign; it returns one page at a time, so pass its cursor back to see the next page. When the user names a campaign, pass its id as campaignIds instead of putting the campaign's name in the query. Load campaign-skill to find a campaign's id. Read a broadcast, with its email, with get-email-broadcast.

## Creating, copying and archiving

Create with create-email-broadcast. Change details (never content) with update-email-broadcast. Copy one, as a new draft, with clone-email-broadcast. Archive with archive-email-broadcast, only when the user asks for it to be deleted or removed.

## Who it goes to

A broadcast names its audience by segmentIds and listIds. Find them with search-segments and search-lists, and never invent an id. Load segments-skill to create or change a segment. Load lists-skill to create or change a list.

## Senders and sending

Set subject and preview alongside the content. Use an approved sending domain and format the sender address as "Display Name <email@approved-domain>", with literal angle brackets. The reply-to address defaults to the sender; change it only when directed, using a display name and an address on any domain. list-email-sending-domains returns the domains a sender address can use: one of the business's verified domains, or the shared domain when it has none. Never invent a domain.

Keep drafts unsent until the user authorizes sending or scheduling. For a scheduled send, set a future launchDate with update-email-broadcast and use schedule-email-broadcast. For an immediate send, use launch-email-broadcast. These tools validate content, audience, sender, and assets. Fix reported validation failures before retrying. Use unschedule-email-broadcast to move a SCHEDULED broadcast back to DRAFT before editing it. Once sending starts, it cannot be edited or recalled. When a rendering check is useful, send a test with send-test-email-broadcast.

## Topics

A broadcast's topic drops the people in its audience who don't get that topic. Load topic-skill: Create, update, archive and read email topics (kinds of marketing email people opt in to or out of), see who gets a topic or opted out of it, and work out why someone didn't get an email. list-topics lists the business's topics. get-topic reads the topic an existing broadcast used, from its topicId. An archived topic can't be picked for a new send.

The inbox's one-click unsubscribe button opts recipients out of the email's topic; the UnsubscribeLink in the footer opens the preferences page, where they can choose topics or unsubscribe from all email.

A broadcast needs a topic before it can be scheduled or launched, and its email must include the UnsubscribeLink.

- Before every create-email-broadcast call, use list-topics to find the topic that matches what the email is about, and pass it as topicId (or set it later with update-email-broadcast).
- If no topic clearly fits, ask the user which one to use. The Default topic is always an option. Never leave a new draft without a topic and say nothing about it.
- If validation says the broadcast's topic was archived, stop and ask the user to choose another.

## Campaigns

A email broadcast can be a deliverable of a campaign. When the work is for a campaign or one of its tasks, do this first: Load campaign-skill to read the campaign's brief and move a task through its statuses as you work.

Link the email broadcast to its task by passing `taskId` to the create tool. One-off deliverables don't need a campaign or task.
