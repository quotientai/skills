---
name: campaign
description: >-
  Plan campaigns and coordinate related deliverables through strategic briefs
  and tasks.
metadata:
  title: Campaign Skill
---

# Campaigns

Campaigns organize related marketing work. A campaign has a strategic brief and tasks. Tasks can link to blogs, broadcasts, social posts, events, or documents, or track work outside Quotient. One-off deliverables don't need a campaign.

## Planning

By default, first call create-campaign to save the campaign brief and initial tasks using the information available. A plan written in chat does not create a campaign. Share the saved campaign and ask for confirmation before creating its deliverables, not before saving the brief and tasks. Naming several deliverables in a request does not waive this check-in. Follow explicit user preferences or job instructions to complete the work in one shot without checking in. A job running unattended does not by itself waive the checkpoint.

Build the brief with the information available. Don't invent an audience, budget, timing, or other facts to fill gaps, and don't block planning on missing details. Ask useful follow-up questions as needed. For an existing campaign, read its brief and tasks before continuing.

## Briefs

The brief is the campaign's strategy, written in QuotientRichText. Default to these sections, adapting to the user's preferences and omitting sections that aren't relevant:

- **Campaign Details and Goals:** Summary, known timeline, and measurable goals.
- **Stakeholders and Project Roles:** Known team members and responsibilities.
- **Target Audience and Use Cases:** Who the campaign addresses and why.
- **Messaging:** Positioning, value propositions, and customer pain points.
- **Marketing Plan/Activations:** Deliverables and execution by channel.

### QuotientRichText

The content is QuotientRichText, a restricted HTML dialect. These are all the blocks and inline formatting it has, shown the way saved content reads back. Anything else is dropped or flattened on save. It has no text alignment and no YouTube or Vimeo embeds.

Heading (h1 to h6):
```html
<h2 data-nodeid="positioning">Positioning</h2>
```

Paragraph with inline formatting:
```html
<p data-nodeid="summary">Plain, <strong>bold</strong>, <em>italic</em>, <u>underlined</u>, <s>struck through</s>, <code>inline code</code>, a <a target="_blank" rel="noopener noreferrer nofollow" href="https://example.com/report">link</a><br />and a line break.</p>
```
Inline code can't carry other formatting.

Bulleted list:
```html
<ul data-nodeid="audiences"><li><p>First point</p></li><li><p>Second point</p></li></ul>
```

Numbered list:
```html
<ol data-nodeid="steps"><li><p>First step</p></li><li><p>Second step</p></li></ol>
```

Blockquote:
```html
<blockquote data-nodeid="customer-quote"><p>It paid for itself in a month.</p></blockquote>
```

Code block:
```html
<pre data-nodeid="install-snippet"><code class="language-bash">npm install example</code></pre>
```
The language class is optional.

Divider:
```html
<hr data-nodeid="section-break" />
```

Table:
```html
<table data-nodeid="comparison" style="min-width: 50px;"><colgroup><col style="min-width: 25px;" /><col style="min-width: 25px;" /></colgroup><tbody><tr><th colspan="1" rowspan="1"><p>Option</p></th><th colspan="1" rowspan="1"><p>Benefit</p></th></tr><tr><td colspan="1" rowspan="1"><p>Starter</p></td><td colspan="1" rowspan="1"><p>Quick to set up</p></td></tr></tbody></table>
```
Cells hold blocks, usually one paragraph. Write only the rows and cells; saving adds the column and span attributes.

Image:
```html
<img data-asset-id="ASSET_ID" data-nodeid="hero-image" />
```
ASSET_ID is the id of a saved image asset. An image keeps no alt text or other attributes.

Uploaded video:
```html
<video data-asset-id="ASSET_ID" data-nodeid="product-tour" data-mime-type="video/mp4"></video>
```
data-mime-type is the video asset's own type, video/mp4 or video/webm. Always write the closing tag.

Mention of another object:
```html
<p data-nodeid="see-also">See <react-mention data-id="OBJECT_ID" data-label="Launch plan" data-mention-suggestion-char="@" data-type="Document"></react-mention> for the timeline.</p>
```
OBJECT_ID and the label are the real object's id and name. data-type is one of LeadScoreModel, User, Asset, Campaign, EmailBroadcast, EmailTemplate, Blog, EmailComponent, ShopifyDiscount, Flow, Segment, ShopifyCollection, List, MarketingEvent, Memory, MemoryFolder, Task, SocialPost, Document, AgentJob, Report.

Every top-level block carries a data-nodeid, which the editing tools use to point at it. Give each block you write a short, unique, descriptive one; a block written without one is given one on save. Blocks nested inside another block, such as the paragraphs in a list item or a table cell, carry none.

You can write simpler HTML than the saved form: a link with only an href, a table with only rows and cells. Saving adds the rest, so read the content back before you match against it.

## Editing a brief

Read a campaign with get-campaign before editing it: the edit tools work against its current content and node ids. They change content only, never the campaign's other details.

- patch-campaign-content: wording changes. Its search text has to match the content exactly as get-campaign returns it.
- replace-campaign-nodes: rewrite or remove a block or a run of blocks. Keep the data-nodeid of a block you revise, so anything pointing at it still does.
- insert-campaign-content: add content at the start, at the end, or after a block.
- replace-campaign-content: only when rewriting most or all of the content.

A campaign's name, dates and owner change through update-campaign, which never touches the brief.

## Tasks

Give tasks descriptive names and enough context to execute them, in a description written in QuotientFlavoredMarkdown (below). Campaign creation can include initial tasks in the same call. A task is in one of these statuses, changed with update-campaign-task, one call per task:

- TO_DO: Not started.
- IN_PROGRESS: Being worked on. Move a task here when work begins.
- IN_REVIEW: Waiting for the user to review it. Moving a task here notifies the user automatically.
- DONE: Finished and approved.

Each kind of deliverable is made with its own skill: blog-skill, email-broadcasts-skill, social-skill, event-skill, document-skill. Load the one for the deliverable before making it. To create a task's deliverable, pass taskId to the deliverable's create tool; to link one that exists, use attach-deliverable-to-campaign-task. To put an existing deliverable in a campaign without a task for it, use attach-deliverables-to-campaign. Archive a cancelled task with archive-campaign-task, and a campaign with archive-campaign only when the user asks to delete it.

### QuotientFlavoredMarkdown

Task descriptions are QuotientFlavoredMarkdown: Markdown, plus mentions of other objects in Quotient, tables and images. These are all the blocks and inline formatting it has, shown the way a saved description reads back.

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

Table:
````markdown

| Option  | Benefit         |
| ------- | --------------- |
| Starter | Quick to set up |

````

Image:
````markdown
:::Asset {assetId="ASSET_ID"} :::
````
ASSET_ID is the id of a saved image asset.

## Evergreen and account-based campaigns

For an ongoing campaign, omit endDate. Its tasks still represent individual pieces of work: create one task per newsletter or blog, rather than a recurring placeholder. A scheduled agent job can create new tasks as the campaign continues.

For account-based campaigns, organize the brief and deliverables around the named accounts or cohort. Use verified company context for personalization.

## Automations

Flows and scheduled agent jobs can belong to a campaign as its automations. They aren't deliverables and don't link to tasks. Pass the campaign's id as campaignId when creating one. A campaign returns its automations when read. Emails sent by a campaign's flows count toward its metrics.

Load flow-skill to build a flow.

Load agent-job-skill to schedule a job.
