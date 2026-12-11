# Site and showreel review — 11 Dec 2026

> **Status:** items 1–4 were applied the same day (commit `1b935ea`). Items 5–7 are
> still open. One correction to the original text is marked below.

Measured on the live site at tomrobinsonugc.com after the December restructure, at
1440×900 and 375×812. Numbers here are measured, not estimated; where something is a
judgement call it says so.

---

## What's working

**It loads genuinely fast.** First contentful paint 384 ms, DOM ready 161 ms, 25 KB of
HTML over the wire (92 KB on disk, so compression is doing its job). For a page carrying
four videos that is a good result, and it comes from the lazy-loading being set up
correctly: the showreels are `preload="none"`, every image below the fold is
`loading="lazy"`, and a phone pulls 22 KB of video metadata instead of the files.

**The markup is clean.** One `<h1>`, an `<h2>` per section, 14 images and not one missing
alt text. Nothing here needs fixing.

**The new row layout holds.** All four rows — Fitness, Golf, Travel, Brands — measure
exactly 978 px, which is the full content line at 1440 px wide. No dead space, no
overflow, and it stacks two-up on a phone without a horizontal scrollbar.

**The copy has a voice.** "Off a +2 handicap, so kit gets judged where it actually gets
used — not on a mat under studio lights" is doing real work. It is specific, it is not
agency language, and it tells a brand something they cannot get elsewhere. The same is
true of "filmed while actually going somewhere".

**The travel reel's range is the single strongest asset on the site.** Norway, Iceland,
Japan, Brazil, Serbia, the Mediterranean, a snowy old town. Very few UGC creators at this
stage can show that spread. It is more persuasive than any line of copy on the page.

---

## Problems, in order of what they cost

### 1. There is nothing to click for 90% of the page

This is the big one. Measured positions of every visible link:

| Section | Starts at | Links in it |
|---|---|---|
| Intro | 0 px | Instagram, TikTok |
| About | 946 px | **none** |
| Fitness | 2,001 px | **none** |
| Golf | 3,060 px | **none** |
| Travel | 4,006 px | **none** |
| Brands | 5,041 px | Creayate, Instagram |
| **Rates** | 5,773 px | **none** |
| Booking band | 7,414 px | Book a call |
| Contact | 7,654 px | Start the brief, Book a call |

The page is 8,460 px tall. Between the top bar and y=7,414 — essentially the whole
argument, including the prices — the only actionable thing on screen is the booking
square pinned in the corner. That is 88% of the page.

> **Correction.** The first draft of this review put the first CTA at 7,619 px and said a
> brand had to scroll 1,100 px past the prices to act. Both were slightly wrong: the
> booking band sits at 7,414 px, immediately after Rates, because it is
> `<section class="band">` and my query only looked at `section.sec`. The gap from the
> price cards to the band was about 900 px, not 1,100, and the band — not Contact — was
> the first thing to click. The substance holds: nothing above 7,414 px was actionable.

**Fix:** a booking link at the end of the Rates section, and make the red arrow lines into
real links (see below). Small change, and it is the highest-value thing on this list.

**Applied.** CTAs now sit at 2,001 (Fitness), 3,060 (Golf), 4,006 (Travel), 5,773
(Rates), 7,414 (band) and 7,654 (Contact). The longest stretch without one is now the
2,001 px from the top of the page to Fitness.

### 2. The red arrow lines look like buttons and aren't

All four are plain `<p>` elements:

- "two in the edit →" (Fitness)
- "briefs welcome →" (Golf)
- "briefs welcome →" (Travel)
- "Your logo looks good here ↗" (Brands)

Red, display font, trailing arrow — that is button language in every other context on
this site. Clicking them does nothing. Worse, they sit exactly where someone has just
finished reading a panel and is most likely to act.

**Fix:** point the three "briefs welcome" / "two in the edit" lines at the booking URL.
That alone solves most of problem 1, because it puts a CTA at the end of Fitness, Golf
and Travel where there is currently none.

### 3. 3.5 MB of hero video that should be about 1 MB

`hero-golf.mp4` and `hero-travel.mp4` are 540×960 — modest — but encoded at **5.1 Mbps**,
roughly five times what that resolution needs. Each is under three seconds long and they
total 3.53 MB, all of which a desktop visitor downloads because they autoplay as
background loops.

Re-encoded:

| | Now | CRF 23 | CRF 26 |
|---|---|---|---|
| hero-golf | 1,878 KB | 766 KB | 457 KB |
| hero-travel | 1,735 KB | — | 528 KB |
| **Both** | **3.53 MB** | ~1.5 MB | **0.96 MB** |

