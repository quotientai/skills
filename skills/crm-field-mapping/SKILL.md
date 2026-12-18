---
name: crm-field-mapping
description: >-
  See and change which Quotient fields sync with which fields in HubSpot,
  Salesforce or Attio, and which way, including sending lead scores to the CRM.
metadata:
  title: CRM Field Mapping Skill
---

# CRM field mappings

A field mapping links one Quotient field to one field in the business's CRM (HubSpot, Salesforce or Attio) and says which way the value syncs. Every sync applies every mapping to every record of that kind. Business scope comes from the conversation; never ask for or invent a business ID.

A mapping is named by its key: providerId (the CRM), objectType (PERSON, COMPANY, DEAL or USER), providerObjectType (the CRM object, like Contact or Lead), quotientFieldId and providerFieldId. It has no id. Beside the key it carries a direction, a dataType and the CRM's providerDataType.

## Reading

List what already syncs with list-field-mappings, filtered by CRM, kind of record or direction. Read one mapping by its key with get-field-mapping. Always list before you add or archive, so you don't duplicate a mapping or archive the wrong one.

Find the fields a mapping can use with list-mappable-fields. Call it twice: kind internal for Quotient's fields (built-in fields, custom properties and, for people, lead score fields), and kind provider for the CRM's fields, read live from the CRM. Take every id, object and type from these results; never guess a CRM field's API name. If the provider call fails, the CRM isn't connected or its connection broke, and a new mapping wouldn't sync anyway: save nothing, and tell the user to reconnect it under Integrations.

## Directions

- OUTBOUND writes Quotient's value into the CRM field for every synced record. It changes data the customer's sales team works from.
- INBOUND writes the CRM's value into the Quotient field, overwriting what Quotient has.
- BIDIRECTIONAL does both.

## Writing

Writes change live data on every sync, so before any write, tell the user exactly which mappings you'll add, change or archive (field on each side, CRM object and direction) and wait for them to agree. Skip the question only when the user already named the exact mappings and told you to go ahead.

Add or change mappings with upsert-field-mappings, one CRM per call. A mapping with an existing key gets the new direction and types; an archived one comes back. Mappings you don't pass are left as they are. Pick a dataType that matches both fields, as list-mappable-fields reports them. To change the direction of a mapping that already exists, send its key and types back from list-field-mappings with the new direction; there's no need to list the fields again.

Remove mappings with archive-field-mappings, by their keys from list-field-mappings. It's all or nothing: if one key doesn't match a live mapping, nothing is archived. Archived mappings stop syncing at once, and adding the same key again restores one. There is no way to clear a whole CRM at once; archive mapping by mapping.

## Rules every write follows

- Email subscription status and manual suppression are managed in Quotient. They can only go OUTBOUND to a custom CRM field (status as text, suppression as a checkbox), never inbound and never into the CRM's own opt-out field.
- Lead score fields only go OUTBOUND, onto people: a score to a number field and a tier to a text field. They exist only while lead scoring is on and the model is active. In Salesforce, people live on both Contact and Lead, so map each.

A write that breaks a rule saves nothing and says which mapping broke which rule. Fix those mappings and send the whole write again.

## Related

Load lead-scoring-skill to build or read the lead score models whose scores and tiers you map. Load audience-skill to read or create the custom properties a mapping can use.
