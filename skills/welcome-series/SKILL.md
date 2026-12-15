---
name: welcome-series
description: >-
  Build a welcome series in Quotient: the emails a new lead gets after they sign
  up, from the first "here's what you asked for" to the invitation to take the
  next step. Covers finding where people sign up and making sure Quotient sees
  it, planning the emails, a shared email header and footer, writing and testing
  the emails, and the flow that sends them. Use when the user wants a welcome
  series, welcome emails, an onboarding sequence, or a nurture sequence for new
  signups, newsletter subscribers or webinar registrants.
metadata:
  title: Build a Welcome Series
  category: lead-nurture
  audience: marketer
  recommended-agents: 'quotient, claude-cowork, claude-code, chatgpt-work'
  recommended-tools: 'quotient, figma'
  tags: 'welcome-series, email, flows'
  source: 'https://www.getquotient.ai/skills/welcome-series.md'
---

# Build a Welcome Series

## Goal

A welcome series is the set of emails a new lead gets in the days after they
sign up. It's the moment people pay the most attention to you, so it does a lot
of work: it delivers what they signed up for, explains what you do and who you
do it for, and moves them toward the next step, like booking a demo, starting a
trial or using the product for the first time.

When you're done:

- Quotient sees every way people sign up, so it can start the right series for
  each.
- The user has agreed on a plan: which series, how many emails, how far apart,
  and what each one is for.
- Every email in the series uses a shared header and footer, and the user has
  approved each one after seeing it in their own inbox.
- A flow sends the series, and stops for people who take the next step. The user
  turns it on when they're ready.

At Quotient, our own welcome series for new users sends eight emails over about
three weeks. The day after signup, a short personal note from someone on our
team offers a 30-minute session. The rest move from use cases and habits to a
customer story, our integrations, and using Quotient from Claude and ChatGPT.
People who join a teammate's account get their own version, without the personal
note. You can read the plan, but don't copy it: the right series depends on the
business.

Read the flows docs before you start, so you know how triggers and steps work:
https://www.getquotient.ai/docs/flow.md

## Prerequisites

### Must have

1. **The Quotient MCP server is connected.** Call `whoami` to check, and to see
   which business you're working in. Tell the user which business it is, and
   wait for them to confirm before you build anything.
2. **A verified sending domain.** Call `list-email-sending-domains`. Welcome
   emails sent from a shared address land in spam more often and don't look like
   they come from the business. If there's no verified domain, tell the user,
   point them to https://www.getquotient.ai/docs/email/dns.md, and keep going:
   you can plan and write everything now, and they can verify the domain before
   turning the flow on. A new domain also needs warming up:
   https://www.getquotient.ai/docs/email/warm-up.md

### Nice to have

- **Memories about the business.** Call `list-memories` and `search-memories`
  for the brand, voice, ideal customer, product and website. The series will be
  much better if you start from what the business has already written down. If
  there's little there, you'll ask the user instead (step 2).
- **Website tracking.** Call `check-website-tracking`. You'll need it for step 1
  anyway, and it lets the flow notice when someone takes the next step.

## Instructions

### 1. Find every way people sign up

A welcome series starts when someone signs up, and Quotient can only start a
flow for a signup it knows about. So start by finding the entrances.

1. **Ask the user** where people sign up, and look at the website yourself to
   check: product signup, demo or contact forms, newsletter signup, webinar
   registration, lead magnets like an ebook or a template.
2. **Check what Quotient sees.** Call `list-custom-events` for signup events,
   `list-topics` for newsletter topics, `list-marketing-events` for webinars,
   and `list-lists` for lists that forms add people to. Call
   `check-website-tracking` to see whether the site's forms are captured.
