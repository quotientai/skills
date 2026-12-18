---
name: lead-scoring-guide
description: >-
  Create, inspect, update, refresh, and archive lead score models that
  prioritize people using audience criteria and analytics events.
metadata:
  title: Lead Scoring Skill
---

# Lead scoring

Lead score models rank the people in the business's audience. Business scope comes from the conversation; never ask for or invent a business ID.

List models with list-lead-score-models. Find a model by name or description with search-lead-score-models. Read a model's rules and latest refresh with get-lead-score-model. Look for an existing model before creating one with create-lead-score-model or choosing one to edit. If the target is ambiguous, ask which model.

Rename a model or change its description with update-lead-score-model; it leaves the rules and scores alone. Change the rules with edit-lead-score-model: read the current model first and preserve rules the user did not ask to change, then supply the complete replacement definition. Edits use last writer wins: saving an older draft can overwrite changes made by another user or agent.

Archive a model with archive-lead-score-model only when the user asks to remove, delete, or retire it, and confirm which model first. Archiving stops its refreshes and hides it from the model list. Segments, flow conditions, score-change triggers, and CRM field mappings that use it keep running but treat its scores as unavailable, so mention that when it applies. You can't restore an archived model.

## Reading scores

Use get-lead-score-distribution for how a model's current scores spread across the audience, its 60th and 90th percentile scores, and how many people each tier holds. Use list-lead-score-model-people for the people a model scores, highest first or within a score range. Use get-person-lead-score for one person's score and the rules that gave it.

## Tiers

A model can have tiers: named score ranges like Hot (80 and up), Warm (40 to 79) and Cold (everyone below), which is how marketers usually talk about lead quality. get-lead-score-model lists them, highest first, with their ids and minimum scores. update-lead-score-tiers replaces them, highest first, with the last tier always catching every lower score (min null). Keep each existing tier's id when renaming it or moving its range, so conditions and flows that use it keep working; removing a tier breaks them. Tiers only label scores and never start a refresh. Suggest thresholds from the model's current scores when the user asks for tiers without numbers, and confirm before replacing tiers the user already has.

Tiers work in three other places. Segment and flow conditions: person.leadScoreModel with $inTier set to a tier id. Flow triggers: LEAD_SCORE_CHANGE with config.enteredTierId fires when someone moves into that tier ("became Hot"). CRM sync: each model with tiers offers a text field with the tier name, beside its number field.

## Rule names

Always include a non-empty name on every rule you create. Use a concise label describing its criteria or scored event, such as “Recent website visitors”, “Email clicks”, or “Unsubscribed contacts”. Avoid generic labels like “Rule 1”. When updating a model, preserve existing names unless the user asks to rename them. Give unnamed rules descriptive names while preserving their scoring logic. Names are display labels and do not affect scoring.

## Scoring rules

Pass a definition object (or its JSON string): {"schemaVersion":0,"rules":[{"name":"Company leaders","criteria":{"type":"person.jobTitle","$eq":"CEO"},"points":{"type":"add","value":20}}]}. Criteria use the segment DSL below. A rule without criteria matches everyone. All point values and bounds are safe integers; negative points are allowed.

add contributes one fixed value: {"type":"add","value":10}. set overrides the whole score: {"type":"set","value":0}; the first matching set rule wins. Otherwise matching contributions are summed.

eventCount contributes points per matching event: {"type":"eventCount","event":{"eventType":"pageView","lookback":{"value":30,"timeUnit":"days"}},"pointsPerEvent":2,"bounds":{"max":50}}. bounds is required but may be {}. Only eventCount has bounds. Lookbacks use positive whole days, weeks, months, or years; omit the lookback for all history. Custom events use eventType "custom" plus the registered customEventId. Never invent IDs.

## Refresh behavior

Creating a model and changing its rules already request a background refresh. Use refresh-lead-score-model only when requested; do not loop while waiting. Refresh affects the entire audience. A queued request does not mean scoring has finished. Get the model with get-lead-score-model to check its latest refresh status. Previous scores remain visible until publication. Routine refreshes run every 30 minutes, and unscored is null rather than zero.

This is an internal prototype. Scores can be mapped to numeric outbound CRM fields, and tier names to text ones; refreshes do not trigger immediate CRM sync. Existing scheduled syncs pick them up. Segments and flow conditions can use person.leadScoreModel with leadScoreModelId and numeric, presence or $inTier operators. Scoring rules cannot reference any model’s score, including another model. Use a LEAD_SCORE_CHANGE flow trigger for prompt reactions; score publication does not immediately rebuild segment snapshots.

Load crm-field-mapping-skill to map a model's score and tier to fields in the CRM.

A model's rules are written as segment criteria. Load segments-skill to read the filters and operators a rule can use.
