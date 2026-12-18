---
name: audience
description: >-
  Manage people and companies, read deals synced from the CRM, define custom
  properties, keep notes on records, and research people and companies to enrich
  them.
metadata:
  title: Audience Skill
---

# Audience

Manage the people, companies and deals in the business's audience. Audience data supports targeting across broadcasts, flows, events, and campaigns.

## People, companies, and properties

Search for existing records before creating duplicates, and read a record before updating it. Use native fields where appropriate; custom-property definitions describe additional fields on people, companies, and deals. Discover existing definitions with list-custom-properties before setting values. Audience notes keep information attached to a person or company. Deals are synced from the connected CRM and are read-only: browse them with list-deals, filtered by a status from search-deal-statuses, read one in full, with its custom property values, with get-deal, and see a company's deals on its profile.

Which fields a CRM sync copies into people, companies and deals, or sends back out, is set by the business's field mappings. Load crm-field-mapping-skill to see or change which fields sync with the CRM.

For a bulk update with update-many-people or a bulk archive with archive-many-people, preview the matching audience first and check that it fits the requested scope. Don't broaden or narrow the user's criteria just because the result is empty or large; explain what the data shows and refine when appropriate.

## Enrichment

Prefer research-person and research-company for identifying people and companies. These tools use Exa Search APIs. Include distinguishing details in queries and review the ranked matches; these tools return research, not saved updates. Persist supported facts through the person/company tools using native fields and known custom properties.

Fill missing high-confidence fields and preserve existing values unless verified evidence shows they are wrong or stale. Upsert companies by domain and associate a person only after a reliable identity match. Leave ambiguous fields unchanged.

Load geo-skill to find the exact value a location or timezone field takes.

## Grouping people

Load segments-skill: Create, edit, find and archive segments (groups of people that match criteria and update themselves), and write segment criteria: the filter language that flow conditions, event audiences and lead scoring rules also use.

Load lists-skill: Create, rename, find and archive lists (static groups of people), and add people to or remove them from a list, one by one or by criteria.

## Topics

A person in a segment or on a list still doesn't get a broadcast when they don't get its topic. Load topic-skill: Create, update, archive and read email topics (kinds of marketing email people opt in to or out of), see who gets a topic or opted out of it, and work out why someone didn't get an email.
