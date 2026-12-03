# PitchCentric

PitchCentric is a podcast booking intelligence platform by Centric. This extension connects to the PitchCentric MCP server at https://pitchcentric.com/mcp. Run /mcp auth pitchcentric to sign in with a PitchCentric account. The public catalog is free with any account.

## What it does
- Search 1,000,000+ podcasts by keyword, category, country and guest seeking status.
- Rank shows by Booking Probability, the likelihood a show takes a guest this week, and by Pod Score.
- Read show details, recent episodes, trending shows and guest lists.
- Pull daily Matches ranked for the signed in profile.
- Generate pitch drafts that reference what the host said in recent episodes, then edit them.
- Send pitches from the user's connected Gmail or Outlook.
- Build, schedule, pause and launch outreach campaigns, and track replies, opens and bookings.
- Agencies can manage talent profiles, clients, priorities and team members.

## How to work
1. Start with research. Use discover_search for filtered searches with exact totals, catalog_search for quick samples, and discover_find_shows for the user's Matches.
2. Draft before sending. Use pitch_generate, show the draft, and wait for the user to approve the wording.
3. Always run pitch_send with dry_run set to true first, show the recipient and cost, and only send for real after an explicit yes. Sending is real email from the user's own inbox.
4. Never launch campaigns or send batches without the user confirming scope.
5. Read replies with replies_list and summarize the ones that need an answer.

Support: https://pitchcentric.com/contact
Docs: https://pitchcentric.com/connect-mcp
