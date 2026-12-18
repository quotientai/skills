---
name: document
description: >-
  Find, read, create, edit, rename and archive (delete) documents: marketing
  deliverables such as sales collateral, scripts, and website copy. Use memory
  tools for reusable business context.
metadata:
  title: Document Skill
---

# Documents

Documents hold deliverable marketing content, such as sales one-pagers, scripts, website copy, and creative briefs. Memories hold reusable business context. A document can stand alone or belong to a campaign.

Create a complete first draft in the initial create-document call when practical. The title is a field of its own; don't add a duplicate h1 to the content.

## Content format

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

## Editing content

Read a document with get-document before editing it: the edit tools work against its current content and node ids. They change content only, never the document's other details.

- patch-document-content: wording changes. Its search text has to match the content exactly as get-document returns it.
- replace-document-nodes: rewrite or remove a block or a run of blocks. Keep the data-nodeid of a block you revise, so anything pointing at it still does.
- insert-document-content: add content at the start, at the end, or after a block.
- replace-document-content: only when rewriting most or all of the content.

A document's title, owner and campaign change through update-document.

## Campaigns

A document can be a deliverable of a campaign. When the work is for a campaign or one of its tasks, do this first: Load campaign-skill to read the campaign's brief and move a task through its statuses as you work.

Link the document to its task by passing `taskId` to the create tool. One-off deliverables don't need a campaign or task.
