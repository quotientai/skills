---
name: changelog
description: >-
  Turn what a product team shipped into a recurring product update in Quotient:
  collect the features from git history and the issue tracker, agree with the
  user which to announce, capture and upload screenshots, then draft an email
  broadcast from a shared template, a blog post and social posts, all in one
  campaign and scheduled together. Use when the user wants to write a changelog,
  release notes, a product update or a "what's new" email, weekly, monthly or
  after a release.
metadata:
  title: Write a Changelog
---

# Write a Changelog

## Goal

A regular product update tells customers what's new, reminds people who haven't logged in for a while why they signed up, and shows prospects that the product keeps getting better. A lot of the best software companies send one every week or two.

Most of the work is tedious. Someone has to find everything that shipped since the last one, work out which of it matters to customers, take screenshots, and then write the same news three or four ways. An agent that can read the team's code history and issue tracker, and that's connected to Quotient, can do nearly all of it. People only decide what to announce and review the drafts.

When you're done:

- A list of what shipped in the period, with why each change matters to customers, agreed with the user.
- Screenshots or short videos of the main features, in Quotient.
- An email broadcast built from a shared changelog template, a blog post, and social posts, all as drafts.
- A campaign that holds all of them, so they go out together and link to each other, and their results can be read in one place.

At Quotient we write one with every release to production, every week or two. A coding agent reads the release's commits and the Linear issues it closed, writes up what changed and why it matters, and checks with one of the founders what to hold back. Then our marketing agent builds the campaign from a "Changelog Guidelines" memory: the email, a blog post, a LinkedIn post from the company, and X threads from the company and both founders.

## Prerequisites

### Must have

1. **The Quotient MCP server is connected.** Call `whoami` to check, and to see which business you're working in. Tell the user which business it is, and wait for them to confirm before you build anything.

2. **A record of what shipped.** You need to read at least one of: the product's git history (GitHub, GitLab or a local repository), or its issue tracker (Linear, Jira, GitHub Issues). Both is best. A coding agent like Claude Code or Codex usually has both already. If you can read neither, ask the user to connect one, or to paste a list of what shipped.

3. **A verified sending domain.** Call `list-email-sending-domains`. If there isn't one, tell the user and point them to https://www.getquotient.ai/docs/email/dns.md. You can still build everything, but the email can't go out until the domain is verified.

### Nice to have

- **A past changelog.** Call `list-email-broadcasts` and `search-memories` for earlier product updates and any guidelines for writing them. Match what the business already does unless the user wants a change.
- **Connected social accounts.** Call `list-social-accounts` to see which company and personal accounts can post. Without any, skip the social posts or write them for the user to post by hand.
- **A way to run the product.** If you can run the product, or a test version of it, you can take the screenshots yourself (step 4).

## Instructions

### 1. Decide the cadence and the period

Agree with the user how often the changelog goes out and what each one covers. Tying it to releases works well when a team releases every week or two. A team that ships to production many times a day should pick a calendar instead, weekly, every two weeks or monthly, so each update has enough in it. Then settle this one's period: usually from the last changelog, or the last release that had one, up to now.

### 2. Collect what shipped

Go through everything in the period, not only the latest changes:

- **Git history.** The commits and merged pull requests in the period, for example `git log` between the last two release tags or dates. Pull request descriptions usually say why a change was made.
- **The issue tracker.** Issues closed in the period, with their descriptions and comments, which is where the customer problem usually lives. If the team uses Linear releases, read the release: it already lists the issues that went out together, which saves a lot of matching up.

Leave out what customers can't see or use: refactors, dependency upgrades, internal tools, and fixes for bugs nobody noticed. Leave out anything that's merged but not released yet, such as a feature behind a feature flag that's still off for customers. Merged is not the same as released.

For each change that's left, write down what changed, who it's for, and why it matters, in terms of what customers can now do. "Why it matters" is the part you can't make up: take it from the pull request, the issue or the person who built it. Add what it was like before and any real numbers ("loads 3× faster", "five steps down to two"), since they make the copy believable.

### 3. Agree what to announce

Stop and show the user the list. Ask which changes to announce and which to hold. Some features are saved for their own launch, and the first time customers hear about a big feature should be that launch, not a line in a changelog. Never mention a held feature anywhere, even in passing.

Then sort what's left. A common shape is one or two main features, each with its own section and screenshot, then a short list of smaller improvements, grouped by product area. The user may prefer another shape. Don't build anything until they've agreed.

### 4. Capture screenshots and videos

A screenshot or short video of each main feature does more than any paragraph about it. Getting good ones by hand is slow, and it's a good job for an agent that can run the product: fill a test account with realistic sample data (never real customers' data), go to the feature, take screenshots and short clips, and place them on a background in the brand's colors. At Quotient, an internal skill records stills and clips of our app and frames them on brand colors, so nobody shoots changelog images by hand anymore.