I pulled the same frame from the original, CRF 23 and CRF 26 and compared them side by
side: at the size these play on the page they are indistinguishable — sky gradient, grass
detail and shadow edges all hold. This is a visual judgement, not a metric; ffmpeg's PSNR
filter returned nothing usable on these files.

**Fix:** re-encode at CRF 23 (the safe choice), rename the files, update the paths. Takes
a few minutes and cuts desktop page weight by well over half.

**Applied.** 3.53 MB → 1.54 MB, audio stripped since they play muted, same dimensions
and duration.

### 4. The small mono labels fail contrast

`--mute` is `#6E6A64` on a `#0A0A0A` background: **3.68:1**, where WCAG AA wants 4.5:1 for
text this size. It is used at 11 px for section numbers, `PORTRAIT / 01`, `MID-ROUND`,
`RANGE WORK`, the brand captions and every `.cap` / `.sl` label on the page.

This is not only an accessibility box — those labels are genuinely dim on a laptop screen
in daylight.

**Fix:** `#7c7871` gives 4.51:1. That is a 14-point lift on one token, not a palette
change; everything else stays exactly as it is. Worth looking at before accepting, but it
should be invisible as a design change and clearly better as a legibility one.

**Applied.** Measured at 4.51:1 on the live page.

### 5. Both reels open on their weakest shot

The poster frames are well chosen — golf shows the blue-sky parkland swing, travel shows
the Japan torii gates. Then you press play and:

- **Golf** opens on the flat, grey, overcast links shot. The blue-sky parkland footage
  that sells the reel doesn't arrive until about 3.5 seconds in.
- **Travel** opens on a flat grey aerial. Japan, Rio and the Mediterranean are all later.

So in both cases the click cuts from a strong still to the dullest footage in the edit.
On a feed the first frame is the thumbnail and the first second decides the watch.

**Fix:** reorder so the strongest shot leads. Cheap — the graphics are cached, so a
re-cut is fast.

### 6. The reels are about 6 dB quieter than everything else in a feed

Both sit at **−19.8 LUFS** integrated (golf −19.8, travel −19.9). Instagram and TikTok
normalise to roughly −14 LUFS.

For the website that is the right call — nobody wants a page that shouts at them. But if
these ever get posted as-is they will sound weak next to the clip before them. There is
headroom to fix it: peaks are at −6.6 dB and −5.9 dB.

**Fix:** keep the site versions as they are, export separate −14 LUFS copies for posting.

### 7. Smaller things

- **Duplicate headings.** Golf and Travel both use the `<h3>` "What I'd shoot for you."
  Harmless visually, slightly untidy for search and screen readers.
- **Image weight.** 2.5 MB across `assets/img`, with the three portraits at ~335 KB each
  (900×1200). WebP at the same visual quality would roughly halve that. Lower priority
  than the video, since they're all lazy-loaded.
- **The reel graphics now read properly.** Worth recording that the legibility problem
  from the earlier versions is solved — "REAL ROUNDS, REAL SWINGS. NO CREW, NO TRIPOD",
  "KIT TESTED WHERE IT'S USED", "HAND LUGGAGE ONLY" all sit on panels and hold up against
  the footage. The closing cards carry black as asked.

---

## What I'd do next, in order

| # | Change | Effort | Why it matters |
|---|---|---|---|
| ~~1~~ | ~~Make the three red arrow lines real booking links~~ | done | Puts a CTA at the end of Fitness, Golf and Travel where there was none |
| ~~2~~ | ~~Add a booking link at the end of Rates~~ | done | The moment someone decides is the moment they can't act |
| ~~3~~ | ~~Re-encode the two hero clips~~ | done | Desktop page weight 4.8 MB → ~2.8 MB, no visible change |
| ~~4~~ | ~~Lift `--mute` to `#7c7871`~~ | done | Fixes contrast on every small label |
| 5 | Re-cut both reels to open on the strongest shot | ~1 hour | First frame decides the watch |
| 6 | Export −14 LUFS versions of both reels for social | minutes | Only matters once he posts them |
| 7 | Convert images to WebP | ~30 min | Nice to have; they're already lazy |

Items 1–4 are small, safe and would all land in one pass. Items 5–6 are video work and
want a session of their own.

---

## Not touched, deliberately

- The golf and travel stills. Tom is deciding whether to send replacements.
- Anything in the brand set: fonts, colours, spacing, the red. The one colour change
  proposed above is a legibility fix on a single token and is his call.
