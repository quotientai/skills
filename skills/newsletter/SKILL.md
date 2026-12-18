---
name: newsletter
description: >-
  Start a newsletter in Quotient: a signup form on the website that subscribes
  people to a newsletter topic, a branded email template, and a recurring job
  that researches the week's news and drafts each issue for the user to review.
  Covers double opt-in, topics, writing down the newsletter's playbook,
  deliverability, and measuring opens and clicks. Use when the user wants to
  start, automate or improve a newsletter, or grow an email list.
metadata:
  title: Start a Newsletter
---

# Start a Newsletter

## Goal

A newsletter promises people something they value, usually the week's news on a subject they care about, in exchange for their email address. The subject is the business's industry or something it knows better than anyone: marketing technology, the legal industry, construction and compliance, or how AI is changing a field. Everyone who subscribes becomes part of the business's own audience. It can reach them directly, with their consent and without paying for ads, as long as it treats them with respect and doesn't spam them. Every good issue makes the business a little more trusted and a little more top of mind.

The hard part is the steady supply of content. Every week someone has to find out what happened and write about it. An agent can do most of the research and drafting, so a person only has to review and add their own perspective.

When you're done:

- A signup form on the website tells people what they'll get, and subscribes them to a newsletter topic in Quotient.
- A branded email template that every issue starts from.
- A playbook, written down where future agents and people can find it: the sources to watch, what makes a story worth including, and how the newsletter is written.
- A recurring job that researches and drafts each issue, and leaves it for the user to review. Nothing is sent without them.

At Quotient, our newsletter is a Monday roundup of AI marketing news, written as Marc, our CEO. Every Saturday a job in Quotient reads the week's news, picks five stories that help marketers do something better or faster, and drafts the email and two LinkedIn posts. Marc reviews them before anything goes out. The job's instructions point to memories that hold the editorial rules, Marc's voice and a list of mistakes it has made before.

## Prerequisites

### Must have

1. **The Quotient MCP server is connected.** Call `whoami` to check, and to see which business you're working in. Tell the user which business it is, and wait for them to confirm before you build anything.

2. **A verified sending domain.** Call `list-email-sending-domains`. A newsletter sent from a shared address lands in spam more often and doesn't look like it comes from the business. If there's no verified domain, tell the user, point them to https://www.getquotient.ai/docs/email/dns.md, and keep going: they can verify it before the first issue goes out.

### Nice to have

- **Memories about the business.** Call `list-memories` and `search-memories` for the brand, voice, ideal customer and any existing newsletter. Start from what the business has already written down.
- **Website tracking.** Call `check-website-tracking`. The signup form needs the Quotient SDK on the site. If it isn't there, the [instrument-my-site skill](https://www.getquotient.ai/skills/instrument-my-site.md) sets it up.

## Instructions

### 1. Decide what the newsletter is

Before building anything, agree with the user on the basics: the subject, who it's for, how often it goes out, and who it's from. A newsletter from a named person, like the CEO, usually reads better than one from a company. Then write a one-sentence promise for the signup form, like "A Monday roundup of AI marketing news, tools and strategies." Write down what you agree, along with the playbook in step 5.

### 2. Set up the topic

Topics are how Quotient sorts email by subject, so people can choose what they hear about. Someone tired of webinar invites can switch those off and keep the newsletter. Every broadcast is sent under one topic. Read https://www.getquotient.ai/docs/email/subscriptions.md for how topics, subscription status and double opt-in fit together.

Call `list-topics`. If there's no newsletter topic, create one with `create-topic`, with the promise from step 1 as its description, since people see it when they choose their topics. Ask the user who should get it before they've chosen: everyone, unless they opt out, or only people who opt in. "Everyone" reaches the whole audience at once, including people the business imported, so check that they actually agreed to hear from it. Change it later with `update-topic`.

### 3. Build the signup form

Build a form on the website that says what subscribers get, how often, and from whom, and asks only for an email address (a name is optional). Put it where readers already are: a newsletter page, the blog, the footer.

When the form is submitted, call `subscribeToEmail()` from the Quotient SDK with the newsletter topic's slug in `topics`. It subscribes the person, opts them in to the topic, and ties their later visits to them. Don't use `upsert()`, which skips the business's opt-in settings. At Quotient, the form on our newsletter page does exactly this with the `newsletter` topic. A plain HTML form looks like this, with `client` from `QuotientClient.init()` in the site's tracking tag:

```html
<form id="newsletter-form">
  <input type="email" name="email" placeholder="you@example.com" required />
  <button type="submit">Subscribe</button>
</form>

<script>
  const form = document.getElementById("newsletter-form");

  form.addEventListener("submit", async (event) => {
    event.preventDefault();
    const emailAddress = new FormData(form).get("email");

    const { confirmationRequested } =
      await client.audience.people.subscribeToEmail({
        emailAddress,
        topics: ["newsletter"],
      });

    form.innerHTML = confirmationRequested
      ? "<p>Check your inbox to confirm.</p>"
      : "<p>Thanks for subscribing!</p>";
  });
</script>
```

Read these for the details:

- https://www.getquotient.ai/docs/audience/lead-capture.md for adding the tracking tag and turning a site's forms into people in Quotient.
- https://www.getquotient.ai/docs/analytics/identifying-users.md for how a signup ties a visitor's activity to them.
- https://www.getquotient.ai/docs/sdk/audience.md (see "Subscribe to Email") for every option `subscribeToEmail()` takes.

