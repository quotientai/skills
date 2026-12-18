---
name: memory
description: >-
  Write, edit, move, pin, tag and archive (delete) memories: reusable business
  context such as brand, voice, audience and background. Use document tools for
  deliverables.
metadata:
  title: Memory Skill
---

# Memories

Memories hold reusable context about the business that Quotient draws on for every task: the business and its products, positioning and ideal customers, brand voice, author profiles, competitor battlecards, and individual users' preferences. Documents are different: they are deliverables, like a one-pager for the sales team. Keep each memory focused on one topic.

Memories live in a folder tree. A memory's path is its location and name, like `/Brand/Brand Voice` or `/Competitors/Acme`. The last part of the path is the memory's title, so don't repeat it as a heading in the content. Tools name a memory by its path or its id.

Read a memory with get-memory before relying on it; its name alone isn't enough. Before writing, search for a memory on the same topic and read it. Update an existing memory rather than creating a duplicate, and save only durable knowledge. Create a memory with its full content in one create-memory call, using H2 and H3 for sections; parent folders are created automatically.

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

Read a memory with get-memory before editing it: the edit tools work against its current content and node ids. They change content only, never the memory's other details.

- patch-memory-content: wording changes. Its search text has to match the content exactly as get-memory returns it.
- replace-memory-nodes: rewrite or remove a block or a run of blocks. Keep the data-nodeid of a block you revise, so anything pointing at it still does.
- insert-memory-content: add content at the start, at the end, or after a block.
- replace-memory-content: only when rewriting most or all of the content.

A memory's tags and pin change through update-memory, and its path through mv-memory.

## Pinning and tags

- **Pinning:** Quotient's agent gets every pinned memory in full in every conversation, and pinned memories take precedence over others. Pin only what nearly every response needs, or what the user asks to pin.
- **Tags:** Tag a memory with the channels or areas it applies to (email, blog, social, tone, audience, brand, competitors, products) so the right work finds it. Tag individual preferences with `user:<id>`, where the id is the user's id: a member of this business.
