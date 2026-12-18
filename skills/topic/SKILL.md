---
name: topic
description: >-
  Create, update, archive and read email topics (kinds of marketing email people
  opt in to or out of), see who gets a topic or opted out of it, and work out
  why someone didn't get an email.
metadata:
  title: Topic Skill
---

# Topics

A topic is a kind of marketing email, like "Product updates", that people opt in to or out of on the email preferences page. Every business has a Default topic. A broadcast's segments and lists decide who it's meant for, and its topic then drops the people who don't get that topic. Flow emails always send under the Default topic.

## Managing topics

list-topics lists the business's topics and get-topic reads one. Create one with create-topic: its name and slug can't be changed afterwards, so confirm them with the user first. update-topic changes the display name recipients see, the description and the default preference. archive-topic archives one, only when the user asks for it to be deleted or removed: an archived topic can't be picked for a new send, but broadcasts that used it still point at it, and people's choices for it are kept. People manage their own choices on the email preferences page.

## Who gets a topic

A topic's emails go to the people who opted in to it, plus everyone who hasn't made a choice when the topic's default is opted in. On a topic whose default is opted out, only people who opted in get it. list-topic-people returns either side: the people who get a topic, or the people who opted out of it.

## Why someone didn't get an email

Check the reasons in order. Their email subscription status is UNSUBSCRIBED, PENDING, REDACTED, INVALID, or NOT_SUBSCRIBED while the business has double opt-in on (otherwise SUBSCRIBED and NOT_SUBSCRIBED can both be emailed). They're suppressed: a bounce, a complaint, or a manual suppression. Or they don't get the email's topic.

Not getting a topic covers people who opted out of it and, on a topic whose default is opted out, people who never opted in. Check it with list-topic-people, searching for their email address. A broadcast's topicId says which topic it used; with no topicId, and for flow emails, it's the Default topic.

Load audience-skill to read a person's email subscription status. Load email-broadcasts-skill to read a broadcast's topic or set it.
