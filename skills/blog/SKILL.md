---
name: blog
description: 'Write, edit, schedule, and publish blogs using QuotientBlogText.'
metadata:
  title: Blog Skill
---

# Blogs

A blog is a post on the business's website: a title, a meta description, a cover image, authors, tags and its content. It can stand alone or belong to a campaign.

Default to a complete first draft of 1,000–1,500 words with clear structure and actionable examples. User preferences and business memories can override the length and style. Include the draft in the initial create-blog call when practical; don't stop at an outline. The title is a field of its own; don't repeat it as a heading in the content unless asked. Cite external facts with authoritative, verified absolute URLs.

Authors are user ids, tags are tag ids, and images are asset ids. Use real ones, never invented ones: list-blog-authors and list-blog-tags return the ones the business has.

## Content format

### QuotientBlogText

Blog content is QuotientBlogText, a restricted HTML dialect. These are all the blocks and inline formatting it has, shown the way a saved post reads back. Anything else is dropped or flattened on save. It has no tables: table markup becomes plain paragraphs.

Heading (h1 to h6):
```html
<h2 data-nodeid="why-it-matters" style="text-align: left;">Why it matters</h2>
```

Paragraph with inline formatting:
```html
<p data-nodeid="intro" style="text-align: left;">Plain, <strong>bold</strong>, <em>italic</em>, <u>underlined</u>, <s>struck through</s>, <code>inline code</code>, a <a target="_blank" rel="noopener noreferrer nofollow" href="https://example.com/report">link</a><br />and a line break.</p>
```
Inline code can't carry other formatting.

Aligned text:
```html
<p data-nodeid="pull-line" style="text-align: center;">A centered line.</p>
```
text-align is left, center or right, on headings, paragraphs and blockquotes.

Bulleted list:
```html
<ul data-nodeid="benefits"><li><p style="text-align: left;">First point</p></li><li><p style="text-align: left;">Second point</p></li></ul>
```

Numbered list:
```html
<ol data-nodeid="steps"><li><p style="text-align: left;">First step</p></li><li><p style="text-align: left;">Second step</p></li></ol>
```

Blockquote:
```html
<blockquote data-nodeid="customer-quote" style="text-align: left;"><p style="text-align: left;">It paid for itself in a month.</p></blockquote>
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

YouTube or Vimeo embed:
```html
<div data-nodeid="demo-video" data-embed-url="https://www.youtube.com/watch?v=VIDEO_ID" data-embed-type="youtube"></div>
```
data-embed-type is youtube or vimeo.

Every top-level block carries a data-nodeid, which the editing tools use to point at it. Give each block you write a short, unique, descriptive one; a block written without one is given one on save. Blocks nested inside another block, such as the paragraphs in a list item or a blockquote, carry none.

You can write simpler HTML than the saved form: a paragraph with no style, a link with only an href. Saving adds the rest, so read a post back before you match against its content.

## Editing content

Read a blog with get-blog before editing it: the edit tools work against its current content and node ids. They change content only, never the blog's other details.

- patch-blog-content: wording changes. Its search text has to match the content exactly as get-blog returns it.
- replace-blog-nodes: rewrite or remove a block or a run of blocks. Keep the data-nodeid of a block you revise, so anything pointing at it still does.
- insert-blog-content: add content at the start, at the end, or after a block.
- replace-blog-content: only when rewriting most or all of the content.

The title, meta description, authors, tags and cover image change through update-blog.

After an edit the editor keeps an empty paragraph at the end of the post. That is expected: leave it alone, and do not edit again to remove it.

## Lifecycle

A blog is in one of these statuses:

- DRAFT: Not on the website. publish-blog puts it live now; schedule-blog puts it live at a future date.
- SCHEDULED: Goes live at its publish date with whatever content it holds then, so it can still be edited in place. publish-blog publishes it now; unpublish-blog cancels the schedule.
- PUBLISHED: Live on the website. Content edits stay out of the live page until publish-blog is called again, which updates the page at the same URL. Changes to the title, meta description, authors, tags and cover image go live as soon as they are saved. unpublish-blog takes the page down.
- FAILED: A scheduled publish that could not go out; failureReason says why. Once the cause is fixed, schedule-blog or publish-blog tries again, and unpublish-blog returns it to a draft.

Publishing and scheduling both need a meta description. Never unpublish a blog just to edit it, because that takes a live page off the business's website. Use unpublish-blog only when the user wants the post taken down or a schedule canceled, and archive-blog only when they want the post deleted.

## Integrations

A business can connect WordPress or Webflow and send a blog there. That happens only from the blog editor in the app. No tool does it, and publishing a blog here does not push it to either one.

## Campaigns

A blog can be a deliverable of a campaign. When the work is for a campaign or one of its tasks, do this first: Load campaign-skill to read the campaign's brief and move a task through its statuses as you work.

Link the blog to its task by passing `taskId` to the create tool. One-off deliverables don't need a campaign or task.
