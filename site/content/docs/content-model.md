+++
title = "Content model"
type = "docs"
weight = 30
eyebrow = "Docs"
lead = "The front-matter fields for every content type. Identical across Hugo (TOML) and Astro (YAML, zod-validated), content moves between the two freely."
+++

{{< fwswitch >}}

## Blog posts

`title`, `date`, `description`, `image`, `tags[]`, plus authorship (see below) and an optional `speaker` block (name, title, photo, bio) for recap posts.

## Authors

Posts support three levels of authorship, mix and match:

1. **Simple byline**: `author = "Nadia"` (plain text, no page).
2. **Author profiles**: create `authors/<slug>` entries (name, `role`, `photo`, `bio`, `website`, `social[]`), then reference them from posts: `authors = ["nadia", "tom"]`. Bylines link to the author's profile page, which shows their bio card and everything they've written.
3. **Guest authors**: one-off writers who don't need a profile page: an inline `guestAuthors` list on the post (same fields as a profile). They get a "Guest" badge and a full bio card at the end of the post.

{{% fw "hugo" %}}
```toml
authors = ["nadia"]

[[guestAuthors]]
  name = "Wren Alvarez"
  title = "Guest writer · reef keeper"
  photo = "images/wren.png"
  bio = "Keeps a 90-gallon reef."
  website = "https://example.com"
```
{{% /fw %}}

{{% fw "astro" %}}
```yaml
authors: ["nadia"]
guestAuthors:
  - name: "Wren Alvarez"
    title: "Guest writer · reef keeper"
    photo: /images/wren.png
    bio: "Keeps a 90-gallon reef."
    website: https://example.com
```
{{% /fw %}}

## Events

