# Tom Robinson — UGC Portfolio

One self-contained page. All content lives in the `PROFILE` object near the top of the
`<script>` block in `index.html`. Nothing else needs touching to update the site.

```
index.html          the whole site
assets/img/         hero-run.jpg, hero-golf.jpg, hero-travel.jpg   (hero panels + video posters)
                    portrait-01/02/03.jpg                          (the three portraits)
                    showreel-golf.jpg, showreel-travel.jpg         (showreel posters)
                    kitbrix-hero.jpg, creayate.jpg                 (client film posters)
                    still-golf-sim/-2.jpg, still-travel-1/2.jpg    (the stills beside each showreel)
assets/video/       hero-golf-2.mp4, hero-travel-2.mp4             (hero panels)
                    showreel-golf-3.mp4, showreel-travel-3.mp4     (golf + travel showreels)
                    kitbrix-hero.mp4, creayate.mp4                 (the two client films)
assets/logos/       kitbrix.png (white on transparent)
                    creayate-sachet-2.png (the sachet plus their wordmark - see "Brand marks")
originals/          untouched camera files and delivered masters, git-ignored
```

---

## How to update this

Open `index.html`, find `const PROFILE = {`, and edit. Save, refresh, done.

### Sections, and how they are numbered
`work:` holds the video sections — currently `fitness` (03), `golf` (04) and `travel` (05).
Everything after them (Brands, Rates, Contact) numbers itself from however many work
sections there are, so you can add a fourth or drop one and the nav, rail, drawer and
section headings all renumber on their own. Just keep each block's own `num` in step.

The Results section is off the page for now. Its CSS is still in `index.html` (marked
"dormant"); to bring it back, restore a `results:` object in `PROFILE`, put `renderResults()`
back into `build()`, and add `'Results'` to the tail list in `SECTIONS`.

### Add a video
Find the right block in `work:` — `fitness`, `golf` or `travel` — and fill in a card:

```js
{ title: "5am tempo, one take",
  brand: "Nike",
  tag:   "Hook",                        // Hook / Testimonial / Unboxing / Voiceover / B-roll
  video: "assets/video/run-01.mp4",     // drop the mp4 in assets/video/
  embed: "",                            // use instead of video for a TikTok/YouTube link
  poster:"assets/img/run-01.jpg",       // still frame, shown before it plays
  alt:   "Tempo run at sunrise" }
```

Leave `video`, `embed` and `poster` empty and the card shows the designed "coming soon"
state instead — it never looks broken.

### What fills the rest of the row

A 9:16 card can't fill a desktop line on its own: stretched that wide it would be taller
than the screen. So each work section's row is **cards, then an optional column of stills,
then a panel** that takes whatever width is left. Both extras are optional and live in the
same `work:` block:

```js
panel: { k: "Golf briefs", h: "What I'd shoot for you.", d: "One or two sentences.",
         bullets: ["Line one", "Line two"] },     // the section's foot line goes under it
stills: [ { src: "assets/img/still-golf-sim.jpg", label: "Launch monitor", alt: "..." },
          { src: "assets/img/still-golf-2.jpg", label: "Range work", alt: "..." } ]
```

The stills column holds exactly two, stacked, and stretches to match the card's height, so
crop them square-ish. Drop `stills` or `panel` and the row just closes up around what's
left — the grid counts the tiles itself. Below 1040px the whole thing stacks two-up with
the panel full width underneath.

Add a `logo:` path to an empty card and that logo sits in the middle of the slot instead of
the ghost number — that's what the two KitBrix and Creayate cards do while their films are
in the edit. Delete `logo` and fill in `video` + `poster` when the final cut lands.

### Add a brand logo
In `brands.items`, set `logo` to the file and `url` to the video you made for them:

```js
{ name: "Nike", mono: "NK", logo: "assets/logos/nike.svg", url: "https://..." }
```

Set `product: true` on a brand whose mark is a photograph rather than flat artwork, and the
tile dims it instead of bleaching it the way a white wordmark can take.

`brands.socials` sits alongside `items` and holds platform tiles — Instagram today. They use
the same wall but name the handle under the glyph instead of wearing a brand label, so nobody
reads one as a client. Each needs `icon`, `handle`, `label` and `url`.

### Brand marks

KitBrix supply a white wordmark. Creayate have no flat logo, so `creayate-sachet-2.png` was built from
their own assets: their sachet cut out of its product shot, beside the `CREAYATE.` wordmark
lifted off their bottle. If they ever send a real logo, drop it in and delete `product: true`.

`mono` is the two-letter fallback shown while there's no logo file. The wall draws exactly
as many columns as there are tiles, so it never shows an empty cell that reads
as a missing brand. Logos want to be white on transparent — they're tinted to match the page.

