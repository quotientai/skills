---
name: agent-job
description: >-
  Schedule, change, pause, resume and archive (delete) agent jobs: recurring
  work the agent runs on a schedule, such as a weekly report or a daily check.
metadata:
  title: Agent Job Skill
---

# Agent Jobs

A job runs the agent on a schedule. Each run starts a new thread with the job's instructions as its opening message, and the job's owner hears how every run went. Use jobs for recurring work, such as a weekly report or a daily check.

## Scheduling a job

Before creating a job, check that one doing the same work doesn't already exist.

The schedule is a five-field cron expression: `0 9 * * 1` is Mondays at 9am. Confirm the days and time with the user when they are vague.

Write the instructions as a direct request to the agent that will run them. A run starts with nothing but the instructions, so make them self-contained: say what to produce, where to find what it needs, and who or what it is for. Name the things it should use with mentions.

### Quotient chat markdown

The instructions are Quotient chat markdown: Markdown, plus mentions of other objects in Quotient. These are all the blocks and inline formatting it has, shown the way saved instructions read back. It has no tables, images or HTML.

Heading:
````markdown
## What to produce
````

Paragraph with inline formatting:
````markdown
Plain, **bold**, *italic*, ++underlined++, ~~struck through~~, `inline code` and a [link](https://example.com/report).  
A line break.
````

Mention of another object:
````markdown
Follow [@ id="OBJECT_ID" type="Document" label="Launch plan"] for the timeline.
````
OBJECT_ID and the label are the real object's id and name. The type is one of LeadScoreModel, User, Asset, Campaign, EmailBroadcast, EmailTemplate, Blog, EmailComponent, ShopifyDiscount, Flow, Segment, ShopifyCollection, List, MarketingEvent, Memory, MemoryFolder, Task, SocialPost, Document, AgentJob, Report.

Bulleted list:
````markdown
- First point
- Second point
````

Numbered list:
````markdown
1. First step
2. Second step
````

Blockquote:
````markdown
> It paid for itself in a month.
````

Code block:
````markdown
```bash
npm install example
```
````

Divider:
````markdown
---
````

## Changing, pausing and archiving

New instructions replace the old ones whole, so read the job with get-agent-job first and send the full text to update-agent-job.

A job's status is one of ACTIVE or PAUSED. Archiving is not a status: an archived job is gone from the lists. To stop a job for now, pause it: update-agent-job with `paused: true`. A paused job keeps its history and resumes with `paused: false`. Archive a job with archive-agent-job only when the user asks for it to be deleted or removed; when they want it to stop but might want it back, pause it.

## Campaigns

A scheduled job can belong to a campaign as one of its automations. An automation keeps running for the campaign; it isn't a deliverable, so it has no task and no `taskId`. Load campaign-skill to read the campaign's brief and tasks.

Attach the scheduled job by passing the campaign's id as `campaignId` to the create tool. It then shows on the campaign's Automations tab, and the campaign returns it when read. A scheduled job that isn't for a campaign doesn't need one.
