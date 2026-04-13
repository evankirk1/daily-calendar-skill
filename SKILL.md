---
name: daily-calendar
description: Fetch today's calendar events and send a summary to my personal Slack channel
allowed-tools:
  - mcp__gcal-symmetry__list_events
  - mcp__gcal-symmetry__get_event
  - mcp__gdrive-symmetry__fetch_file
  - mcp__slackgusto__search
  - mcp__slackgusto__send_message
  - mcp__gleangusto__search
  - WebFetch
---

# Daily Calendar to Slack

Fetch my calendar events for today and send a formatted summary to my personal Slack channel.

## Instructions

1. Get today's date and calculate the next business day (Monday-Friday). If today is Friday, Saturday, or Sunday, the next business day is Monday.
2. Use `mcp__gcal-symmetry__list_events` to fetch all events for the next business day. Indicate whether each event is a recurring meeting or a one-off meeting.
3. For each event, use `mcp__gcal-symmetry__get_event` to get full event details including description and attachments. For any Google Drive attachments or hyperlinks, use `mcp__gdrive-symmetry__fetch_file` to access the document content. For non-Google Drive links, use `WebFetch` to retrieve the content. Include a brief summary of what each document/link contains.
4. For each meeting event, use `mcp__slackgusto__search` to search for any Slack discussions related to the meeting topic from the past 7 days. If relevant discussions are found, include a brief summary of what was discussed. If nothing relevant is found, skip this for that event.
5. For each meeting event, use `mcp__gleangusto__search` to identify the top 1-2 things the meeting organizer/key attendees have been working on over the past 7 days. Focus on anything relevant to sales — customer deals, pipeline movement, revenue targets, cross-functional asks of the sales team, product changes that affect how sales positions Symmetry, or AI initiatives being applied to or within the sales organization. Provide a short summary if relevant items are found.
6. For each meeting event, based on the agenda, attachments, Slack discussions, and organizer context gathered above, suggest 1-2 thoughtful questions Evan (Head of Sales) could ask to add the most value. Focus on questions that surface revenue or pipeline implications, clarify cross-functional dependencies that affect the sales team, push on deal timelines or customer commitments, or help prioritize what sales should be doing differently.
7. Format the events into a readable Slack message with:
   - All-day events listed first
   - Timed events in chronological order with times in Mountain Time
   - Location information where available
   - For events with attachments/links, include a brief summary of the content
8. Send the formatted message to Slack user `U02DZFTE92T` (Evan Kirk) using `mcp__slackgusto__send_message`

## Configuration

- **Slack User ID**: `U02DZFTE92T` (Evan Kirk — send as a DM)
- **Timezone**: America/Phoenix (Mountain Time, no DST)