If you can't run the product, write a short shot list instead (what to show for each main feature, and in what state) and ask the user to capture them. One image per main feature is usually enough.

Then upload them to Quotient's media library. Load the assets skill with `get-skill` (`assets-skill`) first. For a file on disk, call `request-asset-upload` with its name, type and exact size in bytes. Send the file's bytes to the `uploadUrl` it returns with an HTTP PUT, then call `confirm-asset-upload`. For a file that's already online, call `create-asset-from-url`. Each asset comes back with a `cdnUrl` to use in the email, the blog post and the social posts. If you can't make HTTP requests (some chat apps can't), ask the user to upload the files in Quotient's media library and tell you their names.

### 5. Set up the template and the guidelines

Do this once. Later changelogs reuse it, and it's what keeps them consistent. Load the email skill with `get-skill` (`email-content-skill`) first, so you know how email content is written.

Call `list-email-components` and `list-email-templates` for the business's header, footer and any changelog template. If there's no changelog template, make one with `create-email-template`, using the shared header and footer (`create-email-component` if they don't exist yet), sections for the main features with room for an image, and a list for smaller improvements. It should be branded, easy to read on a phone, and good in light and dark mode.

Then write down how changelogs are done, somewhere future agents and people can find it. We recommend a Quotient memory (`create-memory`): the structure, the tone, how long each part is, the subject line, which pieces go out and from which accounts, and who reviews them. Ours includes:

- No headline at the top of the email. The header already has the logo, so it opens with a two- or three-sentence summary.
- Section headers are the plain name of the feature, like "Image Cropping for Social Posts", not a slogan.
- The hook goes in the subject line instead: "Changelog: " followed by the most interesting thing in the release.
- Practical, not promotional. "You can now…", not "We're excited to announce…".

### 6. Write the blog post

Load the blog skill with `get-skill` (`blog-skill`). Create the post as a draft with `create-blog`: the full write-up with every section and image, a title with the date, and a meta description. The blog post is the permanent record, so the email and social posts link to it. If the business doesn't publish a blog in Quotient, skip this step and link to wherever its changelog lives.

### 7. Build the email

Load the broadcasts skill with `get-skill` (`email-broadcasts-skill`). Read the changelog template with `get-email-template`, then create the email as a draft broadcast with `create-email-broadcast`, starting from the template's content. Fill in the sections with the same news as the blog post, put the screenshots in by their `cdnUrl`, and link to the blog post. Ask the user who it goes to, usually customers and anyone who subscribed to product news, and which topic it's sent under (`list-topics`). Send a test to the user with `send-test-email-broadcast`.

### 8. Write the social posts

Load the social skill with `get-skill` (`social-skill`), and create each post as a draft with `create-social-post`. Ask the user which accounts should post: the company's, and often the founders' or anyone else who wants to talk about what their team built. Write each for its platform:

- **LinkedIn:** a few short paragraphs on the main features and why they help, with a screenshot. No hashtags, and the link to the blog post in the first comment rather than the post.
- **X:** a thread. The first post says what shipped, then one update per post, each under 280 characters and with an image where there's a good one. The blog link goes in a reply, not the first post.

### 9. Put it all in one campaign

Load the campaign skill with `get-skill` (`campaign-skill`). Create a campaign for this changelog with `create-campaign`, ideally before step 6 so you can pass it as you create each piece, and attach anything you made without it with `attach-deliverables-to-campaign`. You can save the list of what shipped from step 2 as a document with `create-document` and attach it too, so the facts sit next to the copy. Read https://www.getquotient.ai/docs/campaign.md for how campaigns work.

Then ask the user to review the drafts. Once they approve, schedule them close together: the blog post first with `schedule-blog`, so the links work, then the email with `schedule-email-broadcast` and the posts with `schedule-social-post`. Never schedule or send anything before the user says to.

### 10. Report back, then measure

Tell the user what you made, with links to the campaign, the email, the blog post and each social post, and anything still missing, like a screenshot they need to capture.

A few days after it goes out, use `run-report-query` to see how it did: opens and clicks on the email (`email.uniqueOpens`, `email.uniqueClicks`), views of the blog post (`web.pageViews`), and `social.impressions` and `social.clicks` on the posts. Compare with earlier changelogs, and note what got attention, since it says what customers care about. Read https://www.getquotient.ai/docs/analytics/reports.md for how reports work.

### Doing it on a schedule

Once the template and guidelines exist, steps 2 to 9 can run on their own. The agent that runs them needs to read the code history and issue tracker, so it's usually the team's coding agent, on a scheduled task or triggered by a release. It should always stop at step 3 for the user to agree what to announce, and leave everything as a draft.
