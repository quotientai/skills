---
name: event
description: >-
  Plan and manage marketing events, participants, meeting integrations,
  registrations, attendance, and event analytics.
metadata:
  title: Event Skill
---

# Events

Plan and manage webinars, workshops, conferences, dinners, and other marketing events for the business. Events track participants, registrations, attendance, and performance.

## Finding events

Use list-marketing-events to browse events by type, owner, campaign, or when they start and end. Use search-marketing-events to find an event someone names or describes. Read an event with get-marketing-event for its description, location, meeting and participant count.

## Planning

Before creating an event, check that it doesn't already exist. Create it with create-marketing-event, with a useful description from the information available. Match its depth to the request: include relevant agenda, speakers, logistics, promotion, human tasks, and budget information when known or requested. Don't invent dates, venues, costs, audiences, or ROI projections, and don't require all of these to create an event. User preferences override planning defaults. Load campaign-skill to follow its plan-first checkpoint before creating assets for a broader campaign.

Change an event's name, time, description, location or owner with update-marketing-event, passing only what changes. Use archive-marketing-event only when the user wants the event cancelled or deleted.

## Meeting integrations

Check which platforms are connected with get-available-meeting-platforms. Create a meeting (create-event-meeting) or webinar (create-event-webinar) for an event on a connected platform. Find meetings that already exist on the platform with list-provider-meetings or list-provider-webinars. Connect an existing one to an event with connect-event-meeting. Import one as a new event with import-meeting-as-event.

Use connected platforms for integrations. When none are connected, create a MANUAL event; suggest connecting Zoom or Webex when useful. Don't claim an integration is available before get-available-meeting-platforms says it is connected.

## Registrations and attendance

Pull registrations from the platform with sync-event-registrations. Pull who actually attended with sync-event-attendance. A sync runs in the background and returns a job id; check it before reporting results. Don't mark someone as attended merely because they registered. Read a sync's progress with get-event-sync-job.

## Participants

List who takes part with list-event-participants, filtered by status or by name and email. Add people by id with attach-people-to-event; adding someone who was removed restores them. Change someone's status with update-event-participant. Remove people with detach-people-from-event. Participation statuses are INVITED, REGISTERED, ATTENDED, NO_SHOW, and CANCELLED; use the status supported by the actual information rather than assuming registration or attendance.

Each participant has a source (where they came from, such as Luma or Meta lead form) and a channel (how they got onto the event, which Quotient sets). When the user says where the people you're adding or importing came from, pass it as source. Sources are kept exactly as written, so first check the sources the event's participants already use (registrationSource in the participant list) and reuse a matching spelling. Leave source out if you don't know it; never guess one.

To add or remove everyone a selection of saved segments, lists and inline filters matches, use attach-people-to-event-from-audience or detach-people-from-event-from-audience; the change runs as a background job, so tell the user it has started. Read a bulk job's progress with get-event-participant-job. cancel-event-participant-job stops one that hasn't finished.

Where create-event-attendee-upload and attach-people-to-event-from-upload are offered, they import an attendee CSV: get an upload URL with the first, PUT the file there, then import it with the second.

For geographic targeting, distinguish a person's location from their company's. If person location is incomplete, company location can be a useful proxy, but explain that substitution rather than silently treating headquarters as where someone lives.

## Analytics

Start with get-event-overview for an event's participant counts and latest signups. get-event-engagement-metrics reports engagement and attendance rates; get-event-time-series-metrics reports activity by day; get-event-conversion-metrics reports what participants did after the event; get-event-comparative-metrics compares events with each other.

To answer where an event's registrants came from, run a report on marketingEvent.uniqueRegistrants broken down by the registrationSource dimension and filtered to the event, adding registrationChannel when the user asks how people signed up. Don't use the utm dimensions for this: they only cover people who signed up on the website.

## Campaigns

A marketing event can be a deliverable of a campaign. When the work is for a campaign or one of its tasks, do this first: Load campaign-skill to read the campaign's brief and move a task through its statuses as you work.

Link the marketing event to its task by passing `taskId` to the create tool. One-off deliverables don't need a campaign or task.

## Audience criteria

The tools that add or remove everyone matching an audience take segment criteria. Load segments-skill to read the filters and operators criteria can use.