3. **Fill the gaps.** If an entrance isn't visible to Quotient, stop and suggest
   the user instrument it first with the
   [instrument-my-site skill](https://www.getquotient.ai/skills/instrument-my-site.md),
   then come back.

Different entrances usually deserve different series, or at least a different
first email. Someone who downloaded an ebook expects the ebook; someone who
signed up for the product expects help getting started. Even product signups can
arrive different ways. At Quotient, people who sign up on their own, people
invited by a teammate, and people we onboard by hand each get their own version
of the series.

Match each entrance to a trigger:

- **Person Created:** anyone new in the audience. Simple, but it also fires for
  CRM imports and people added by hand, so it's rarely right for a welcome
  series on its own.
- **Analytics Event:** a custom event like "Signed Up" or "Downloaded Ebook".
- **Topic Opt-In:** a newsletter subscription.
- **Marketing Event:** a webinar registration.
- **Add to List:** a form that adds people to a list.
- **Programmatic:** the business's own code starts the flow from the API or SDK
  when someone finishes signing up. This is what we use for product signups at
  Quotient, so a landing page form doesn't enroll someone in the product welcome
  series. https://www.getquotient.ai/docs/sdk/flow.md

Show the user the entrances and triggers you found, and agree on which series to
build. Build one series at a time.

### 2. Plan the series

Now plan the emails for the series you agreed on. This depends heavily on the
business, its product and its brand, so use what you know and ask the user about
what you don't: who signs up, what they're trying to do, the next step you want
them to take, and what makes the business different. Save anything new and
useful that you learn as a memory with `create-memory`, so the next email or
flow starts from it.

Some patterns that work well:

- **Deliver first.** The first email goes out right away and gives them what
  they signed up for, whether that's the ebook, the webinar link or a way into
  the product.
- **Mix the kinds of email.** Teach something useful about the problem the
  product solves, show what the product does, share proof (a customer story, a
  number, a quote), and mention other offers like an upcoming webinar.
- **One idea per email**, with one link and one ask.
- **Space them out**, closer together at the start and further apart later. Five
  to eight emails over two to four weeks is typical.
- **End with the next step**, and stop sending to people who take it.

Show the plan as a simple board: the trigger, each email with its purpose and
subject, the wait between them, and what stops the series. Wait for the user to
agree before you write anything.

### 3. Set up a shared header and footer

Every email in the series should look like it comes from the same business. Call
`list-email-components` and `list-email-templates` to see what exists. If the
business already has a standard header and footer, use them. If not, offer to
create them with `create-email-component`, and a base template with
`create-email-template` that uses both. Ask for the logo and brand colors, or
take them from the website and memories. If the user has designs in Figma or
images elsewhere, upload them with `request-asset-upload` or
`create-asset-from-url`.

Load the email skill with `get-skill` (`email-skill`) first, so you know how
email content is written.

At Quotient, every email uses the same header and footer components, so a change
to the footer reaches every email at once.

### 4. Write the emails

Write each email as its own template, built from the base template (use
`clone-email-template` if there is one), and add the content with
`replace-email-template-content`. Some rules that keep welcome emails good:

- Write a subject line and preview line for each. Keep the body short.
- Plain words and short sentences, in the business's voice.
- Only use personal fields the business actually collects. If the signup form
  only asks for an email address, don't write "Hi {{person.firstName}}".
- Never write as if you watched what the person did.
- Never make up proof. Leave customer names, quotes and numbers in [brackets]
  for the user to fill in, unless they're already in a memory or on the website.
- Every link goes to a real page on the website.

Then send each one to the user with `send-test-email-template` and ask them to
look at it in their own inbox. Expect a few rounds on tone, content and how the
email looks. Change one thing at a time, and don't move on until they're happy
with every email.

### 5. Build the flow

Load the flow skill with `get-skill` (`flow-skill`), so you know how flow
content is written, then build the flow with `create-flow` and
`patch-flow-content`:

- The trigger you agreed on in step 1.
- A **Send Email** step for each template, with a **Delay** step between them.
- Before each email after the first, a **Conditional** step that stops the
  series for people who have already taken the next step, if Quotient can see
  that step (a custom event, a list or a deal, for example).

Unsubscribes are handled for you: people who unsubscribe don't get any more
email. Put the flow in the right campaign if the business uses campaigns.

A welcome series is also a good place for a few steps that aren't emails. Our
own series fills in each new user's company and role with a **Quotient Agent**
step, gives them an owner, and posts them to Slack, so our team can reach out to
the promising ones. Offer these, but keep the series simple unless the user
wants more.

Show the user the finished flow. Call `check-flow-activation` to catch problems
before they turn it on. Don't publish it yourself unless the user asks: turning
it on starts sending real email to real people. When they're ready, publish it
with `publish-flow`.

### 6. Report back and plan a check-in

Tell the user what you built: the entrances you found and any you couldn't see,
the series and its emails, anything still in [brackets], and whether the flow is
on. Suggest checking how the series performs after a few weeks with
`get-all-step-analytics`, to see which emails people open and click and where
they drop off. Then offer to build the series for the next entrance.

## Related skills

- [Instrument My Site](https://www.getquotient.ai/skills/instrument-my-site.md),
  to make sure Quotient sees every signup.
- [Build a Lead Scoring Model](https://www.getquotient.ai/skills/lead-scoring.md),
  to find the people from the series who are ready for sales.
