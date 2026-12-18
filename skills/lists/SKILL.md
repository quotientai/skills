---
name: lists
description: >-
  Create, rename, find and archive lists (static groups of people), and add
  people to or remove them from a list, one by one or by criteria.
metadata:
  title: Lists Skill
---

# Lists

A list has static membership: people are on it until they are taken off. If the user asks for a list, create a list even when they provide criteria for its initial members. Give a list a descriptive name and description.

Find a list by name with search-lists, or browse them all with list-lists; get-list reads one. Create one with create-list, or with upsert-list when it may exist already. Rename one or change its description with update-list, and archive it with archive-list.

Add and remove named people with attach-people-to-list and detach-people-from-list. To add or remove everyone who matches criteria, use attach-people-to-list-from-audience and detach-people-from-list-from-audience: preview the matching audience first with count-audience-members and check that it fits the requested scope. Don't broaden or narrow the user's criteria just because the result is empty or large; explain what the data shows and refine when appropriate.

Load segments-skill to write the criteria those tools take, or to save a group that updates itself.