`title`, `date` (the event's start, decides upcoming vs past automatically), `description`, `image`, `tags[]`, `time`, `rsvp`, `joinUrl` ([online events](#online-events-and-join-links), and read the warning there), and `venueWanted = true` for a "Venue wanted" badge.

Write `date` and `endDate` without a UTC offset: `2027-01-16` or `2027-01-16T18:00:00`, not `2027-01-16T18:00:00-07:00`. With an offset the day can shift by one, and the Hugo and Astro themes then show different days.

**More than one day:** add `endDate`, the last day (inclusive), for a weekend away, a camp or a conference. The event then shows its whole span ("Sat – Sun" over "Jun 6 – 7" in the events list), stays under Upcoming through the end of the last day (counted in UTC, so west of UTC it moves to Past on the evening of the last day; in Hugo, set `timeZone` in `hugo.toml` to count in your own), and lands in subscribers' calendars as an all-day block across those days. `time` is still shown as you wrote it, so say what it means: "9:00 AM – 4:00 PM each day". To lay out what happens on which day, give each entry in `talks` its own `date` and `time`, and the event page groups them under a heading per day, with any undated entries first. A `date` outside the event fails the build, so a typo cannot quietly misfile a session. Not running talks? Rename the heading with the `talks` string: "Sessions", "Drives", "Workshops".

{{% fw "hugo" %}}
```toml
date = 2027-01-16
endDate = 2027-01-17
time = "9:00 AM – 4:00 PM each day"

[[talks]]
title = "Guided low-tide walk"
date = 2027-01-16
time = "9:30 AM"

[[talks]]
title = "Sunrise sea star count"
date = 2027-01-17
time = "7:30 AM"
```
{{% /fw %}}

{{% fw "astro" %}}
```yaml
date: 2027-01-16
endDate: 2027-01-17
time: "9:00 AM – 4:00 PM each day"
talks:
  - title: "Guided low-tide walk"
    date: 2027-01-16
    time: "9:30 AM"
  - title: "Sunrise sea star count"
    date: 2027-01-17
    time: "7:30 AM"
```
{{% /fw %}}

**State:** an event row carries one badge. `cancelled = true` shows "Cancelled", `planning = true` shows "Planning", a missing venue shows "Venue wanted", and everything else shows "Confirmed", in that order. Use `planning` for an event that is on the calendar but not nailed down yet: it also hides the RSVP button everywhere, including the home page, so you can fill `rsvp` in ahead of time and have it appear the moment you drop the flag. A cancelled event hides the RSVP button too.

**Where:** either `venueRef = "slug"` pointing at a [venue page](#venues) (inherits its name, address and arrival notes), or the flat `venue` + `address` fields for a one-off location.

**Who:** either `speakers = ["slug"]` referencing [speaker profiles](#speakers) (rendered as bio cards, multiple supported), or the plain `speaker` string for a one-liner.

**Getting in:** `checkin` ("Bring your registration email, print or phone, and photo ID.") and `venueNotes` ("Buzz 204 at the side door; elevator to level 2.") render in a "Before you arrive" box on the event page; `venueNotes` overrides the venue page's own notes.

{{% fw "hugo" %}}
Set `buildFuture = true` in your `hugo.toml`. Upcoming events have a future `date`, and without it Hugo treats that as a future publish date and drops them from the build.
{{% /fw %}}

### Online events and join links

`joinUrl` is the meeting link for an online or hybrid event (Zoom, Google Meet, Jitsi, a livestream). It adds a "Join online" button to the event page and goes into the [calendar feed](/docs/configuration/#calendar-feed-ical), so it shows up inside the event in subscribers' calendars: in the description, and as the location when the event has no physical venue. While `planning = true` the built site leaves it out, page and feed alike, and a cancelled event never shows it. That keeps it off the site, not out of sight: your content file is as public as your repository, so on a public repository the link is readable from the moment you commit it, planning or not. Pair it with `online = true` for the [structured data](/docs/seo/).

Use the whole link, copied from your meeting app and starting with `https://`. A web link opens in a new tab. App links (`zoommtg://`, `msteams:`, `tel:`) are kept as written, and a page on your own site works as a path (`/watch/live/`); both open in the same tab. An empty `joinUrl` means no link. The build stops with a message on a link with neither a scheme (`https://`, `zoommtg:`) nor a leading `/` (`meet.google.com/abc-defg` would otherwise point at a page on your site), a link with a space or an invisible character in it (paste the passcode somewhere else), a link with a backslash, a link split over two lines, or a `javascript:`, `data:` or `vbscript:` link.

{{% callout tone="warn" title="A join link here is public" %}}
Anyone can find a `joinUrl`, not just people who RSVP'd. It is in the event page's HTML, in `/events/calendar.ics` (which anyone can fetch, subscribed or not, and which calendar services cache), in search engines that crawl either one, and in your content file, so it is also in your repository's history if the repository is public. It also stays on the event page after the event is over, for as long as the page exists, so a recurring meeting room linked from last month's event is still findable. Deleting it later does not take it back from calendars that already synced it or from git history.

Only use `joinUrl` for a link you would be fine posting publicly. For anything else, turn on your meeting tool's protections (a waiting room, a passcode, sign-in required), or leave `joinUrl` out and send the link to registered attendees through your RSVP tool. If your repository is public, `planning = true` is not a way to keep a link private until the day.
{{% /callout %}}

{{% fw "hugo" %}}
```toml
online = true
joinUrl = "https://example.com/meeting/123"
```
{{% /fw %}}

{{% fw "astro" %}}
```yaml
online: true
joinUrl: "https://example.com/meeting/123"
```
{{% /fw %}}

## Organizers

`title` (name), `weight` (ordering), `role`, `photo`, `description` (card bio), `social[]`. Each organizer gets a profile page (linked from their card) showing the bio card and any page body.

## Speakers

Speaker profiles live in `content/speakers/` with the same fields as authors: `title` (name), `role`, `photo`, `bio`, `website`, `social[]`. Each speaker gets a profile page listing every session they've led; events reference them with `speakers = ["slug"]`.

## Venues

Venue pages live in `content/venues/`: `title` (name), `address`, `photo`, `notes` (arrival instructions like a buzzer code, inherited by every event held there), `accessibility`, `website`. Each venue page lists the events it has hosted; events reference one with `venueRef = "slug"`.

## Importing content

Events, speakers and venues can be bulk-imported from **Sessionize** or from a **spreadsheet** with one command each, cross-references included. See [Importing content](/docs/importing/).

## Sponsors & other directories

The organizers layout is a general-purpose "people/partner directory", a photo-card grid built from a content section. You can reuse it for any list your community keeps:

{{% fw "hugo" %}}
Create a new section and point it at the organizers layout with `type`:

```toml
# content/sponsors/_index.md
+++
title = "Our sponsors"
type = "organizers"
eyebrow = "Sponsors"
lead = "The organizations that keep our events free."
+++
```

Then add one file per sponsor (same fields as organizers: `role`, `photo`, `description`, `social`, `weight`) and link `/sponsors/` from your menu or About page; use the photo slot for a logo. (Speakers and venues no longer need this trick, they're first-class content types above.)
{{% /fw %}}

{{% fw "astro" %}}
Copy the organizers pattern: duplicate the `organizers` collection in `src/content.config.ts` under a new name (e.g. `sponsors`), add `src/content/sponsors/*.md`, and copy `src/pages/organizers/[...page].astro` to a new route, swapping the collection name and header text.
{{% /fw %}}

## Docs pages (handbook / runbooks)

Long-form pages with an auto-generated scroll-tracking table of contents from your `##` headings. Use the callout and checklist components inside. Every `##` and deeper heading (here and in any markdown body) shows a `#` on hover that links straight to that section, so you can send someone to `/docs/cfp-guide/#review-process` rather than to the whole page.

{{% fw "hugo" %}}
Set `type = "docs"` in front matter; write callouts/checklists with the theme's shortcodes.
{{% /fw %}}

{{% fw "astro" %}}
Put the file in `src/content/docs/` as MDX; import `<Callout>` and `<Checklist>`.
{{% /fw %}}

## Plain pages

About, code of conduct, get-involved: `title`, `eyebrow`, `lead` + prose.

## Nested pages and back links

A page inside a section directory (`content/about/financials.md`, or on Astro
`content/pages/about/financials.mdx`) renders a back link to its parent
section. The link text is the parent's title, or its optional `shortTitle`
front-matter field when the full title is long:

```toml
# content/about/_index.md   (Astro: content/pages/about.mdx)
title = "About Our Community and How We Run It"
shortTitle = "About"
```

Root-level pages have no parent and show no back link.

## Venue access & logistics

Venue pages accept optional inclusion fields, rendered as a "Getting there &
access" section (omitted entirely when none are set):

- `wheelchair` (true/false): shows a "Wheelchair accessible" badge, on the
  venue page and on every event held there.
- `transit`, `parking`: short lines.
- `access`: a freeform note, the catch-all for washrooms, elevators, a quiet
  space, childcare, or a scent policy.

The spreadsheet importer has matching columns (see [Importing](/docs/importing/)).
