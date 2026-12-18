---
name: social
description: >-
  Draft, edit, schedule, and publish social posts, threads, and articles with
  platform-specific guidance. Also list, search, and inspect existing social
  posts, the publishing schedule, and the connected social accounts.
metadata:
  title: Social Skill
---

# Social Posts

Draft, schedule, and publish social posts for the business, and look up its existing posts, its publishing schedule, and its connected social accounts. Produce a complete first draft for a requested post. The writing, link-placement, hashtag, and timing guidance below describes defaults; user preferences and business memories take precedence. Platform capabilities and validation limits still apply.

## External posts are read-only

A post with origin EXTERNAL was imported for analytics. You may read, list, and search it, but never mutate it or its related records. Do not update, publish, schedule, unpublish, archive, add or change children, change assets, or create or link campaign tasks for an external post. If asked, explain that externally imported posts are read-only in Quotient. The one change allowed is hiding: hide-external-social-post takes an imported post out of lists and reports when the user asks, and unhide-external-social-post brings it back. Quotient imports these posts four times a day. When the user has just posted on a platform and wants it in Quotient now, sync-social-account-posts syncs that account in the background.

## Finding posts and accounts

list-social-posts browses posts by platform, status, campaign, account and publish date, and returns a cursor for the next page. search-social-posts finds a post by its name or what it says when you don't have its id, and takes the same filters. get-social-post reads one post in full, with its replies or first comment and their ids. list-social-accounts lists the connected accounts; only CONNECTED accounts can publish. get-social-account reads one account by id.

## Editing text

Change a post's text, or a thread reply's or first comment's, with the text edits, never with update-social-post: they edit the live draft, so anyone with the post open keeps their own changes. Read the post with get-social-post first. Use patch-social-post-content to reword part of it (match the text exactly as the post reads). Use insert-social-post-content to add text at the start or the end. Use replace-social-post-content to rewrite it. Pass socialPostChildId to edit a reply or comment instead of the post. Only drafts and failed posts can be edited; unschedule a scheduled post with unschedule-social-post first.

## Formats and limits

X posts/replies, Instagram, Facebook, TikTok, and Facebook/Instagram first comments use plain text without Markdown formatting. LinkedIn posts and first comments use Quotient LinkedIn Text (QLT), the Markdown a read returns, for resolved mentions. They do not support rich text. Never send HTML to any social-post tool; use plain text and line breaks instead. X Articles use Markdown.

Character limits: X uses the attached account's limit (280 for free, longer for Premium), or 280 without an account. LinkedIn posts: 3,000; first comments: 1,250. Instagram and TikTok captions: 2,200. Facebook: 63,206. Treat character-count feedback from tools as authoritative and revise before retrying.

### Social text

A post's text is written in one of three formats, by platform. Each example is shown the way a saved post reads back, except the X article GIF and gallery, which show what you write. Never send HTML to a social tool.

#### X posts and replies, Instagram, Facebook, TikTok, first comments

Text, line breaks and paragraphs:
```text
First line
second line

A new paragraph.
```
A line break is a line break and a blank line starts a paragraph. There is no other formatting: Markdown and HTML are published as typed.

Link:
```text
Read the full story: [SocialLink url="https://example.com/launch" shorten="false"]
```
Leave shorten out to follow the business's link shortening setting; shorten="false" keeps the full URL. A shortened link reads back with its linkId, slug and domain: keep them as they are.

#### LinkedIn posts and first comments

The same plain text, plus mentions. How to get a mention is under Mentions, below.

LinkedIn mention:
```text
Thanks to [@ displayName="Acme Corp" urn="urn:li:organization:123" mentionType="organization" url="https://www.linkedin.com/company/acme"] for hosting.
```

#### X articles

Markdown, with three embeds only articles have.

Heading:
````markdown
## Why it matters
````

Paragraph with inline formatting:
````markdown
Plain, **bold**, *italic*, ~~struck through~~ and ++underlined++.  
A line break.
````

