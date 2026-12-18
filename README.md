# Quotient Skills

Skills that teach an agent like Claude, ChatGPT, or Grok Bot to do marketing work with [Quotient](https://www.getquotient.ai). They are the guides the Quotient MCP server serves. Each one is a `SKILL.md` file in the [Agent Skills](https://agentskills.io) format.

Most skills use the Quotient MCP server (`https://www.getquotient.ai/mcp`), so connect it first: see [the setup guide](https://www.getquotient.ai/docs/mcp/from-other-apps/setup-instructions).

## Install

**Claude Code plugin.** Installs every skill and connects the Quotient MCP server:

```bash
claude plugin marketplace add quotientai/skills
claude plugin install quotient@quotient
```

Then run a skill as `/quotient:<skill-name>`.

**Cursor/Grok Bot plugin.** Install from the [Cursor Marketplace](https://cursor.com/marketplace) once approved. In the meantime, add the MCP server manually from [the setup guide](https://www.getquotient.ai/docs/mcp/from-other-apps/setup-instructions#grok-bot) and install skills individually with the CLI below.

**Skills CLI.** Works with Claude Code, Codex, Cursor, Grok Build and any agent that reads skills from your project:

```bash
npx skills add quotientai/skills --skill <skill-name>
```

**From our domain.** Agents can also find every skill in the discovery index at [`/.well-known/agent-skills/index.json`](https://www.getquotient.ai/.well-known/agent-skills/index.json).

## Skills

- [`memory`](skills/memory/SKILL.md): Write, edit, move, pin, tag and archive (delete) memories: reusable business context such as brand, voice, audience and background. Use document tools for deliverables.
- [`assets`](skills/assets/SKILL.md): Find, save, upload, rename, file in folders and remove saved assets.
- [`audience`](skills/audience/SKILL.md): Manage people and companies, read deals synced from the CRM, define custom properties, keep notes on records, and research people and companies to enrich them.
- [`segments`](skills/segments/SKILL.md): Create, edit, find and archive segments (groups of people that match criteria and update themselves), and write segment criteria: the filter language that flow conditions, event audiences and lead scoring rules also use.
- [`lists`](skills/lists/SKILL.md): Create, rename, find and archive lists (static groups of people), and add people to or remove them from a list, one by one or by criteria.
- [`geo`](skills/geo/SKILL.md): Look up the exact country, region, city and timezone values that location and timezone fields, filters and flow steps take.
- [`lead-scoring-guide`](skills/lead-scoring-guide/SKILL.md): Create, inspect, update, refresh, and archive lead score models that prioritize people using audience criteria and analytics events.
- [`crm-field-mapping`](skills/crm-field-mapping/SKILL.md): See and change which Quotient fields sync with which fields in HubSpot, Salesforce or Attio, and which way, including sending lead scores to the CRM.
- [`document`](skills/document/SKILL.md): Find, read, create, edit, rename and archive (delete) documents: marketing deliverables such as sales collateral, scripts, and website copy. Use memory tools for reusable business context.
- [`email-content`](skills/email-content/SKILL.md): Write and edit email content in Quotient's email format, and find, create and edit the reusable templates and components emails are built from.
- [`email-broadcasts`](skills/email-broadcasts/SKILL.md): List, search, read, create and edit email broadcasts, choose who they go to, their sender and topic, and schedule, launch or test-send them.
- [`topic`](skills/topic/SKILL.md): Create, update, archive and read email topics (kinds of marketing email people opt in to or out of), see who gets a topic or opted out of it, and work out why someone didn't get an email.
- [`flow`](skills/flow/SKILL.md): Build and edit flows: triggers, conditional steps, emails, notifications, research, record updates, integrations and publishing.
- [`flow-execution`](skills/flow-execution/SKILL.md): Test and debug flows. Reads runs, failed steps, webhook requests, why a flow didn't run, and analytics.
- [`analytics`](skills/analytics/SKILL.md): Answers marketing-performance questions from the business's analytics data by running reports: web traffic, campaign attribution, email engagement rates, marketing-event funnels, and custom events — as totals, breakdowns, or trends over time. Use whenever the user asks how something is performing or wants numbers about their marketing.
- [`blog`](skills/blog/SKILL.md): Write, edit, schedule, and publish blogs using QuotientBlogText.
- [`social`](skills/social/SKILL.md): Draft, edit, schedule, and publish social posts, threads, and articles with platform-specific guidance. Also list, search, and inspect existing social posts, the publishing schedule, and the connected social accounts.
- [`campaign`](skills/campaign/SKILL.md): Plan campaigns and coordinate related deliverables through strategic briefs and tasks.
- [`agent-job`](skills/agent-job/SKILL.md): Schedule, change, pause, resume and archive (delete) agent jobs: recurring work the agent runs on a schedule, such as a weekly report or a daily check.
- [`event`](skills/event/SKILL.md): Plan and manage marketing events, participants, meeting integrations, registrations, attendance, and event analytics.
- [`slack`](skills/slack/SKILL.md): Look up Slack channels and workspace members.
- [`instrument-my-site`](skills/instrument-my-site/SKILL.md): Connect a website to Quotient: install the tracking pixel, record custom events for the conversions that matter (demo requests, signups, downloads), and capture a lead in Quotient every time a visitor gives their email address, with the marketing that brought them in attached. Use when the user wants to track their site, measure conversions, attribute leads to campaigns, send their website's leads to Quotient, or says their Quotient analytics are empty.
- [`lead-scoring`](skills/lead-scoring/SKILL.md): Build a lead scoring model in Quotient that ranks people by how well they fit and how engaged they are, sort them into tiers like Hot, Warm and Cold, and sync the scores to the user's CRM so sales calls the best leads first. Use when the user wants lead scoring, asks which leads are sales-ready, or wants scores in HubSpot, Salesforce or Attio.
- [`onboarding`](skills/onboarding/SKILL.md): Get a new business started with Quotient from inside the user's agent: install the pixel, connect social accounts and the CRM, set up email DNS, write the first brand memories, and build the first email template. Use when the user has just signed up, or asks how to get started with Quotient.
- [`welcome-series`](skills/welcome-series/SKILL.md): Build a welcome series in Quotient: the emails a new lead gets after they sign up, from the first "here's what you asked for" to the invitation to take the next step. Covers finding where people sign up and making sure Quotient sees it, planning the emails, a shared email header and footer, writing and testing the emails, and the flow that sends them. Use when the user wants a welcome series, welcome emails, an onboarding sequence, or a nurture sequence for new signups, newsletter subscribers or webinar registrants.
- [`newsletter`](skills/newsletter/SKILL.md): Start a newsletter in Quotient: a signup form on the website that subscribes people to a newsletter topic, a branded email template, and a recurring job that researches the week's news and drafts each issue for the user to review. Covers double opt-in, topics, writing down the newsletter's playbook, deliverability, and measuring opens and clicks. Use when the user wants to start, automate or improve a newsletter, or grow an email list.
- [`changelog`](skills/changelog/SKILL.md): Turn what a product team shipped into a recurring product update in Quotient: collect the features from git history and the issue tracker, agree with the user which to announce, capture and upload screenshots, then draft an email broadcast from a shared template, a blog post and social posts, all in one campaign and scheduled together. Use when the user wants to write a changelog, release notes, a product update or a "what's new" email, weekly, monthly or after a release.

Some of these are written up as marketing use cases, with examples, in the [Skills Library](https://www.getquotient.ai/skills).

## Contributing

This repository is a read-only mirror. The skills are written in Quotient's main codebase and published here automatically, so pull requests here can't be merged. To suggest a change or a new skill, open an issue.

## License

[MIT](LICENSE)