### Change a price
In `rates.packages`, edit `from`. Add-ons live in `rates.addons`, and the
"what's in one UGC video" list is `rates.included`. Prices are plain strings — write
`"£150"`, `"from £400"`, anything you like.

Put a real number in `from` and the small "FROM" label appears beside it on its own; any
value without a digit is treated as a placeholder and the label stays hidden. Add
`flag: "Most popular"` to a package for the red corner tab.

The branded motion graphics tier is `rates.graphics` — its own block under the packages,
with `from`, `unit`, `bundle` and a `bullets` list. Set it to `null` and the block
disappears without leaving a gap.

### Change a stat
In `about.stats`. Each is `{ v, l, n }` — value, label, note. The value animates as a counter automatically,
so `"3"`, `"5–7"` and `"7.8%"` all work. A value with no digits, like `"—"`, is left alone.

### Swap a portrait
Three slots, three pictures. Change the `src` in `photos`:

```js
hero:    { src: "assets/img/portrait-01.jpg", ... }   // the card beside your name
rail:    { src: "assets/img/portrait-02.jpg", ... }   // the desktop sidebar thumbnail
closing: { src: "assets/img/portrait-03.jpg", ... }   // "Let's create together"
```

The duotone, grain and gradient treatment is CSS, so any photo picks it up. Hero wants
roughly 3:4, the other two roughly 4:5. Always update the `alt` text to match the picture.

### Change the hero background
The three panels behind your name live in `heroMedia`. Each is either an image or a
looping video, and they always split the width equally:

```js
{ kind: "video", label: "Golf", src: "assets/video/hero-golf-2.mp4",
  poster: "assets/img/hero-golf.jpg", alt: "..." }
```

`focus` is where the panel crops from when it is narrow. A phone shows each panel at
roughly 125px wide, so `object-fit: cover` throws away most of the width — if your subject
sits left of centre, lower the first number (`"26% 40%"` keeps someone on the left in
frame). `"50% 50%"` is the plain centre. It barely matters on desktop, where the panels
are wide enough that almost nothing is cropped.

Keep clips short (2-4 seconds), vertical, and under about 2MB — they are heavily darkened
behind the type, so quality matters far less than file size. The poster is what shows
before the video loads and on phones that block autoplay. Videos pause when the hero
scrolls out of view and never play at all for visitors who ask for reduced motion.

Camera files go through two steps before they belong in `assets/`:

```bash
avconvert --preset Preset960x540 --source clip.mov --output assets/video/clip.mp4
qlmanage -t -s 1000 -o . clip.mov    # then save the png as the poster jpg
```

### Keep the claims honest
There are no invented client numbers anywhere in the config. The Results section stays off
the page until there are real metrics for it, and the brand wall only ever shows logos that
exist. The golf and travel sections say plainly that the showreels are Tom's own footage
rather than client work — keep that wording honest if you edit it.

---

## Where it lives

