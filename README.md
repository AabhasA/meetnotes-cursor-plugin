# MeetNotes plugin for Cursor

Your [MeetNotes](https://getmeetnotes.com) meetings inside Cursor and Grok Bot. Ask what
was decided, read the speaker-labelled transcript, list the open action items with owners,
export the minutes as a PDF or Word file, or send the MeetNotes Notetaker into a Zoom,
Google Meet or Microsoft Teams call.

MeetNotes records meetings in the room on the phone you already own, as well as online
calls, and writes the minutes: summary, key takeaways, decisions and action items.

## What is in this plugin

One remote MCP server, `https://getmeetnotes.com/mcp` (Streamable HTTP), declared in
[`mcp.json`](mcp.json). There is no code to run and no key to paste. The plugin is a pointer
to the hosted MeetNotes service.

## Connect

1. Install **MeetNotes** from the Cursor Marketplace (in Grok Bot: **Settings → Plugins**).
2. When asked, authorize the connection. A MeetNotes page opens in your browser.
3. Sign in with the **same email you use in the MeetNotes app** and click **Allow**.
   A different email is a different account.

Sign-in uses OAuth 2.1 with PKCE. You can end the connection at any time from the
plugin settings.

Then ask, for example:

- "Use MeetNotes to find what we decided about delivery last week."
- "List the open to-dos from this week's meetings, with owners."
- "Get a Word copy of the minutes from my last meeting."

No MeetNotes account yet? The app is free to start, with 100 minutes included:
[getmeetnotes.com/download](https://getmeetnotes.com/download/).

## Tools on the MCP server

`meetnotes_get_capabilities` · `meetnotes_list_recordings` · `search` · `fetch` ·
`meetnotes_get_transcript` · `meetnotes_list_actions` · `meetnotes_export_meeting` ·
`meetnotes_import_audio` · `meetnotes_invite_notetaker` · `meetnotes_about` ·
`meetnotes_get_job`

## What it can and cannot touch

It reads the meetings your MeetNotes account can open. It changes nothing except three
things you ask for: creating an export file, importing an audio file you supply, and
inviting the Notetaker to a call (the last two use your MeetNotes minutes). It cannot
delete a meeting, change your balance or buy anything.

Privacy policy: <https://getmeetnotes.com/privacy.html>
Terms: <https://getmeetnotes.com/terms/>

## Support

<support@getmeetnotes.com> · [getmeetnotes.com/mcp](https://getmeetnotes.com/mcp/)

Published by Samsonice (Ultragames Entertainment Private Limited, trading as Samsonice).
This repository holds only the plugin wrapper (manifest, MCP pointer, logo) under the MIT
License. The MeetNotes service itself is a hosted product.