**Double opt-in.** With double opt-in on, a new subscriber gets a confirmation email and is only subscribed once they click Confirm. It keeps typos and fake signups out of the list, which protects deliverability, and gives the business a record of consent. Some countries' laws effectively expect it. `subscribeToEmail()` returns `confirmationRequested`, so the form can tell people to check their inbox. Double opt-in is turned on and customized in Quotient under **Settings → Email Settings → Double Opt-In**, which you can't change from here. Ask the user whether it's on, and recommend it.

Submit the form yourself with a test address, and call `list-topic-people` to check the person landed in the topic. A short welcome email for new subscribers is a good idea too; the [welcome-series skill](https://www.getquotient.ai/skills/welcome-series.md) builds one with a Topic Opt-In trigger.

### 4. Make the template

Every issue should look the same: branded, easy to read on a phone, and good in both light and dark mode. Load the email skill with `get-skill` (`email-content-skill`) first, so you know how email content is written.

Call `list-email-components` and `list-email-templates`. If the business has a standard header and footer, use them; if not, create them with `create-email-component`. Then create a newsletter template with `create-email-template`: the header, a short intro from the author, a repeating block for each story, a sign-off and the footer. Fill it with realistic sample content rather than lorem ipsum, and send it to the user with `send-test-email-template` to look at on their phone and their computer. Iterate until they like it.

At Quotient, each story is a card: an image from the source article, a headline linked to the source, a short summary, a concrete thing to try, and a line of Marc's opinion set off with an orange border.

### 5. Write down the playbook

The job that drafts each issue is only as good as its instructions. Work them out with the user and write them down somewhere future agents and people can find them. We recommend Quotient memories (`create-memory`), which both Quotient's agent and the user's own agent can read, but a doc the team already shares works too. Cover:

- **Sources.** Where the news comes from: trade publications, other newsletters, official blogs and changelogs, newspapers, and people worth following on X or LinkedIn. Grok Bot can read X directly, which helps if a lot of the industry's news breaks there.
- **What makes the cut.** How many stories an issue has, and what earns one a place. Ours asks what changed, which task it helps with, what the reader could try, and whether the evidence holds up. Funding news and vague trend pieces don't make it.
- **Voice.** Who it's from, their perspective, how long each part is, and words and habits to avoid.
- **Known mistakes.** Keep a list of things to watch for, and add to it every time an issue needs fixing. Ours lists broken image sources, garbled characters and em dashes.

Before you set up the job, draft one issue together using the playbook, and ask the user what they'd change. Expect several rounds on which stories they pick and how they write about them. Update the playbook as you learn (`update-memory` for memories).

### 6. Set up the recurring job

Now put the drafting on a schedule. Each run should read the playbook, research the period since the last issue, pick the stories, read the template with `get-email-template`, and create the issue as a draft broadcast with `create-email-broadcast`, starting from the template's content and sent under the newsletter topic. The template itself stays as it is, ready for next time. Then it sends a test with `send-test-email-broadcast` and lets the user know it's ready for review. It never schedules or sends the broadcast itself.

There are two places the job can run. Ask the user which they prefer:

- **In Quotient.** Load the jobs skill with `get-skill` (`agent-job-skill`), then create a job with `create-agent-job`, a schedule a day or two before the issue goes out, and instructions that point to the playbook. This is what we do. It works whatever agent the user has. Read https://www.getquotient.ai/docs/working-with-ai/jobs.md for how jobs work.
- **In the user's own agent**, if it can run scheduled tasks (Claude, ChatGPT, Grok Bot and other assistants can). Write the task so it connects to Quotient, reads the same playbook and creates the draft the same way. This suits users who already follow the news in that agent, or want its access to particular sources.

Load the broadcasts skill with `get-skill` (`email-broadcasts-skill`) so you know how broadcasts and their audiences work. If the business uses campaigns, make one for the newsletter with `create-campaign` and give it to the job and each issue, so every issue is kept together. Run the job once while the user watches, and fix the instructions until the draft is one they'd send.

### 7. Look after deliverability

Inbox providers watch new senders closely. A brand new domain that suddenly emails thousands of people looks like spam. If the domain is new, or the list is much bigger than anything the business has sent to before, start with the most engaged subscribers and grow each send gradually: https://www.getquotient.ai/docs/email/warm-up.md. Send on a steady schedule, make it easy to unsubscribe (Quotient adds the link and handles unsubscribes), and don't add people to the newsletter who didn't ask for it.

### 8. Report back and plan a check-in

Tell the user what you set up: the topic, the form and where it is, the template, where the playbook lives, the job and when it first runs, and anything they still need to do, like turning on double opt-in or verifying the domain.

Suggest checking in after a few issues. Use `run-report-query` for sends, unique opens and unique clicks broken down by email broadcast, and `list-topic-people` to see how the list is growing. Stories that get clicked tell you what the audience cares about; feed that back into the playbook.

## Related skills

- [Instrument My Site](https://www.getquotient.ai/skills/instrument-my-site.md), to put the Quotient SDK on the website.
- [Build a Welcome Series](https://www.getquotient.ai/skills/welcome-series.md), to welcome new subscribers.
