---
name: instrument-my-site
description: >-
  Connect a website to Quotient: install the tracking pixel, record custom
  events for the conversions that matter (demo requests, signups, downloads),
  and capture a lead in Quotient every time a visitor gives their email address,
  with the marketing that brought them in attached. Use when the user wants to
  track their site, measure conversions, attribute leads to campaigns, send
  their website's leads to Quotient, or says their Quotient analytics are empty.
metadata:
  title: Instrument My Site
---

# Instrument My Site

## Goal

Quotient can only market to people it knows about and measure what it can see. This skill connects the user's website to Quotient at three levels, each building on the last:

1. **The pixel.** Page views and sessions for every visitor, tied to the email, post or campaign link that brought them in.

2. **Custom events.** The actions the marketing team cares about, like booking a demo, signing up, or using a calculator, recorded as conversions.

3. **Lead capture.** Every form that collects an email address saves the person in Quotient, so Quotient becomes the place the site's leads go, with their visits and attribution attached.

When you're done:

- Every page on the site records page views in Quotient.
- The site's key conversions are recorded as custom events, with names the user agreed to.
- Every form that collects an email address saves the person in Quotient.
- Each was tested with a real submission, and the user knows what's left to deploy.

Read the docs on on-site tracking (https://www.getquotient.ai/docs/analytics/on-site-tracking.md) and lead capture (https://www.getquotient.ai/docs/audience/lead-capture.md) before you start. This skill decides what to do; the docs have the code.

## Prerequisites

### Must have

1. **The Quotient MCP server is connected.** Call `whoami` to check, and to see which business you're working in.

2. **A way to change the website.** Most of this work happens in the site, not in Quotient. Find out how the site is built and how you can edit it:

- **Its code.** A repository you can edit, including sites made with AI app builders like Lovable, Replit, Base44, v0 or Bolt, which sync to GitHub. This is the best case.
- **A site builder** like Webflow, Framer, WordPress, Wix or Squarespace. Use the builder's own MCP server if the user has it connected (Webflow and Wix can add a site-wide script through theirs), and otherwise a browser, or walk the user through it.

If you can't change the site at all, stop and tell the user. This skill can't get them anywhere without it. Offer to write up the plan from step 3 for whoever looks after the site.

### Nice to have

- **A private API key,** if any form or signup completes on the site's server (step 4). The user creates it in Quotient under **Settings → Developers** (https://www.getquotient.ai/docs/sdk/api-keys.md) and puts it in the site's environment variables themselves. Ask them not to paste it into this conversation.

## Instructions

### 1. Check what's already there

- Call `check-website-tracking`. It says whether page views are arriving, and returns the snippet with the business's public key filled in.
- Call `list-custom-events` to see which events exist. Reuse them, and match their naming style when you add more.
- Search the site for an existing install (`quotient`, `QuotientClient`, `@quotientjs`) and for other trackers. Don't install a second copy.

### 2. Install the pixel

Install it once, the right way for the site's stack, by following the matching guide:

- Hand-built sites (static HTML, React, Next.js and the rest): https://www.getquotient.ai/docs/analytics/on-site-tracking/custom-website.md
- Webflow, Framer, WordPress, Wix and Google Tag Manager have their own pages under https://www.getquotient.ai/docs/analytics/on-site-tracking.md

Any other builder works if it lets you add a script to every page, often under a name like "custom code" or "code injection". Many builders only allow this on paid plans; if the user's plan doesn't, tell them.

The pixel tracks page changes in single-page apps on its own, so never add your own page view call. Once it's live, call `check-website-tracking` again and confirm page views are arriving.

### 3. Map the site and propose a tracking plan

Read the site's pages, forms, buttons and routes, and list the moments that matter to the marketing team. They come in two kinds, and most of the best ones are both:

- **Conversions** to record as custom events: booking a demo, signing up, starting a trial, downloading a report, finishing a calculator.
- **Lead capture**: anywhere a visitor gives their email address. Booking a demo, a gated report, a webinar registration, a newsletter form, a product signup.

At Quotient, demo bookings, our calculators, the research report and product signups are each a lead and a conversion at once. Webinar registrations and the newsletter form are leads.

Look out for signups that finish on the server: an OAuth callback, an auth library like Better Auth creating the account, or a payment webhook. They're often the most important conversion on the site, and they're easy to miss because no form on the page does the work.

Then present the plan as a table, one row per moment: the page, what the visitor does, the event name (if any), the capture method (below), and where the call goes (step 4). Name events so they're clear, easy to read, and consistent with each other and with the events the business already has, like `demo_requested` or `report_downloaded`. An event's id can never change, so get the user's approval on the names.

Pick the capture method by what the form promises:

- `identify()` saves the person. Use it for most forms.
- `subscribeToEmail()` also subscribes them to email. Use it only when the form says they'll get email. For a newsletter form, use the [newsletter skill](https://www.getquotient.ai/skills/newsletter.md), which sets up the topic and the form together.
- `registerForEvent()` registers them for a Quotient event, like a webinar, and records the registration for you.

**Stop and ask the user to approve the plan** before you change the site.

### 4. Build it

Create each new event the user approved with `create-custom-event`. Then capture each lead **where the form's data already goes**:

**The form already posts to the site's own server.** Record the lead and the event there, with `@quotientjs/server` and the private key. A lead saved on the server can't be lost to an ad blocker, which matters most for technical audiences. To keep its attribution, have the form send the browser context with its fields and fall back to the `qt_browser_context` cookie. Sending it with the form is the reliable way: at Quotient, the cookie alone didn't reach our server for about a third of webinar registrations. Our calculators and demo bookings save their leads this way.

```typescript
import { BROWSER_CONTEXT_COOKIE_NAME, QuotientServer } from "@quotientjs/server";

const quotient = new QuotientServer({
  privateKey: process.env.QUOTIENT_PRIVATE_KEY,
});

// The form adds JSON.stringify(client.getBrowserContext()) as a
// "browserContext" field. Fall back to the cookie, and treat anything
// unreadable as "no context" so a bad value never breaks the form.
function readBrowserContext(submitted, cookieValue) {
  for (const raw of [submitted, cookieValue && decodeURIComponent(cookieValue)]) {
    try {
      const context = raw ? JSON.parse(raw) : undefined;
      if (context?.version === 1) return context;
    } catch {}
  }
  return undefined;
}

// Inside the demo request handler, after the request is saved:
const browserContext = readBrowserContext(
  formData.get("browserContext"),
  cookies.get(BROWSER_CONTEXT_COOKIE_NAME)?.value,
);
const { personId } = await quotient.audience.people.identify({
  emailAddress: formData.get("email"),
  firstName: formData.get("firstName"),
  browserContext,
});
await quotient.analytics.event({
  eventType: "custom",
  customEventId: "demo_requested",
  personId,
  browserContext,
});
```

Signups that finish on the server work the same way. Follow https://www.getquotient.ai/docs/analytics/custom-events/server-side-conversions.md for them.

**The form never reaches the site's own server**, like a static site or a form that posts straight to another service. Call the method in the browser when the submission succeeds. When the form also records an event, wait for the person to be saved first:

```javascript
async function handleDemoRequest(formData) {
  await client.audience.people.identify({
    emailAddress: formData.email,
    firstName: formData.firstName,
  });
  // After identify() resolves, so the event belongs to the new person.
  await client.analytics.event({
    eventType: "custom",
    customEventId: "demo_requested",
  });
}
```

**The form belongs to a site builder or form tool** and you can't run code when it's submitted. Have it send a webhook to a Quotient flow instead. Call `get-webhook-provider-preset` for the provider (Webflow and Framer are built in), build the flow with `create-flow` (a Webhook trigger, then Upsert Person and Record Custom Event), publish it with `publish-flow`, and add its URL to the form's webhook settings. The webhook comes from the form tool rather than the visitor's browser, so the visits before the form aren't tied to the person. Use this only when the other two aren't possible.

Record an event only once the action has actually succeeded, never when the button is first clicked, and never put personal details in an event. Full details: https://www.getquotient.ai/docs/analytics/custom-events.md and https://www.getquotient.ai/docs/analytics/identifying-users.md

### 5. Test it and report back

Test on a local or preview copy of the site. Submit each form once with a test address, then confirm in Quotient:

- The person exists: call `search-people` with the test address.
- The events arrived: call `run-report-query` for `custom.events` broken down by `customEventId` over the last hour.

Stop before deploying to production; that's the user's call. Tell them what you installed, which events exist, where each form's lead is captured, and anything you couldn't do, like a form tool with no webhook.

## Related skills

- [lead-scoring](https://www.getquotient.ai/skills/lead-scoring.md): scores leads on the events recorded here.
- [welcome-series](https://www.getquotient.ai/skills/welcome-series.md): emails the leads captured here.
- [newsletter](https://www.getquotient.ai/skills/newsletter.md): a newsletter signup form and topic.