| | |
|---|---|
| Live site | https://tomrobinsonugc.com |
| Repository | https://github.com/robsy27/tomrobinsonugc |
| Host | Hostinger shared hosting, served from `public_html` |
| SSL | Lifetime certificate, HTTPS forced (http:// 301s to https://) |

## Publishing a change

Auto-deployment is already connected: Hostinger watches the `main` branch of the
repository and redeploys the document root on every push. So:

```bash
cd "/Users/tomrobinson/UGC Portfolio"
git add -A
git commit -m "what you changed"
git push
```

Give it a few seconds, then hard-refresh the site (Cmd+Shift+R). Nothing to click in
hPanel. If a change doesn't show, check the push landed on GitHub first — the deploy only
ever mirrors what is on `main`.

Deployment settings live in hPanel under **Websites → tomrobinsonugc.com → Advanced →
GIT**, if you ever need to point it at a different branch or switch it off.

## Book a call

The red band above the closing section is driven by `booking` in the config:

```js
booking: {
  url: "https://calendar.app.google/XXXXXXXX",   // your Google booking page
  headline: "Skip the email chain.",
  ...
}
```

While `url` is empty the whole band stays off the page — no dead button on a live site.
Paste the link in, push, and it appears, along with a second "Book a call" button in the
closing section. Bookings land in tomrobinson2727@gmail.com with a Google Meet link.

Any booking provider works — the band only links out, so Google Calendar, Cal.com and
Calendly are interchangeable as far as the site is concerned.

- **Google Calendar** (Create → Appointment schedule, desktop only): free personal
  accounts get one booking page. Email reminders, payments, co-hosts and multi-calendar
  conflict checking are paid extras.
- **Cal.com free**: unlimited event types, syncs both ways with Google Calendar.
- **Calendly free**: one event type, one calendar connection.

There is no API for Google's appointment schedules, so that one has to be set up by hand
in the Calendar interface.

## SEO

Already in place: a descriptive `<title>` and meta description, `robots.txt`,
`sitemap.xml`, canonical URL, Open Graph and Twitter cards with a 1200x630 image,
Person/ProfilePage JSON-LD, and a `<noscript>` block so crawlers that don't run
JavaScript still see who you are and what you sell.

Two things worth doing yourself, which need accounts rather than code:

1. **Google Search Console** — add tomrobinsonugc.com, verify, submit
   `https://tomrobinsonugc.com/sitemap.xml`. Without this Google finds the site
   eventually; with it, in days.
2. **Link to the site** from your Instagram and TikTok bios. For a new domain,
   those links are most of what Google has to go on.

If you change the title or description, change them in the `<head>` *and* in
`PROFILE.meta.tabTitle` — the script sets the tab title from the config, so they
need to agree.

## Images and video

### Replacing an asset: rename it

Hostinger serves everything under `assets/` with this header:

```
cache-control: public, max-age=31536000, immutable
```

A year, and `immutable` means browsers are told never to re-check. So **overwriting a
file at the same path does not reach anyone who has already seen the page** — they keep
the old image for a year, and no amount of refreshing fixes it. It bit us once already:
the Creayate mark was replaced in place and kept showing the old "C".

When you change an asset, give it a new filename (`creayate-sachet-2.png`, `hero-run-2.jpg`)
and update the path in `PROFILE`. New file, new URL, everyone sees it immediately. Adding
a brand-new asset is fine as it is — only replacement needs the rename.

Anything in `assets/` is committed to the repository and deployed with the page, so keep
it lean — the two hero clips are about 1.9MB each and the two showreels about 5MB each,
which is roughly the sensible ceiling. The
`originals/` folder is git-ignored, so your untouched camera files stay on your Mac and
never reach the server.

### The showreels

Both are cut from Tom's own footage, 720x1280, with branded motion graphics from the
library at `~/Motion Graphics` burned in — no filter or grade on the footage itself.
Unlike the hero clips, **the showreels carry a music bed**, so the lightbox plays them
unmuted. The hero panels and the card hover-previews stay muted; only the lightbox has
sound.

Music, both free for commercial use with no attribution required under the
[Pixabay Content License](https://pixabay.com/service/license-summary/):

| Reel | Track | Artist |
|---|---|---|
| Golf | Energetic Sport Instrumental | Sub_Clair |
| Travel | Upbeat Inspirational | AtlasAudio |

If you ever swap a reel for one without audio, nothing needs changing — the lightbox
handles a silent file fine.

## Before you send the link to a brand

- Prices are live: £150 / £400 / £625, plus branded graphics from £75 a video. Check you
  still stand behind them.
- The KitBrix and Creayate cards show their logos and "video coming soon" — swap in the
  finished films as soon as they're signed off.
- The golf and travel cards are showreels cut from Tom's own footage, not client work.
- The showreels have music on them, so they play with sound in the lightbox. Worth
  remembering before you open one in a quiet room with a client watching.
- The Results section is off the page until there are metrics for it.

### Client films

`kitbrix-hero.mp4` and `creayate.mp4` are the delivered brand films, re-encoded
for the web from the masters in `originals/`: 1080x1920 down to 720x1280 at CRF 23,
audio to 128k AAC. That takes 49 MB and 97 MB down to about 10.5 MB each, at the
same bitrate the showreels already use. Keep the masters out of `assets/` — they
are what gets deployed, and a 97 MB file in there is a 97 MB upload on every push.

Each poster is that film's own end card — the frame where the client's own mark is
largest — rather than frame one. The cards sit at 262px on desktop and 165px on a
phone, so a poster has to carry the brand at thumbnail size; a mid-film frame of a
kitchen does not. Check any replacement at those two widths before shipping it.

### Loudness

All four films are levelled against each other. The two client films arrived at
about -14.6 LUFS, which is the usual social/streaming level; the showreels were
built quieter, at about -19.8, and a 5 LU step between them was audible when a
visitor played one after the other. The showreels now sit at -17.0, which closes
most of that gap while keeping them a touch under the client films - they are
music beds, not voiceover.

The gain was applied with a plain `volume` filter and the video stream copied, so
the picture is bit-identical and the end fade keeps its shape. Peaks land near
-3 dBFS, so nothing needed limiting. If you re-cut a showreel, measure it with
`ffmpeg -i FILE -af ebur128=peak=true -f null -` and match -17.