Link in the text:
````markdown
Read [the report](https://example.com/report){shorten="false"}.
````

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

Embedded X post:
````markdown
:::XPost {postId="1234567890123456789"} :::
````
postId is the numeric id from a real public x.com/user/status/… URL, never a Quotient post id or this example's.

GIF:
````markdown
:::Gif {assetId="ASSET_ID" caption="A caption"} :::
````
This is the form you write. Saving swaps assetId for the post's own mediaId, so a saved GIF reads back as {mediaId="..." caption="..."}. To edit a saved one, match the text the post reads back, mediaId and all.

Image gallery:
````markdown
:::ImageGallery {assetIds="ASSET_ID_1,ASSET_ID_2" assetMimeTypes="ASSET_ID_1:image/jpeg;ASSET_ID_2:video/mp4" caption="A caption"} :::
````
This is the form you write: one to four image, GIF or video assets, and the article's media is read from these embeds. Saving swaps assetIds and assetMimeTypes for the post's own mediaIds. To edit a saved gallery, match the text the post reads back, mediaIds and all.

Tracked link:
````markdown
Read more at [SocialLink url="https://example.com/launch" shorten="false"]
````
Leave shorten out to follow the business's link shortening setting; shorten="false" keeps the full URL.

## X

Default to a concise post under 280 characters with one sharp claim, observation, lesson, or question. Put external links in a reply rather than the main post unless requested otherwise. Avoid hashtags except on request or for a strong contextual reason. Use plainspoken hooks; avoid filler, engagement bait, and jargon. Match the occasion and requested voice; a straightforward announcement can be appropriate.

Write specifically for X rather than shortening LinkedIn copy. Use a thread when the idea needs several points; open with a strong hook and give each reply one self-contained point. For Premium accounts, 280 characters is a soft editorial limit: exceed it deliberately when depth helps, never by accident. Longer posts may appear behind "Show more", so make the opening stand on its own and give readers a reason to expand. Keep longer posts skimmable.

### Threads on X

Create the main post, then add a contiguous batch of replies with insert-social-post-children. threadOrder applies to the entire batch; replies follow the supplied order. Fetch the updated thread before choosing an insertion position for a later batch. Each reply must fit the account's character limit. Read the post for current child IDs before editing or removing (remove-social-post-children) replies. The tool renderer shows reply previews, so keep follow-up messages brief instead of repeating the full thread.

### Articles

Use X_ARTICLE only for a requested titled long-form article with a connected Premium or Premium+ account. Supply the article title separately from the post name. Markdown supports headings, bold, italic, strikethrough, links, lists, blockquotes, code blocks, horizontal dividers, and hard breaks. Articles cannot quote a post or have thread replies. Article-only embeds:

- :::XPost {postId="1234567890123456789"} ::: embeds a public X post. Get its numeric ID from a real public x.com/user/status/… URL; never use a Quotient post ID or the example ID.
- :::Gif {assetId="..." caption="..."} ::: embeds a GIF. Saved, it reads back with mediaId in place of assetId.
- :::ImageGallery {assetIds="id1,id2" assetMimeTypes="id1:image/jpeg;id2:video/mp4" caption="..."} ::: embeds one to four image, GIF, or video assets; the article's media is read from these embeds. Saved, it reads back with mediaIds in place of assetIds and assetMimeTypes. The example IDs are illustrative. Set the cover with coverImage when creating the article, or with xArticleCoverImage under post (platform X_ARTICLE) when updating it, each with an optional crop.

## LinkedIn

Put the main insight in the post and its external URL in firstComment by default, unless the user asks for a body link. This keeps the value in the feed and avoids the potential reach cost of sending readers away. When creating the post, set firstComment in the same create-social-post call; don't create the post first and add the comment afterwards. Only a post that already exists without one gets it from insert-social-post-children with kind FIRST_COMMENT. The first comment publishes automatically with the post. A first comment that carries the link holds only the link, with no other text.

LinkedIn's professional, reflective voice differs from X's more direct, conversational style; write for each platform. Default to 1,000–2,000 characters when there is substance, using strong opening lines, short paragraphs, a clear argument, and a useful takeaway. Aim for reading time, saves, and meaningful comments. Ground the author's voice in observations, lessons, examples, numbers, or tradeoffs. Teach something, explain a strategic shift, or make a business case. Use 2–5 relevant professional hashtags at the end when useful. Avoid corporate polish, vague thought leadership, engagement bait, and canned openings unless they match the requested voice.

### Mentions

To @mention a person or company, first get its LinkedIn URN (identifier) with resolve-linkedin-mention. Pass the same connected social account that will publish the post, the LinkedIn URL, and the exact name shown on that page; a mismatched name can prevent the mention from working. Find and verify the URL/name if missing, and ask when identity is ambiguous. Paste the tool's returned mentionAtom unchanged into the post or first comment (its form is under Social text); never write or change one by hand. Preserve existing atoms when editing.

Looking up a person's URN requires the posting account's owner to be an admin of at least one LinkedIn company page. Explain this if the user gets stuck: LinkedIn restricts its person-lookup APIs to accounts with organization-admin permissions. This restricts lookup, not posting from a personal profile. Company mentions don't require admin rights. A live profile can still fail lookup; if unresolved, explain the limitation and use the name as plain text.

## Instagram

Default to visual-first storytelling, compelling captions, authentic behind-the-scenes moments, and consistent brand visuals. Include up to 30 relevant hashtags directly in the caption. Publishing or scheduling requires at least one image; drafts can omit media.

Every Instagram image and video needs a crop, as the editor asks for when media is added. Set crop.aspectRatio to exactly 1:1 (square), 4:5 (portrait, the feed default), or 1.91:1 (landscape). Use the same ratio for every carousel item; don't rely on Instagram to crop automatically.

## Facebook

Quotient supports connected Pages, not personal profiles. Default to a mix of brand and community content with clear CTAs, conversational questions, strong visuals or video, and relevant hashtags in the body.

## TikTok

Default to punchy captions, relevant hashtags in the caption, and vertical 9:16 video or a photo carousel. Trending sounds and formats are optional. Media is required to schedule or publish, but not to draft. TikTok has no children: never insert thread replies or first comments; keep everything in the caption and media.

## Scheduling and content strategy

Publish now with publish-social-post. Publish at a set time with schedule-social-post; setting a draft's publishDate only plans it. Before assigning publication times, check list-social-posts for SCHEDULED posts in the target window, filtered by account/platform as relevant. Choose gaps and complementary timing, avoiding multiple posts on the same day for an account by default. Mention existing conflicts and suggest alternatives; honor explicitly requested timing. A draft without a publication date does not require a schedule check. unpublish-social-post takes a published post down from its platform; confirm with the user first. archive-social-post removes a post from Quotient.

Match brand voice and values, balance promotional and useful content, and consider audience habits and available analytics. Research current topics when relevant; don't force trends into every post.

## Media

Each media item is an assetId with a crop, which is optional except on Instagram. Crops preserve the original asset: set crop.aspectRatio, crop.x, crop.y, crop.width and crop.height, using coordinates normalized from 0 to 1. Use asset descriptions to choose a focal crop, or ask which subject to prioritize; an asset ID alone isn't enough.

Media has to be a saved asset in the business's asset library. Load assets-skill to find, save and curate the business's assets. Pass the permanent asset IDs, not temporary upload IDs from chat. Change a post's media with replace-social-post-media. GIF publishing is supported on X, LinkedIn, and Facebook, but not Instagram or TikTok. If media is unsupported or too large, explain the required conversion, compression, or replacement before publishing.

## Campaigns

A social post can be a deliverable of a campaign. When the work is for a campaign or one of its tasks, do this first: Load campaign-skill to read the campaign's brief and move a task through its statuses as you work.

Link the social post to its task by passing `taskId` to the create tool. One-off deliverables don't need a campaign or task.

## Accounts and brand

Nothing about the business is listed here, so look it up. Before drafting, list-social-accounts returns the accounts a post can go out from, each with its platform, handle and whether it is CONNECTED; pick the account from there and never invent an account id. When it returns none, a draft can still be created and updated, but the user has to connect an account in Settings before it can be published or scheduled.

Load business-settings-skill to read the brand's logo, colors and fonts for anything visual.
