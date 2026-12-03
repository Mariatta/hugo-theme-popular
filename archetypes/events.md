+++
title = "{{ replace .Name "-" " " | title }}"
# The event's date & time. Upcoming vs past is decided by this. Write it
# without a UTC offset (no "-07:00" or "Z" on the end), so every page and the
# calendar feed agree on the day.
date = {{ now.Format "2006-01-02T15:04:05" }}
# Runs over several days? Set the last day (inclusive). The event then shows
# its whole span and stays under "Upcoming" through the end of that day.
# endDate = 2026-06-07
description = ""
image = ""
tags = []

time = "6:00 – 8:30 PM"

# Venue: either reference a venue page (content/venues/<slug>.md) to inherit
# its name, address and arrival notes…
venueRef = ""
# …or fill the flat fields for a one-off venue. Leave both empty (or set
# venueWanted = true) to show the "Venue wanted" badge.
venue = ""
address = ""

# Check-in instructions, e.g. "Bring your registration email (print or phone)
# and photo ID."
checkin = ""
# Venue-specific arrival notes, e.g. "Buzz 204 at the side door; elevator to
# level 2." Overrides the venue page's own notes when both exist.
venueNotes = ""

# Speakers: reference speaker pages (content/speakers/<slug>.md) for full
# profile cards, or use the plain `speaker` string for a one-liner.
speakers = []
speaker = ""

rsvp = "https://example.com/rsvp"

# Online meeting link (Zoom, Meet, Jitsi, ...). Shows a "Join online" button
# and goes into the calendar feed, so it lands in subscribers' calendars.
# PUBLIC: anyone can read it on the event page, in the .ics feed, and in this
# file if the repo is public. Use a link with a waiting room or passcode, or
# leave this empty and send the link to RSVPs privately.
# joinUrl = "https://example.com/meeting"

# Still being planned: shows a "Planning" badge instead of "Confirmed", and
# hides the RSVP button until you remove this, even with `rsvp` filled in.
# planning = true

draft = true
+++

Describe the event here.
