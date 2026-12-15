# OFP Viewer — the flight plan on the phone

The operational flight plan, read rather than filled in. It is for the hour
before the flight — in the car, on the bus, in the crew room — when the question
is what is in this plan, not what has to be written into it.

The whole app is `index.html`. The PDF is parsed on the device: no network after
installation, no account, no key, nothing uploaded anywhere. Nothing is ever
written back into the document either — there is no ETO or ATO column, no
altimeter checks, no export. It reads.

Requires iOS 16.4 or newer (`DecompressionStream` is needed to inflate PDF
streams). It works the same on an iPad, on a Mac and on a PC; the layout is
built for a phone held in one hand.

> This is the reader half of the [OFP
> Companion](https://github.com/rbozzhanov-web/ETO-ATO-filler), and it carries
> that app's own PDF engine and parsers — the same plans read the same way. The
> companion is what fills the document in and saves it; this is what reads it.

> **There is also an app.** `ios/` holds a SwiftUI shell around this same page,
> built into an `.ipa` on GitHub's macOS runners, for putting the viewer in
> another pilot's hands through TestFlight. It is unsigned and needs an Apple
> Developer account to go further — see [`ios/README.md`](ios/README.md). Added
> to the home screen from Safari, the page needs none of it.

> **And an Android app**, for folding phones as much as ordinary ones. `android/`
> wraps this same page in a native shell; GitHub builds it into an APK on every
> change, and the newest one is always at
> [releases/android-latest](https://github.com/rbozzhanov-web/Iphone-OFP-viewer/releases/tag/android-latest).
> See [Putting it on an Android phone](#putting-it-on-an-android-phone) below and
> [`android/README.md`](android/README.md).

---

## Publishing it

The app is five static files and needs no build step, so GitHub Pages serves it
as it stands:

1. **Settings → Pages** in this repository.
2. Under *Build and deployment*, source **Deploy from a branch**, branch
   **main**, folder **/ (root)**. Save.
3. Wait a minute, then open the address Pages gives you —
   `https://<account>.github.io/Iphone-OFP-viewer/`.

That address is the app. Every push to `main` republishes it.

The app opens from its cache every time, instantly, whether or not there is a
network — a pilot opening this in a hangar or on a plane with no signal is the
normal case here, not the fallback one. A fetch still runs alongside that
cached load to pick up whatever is on `main`, but it only ever updates what the
*next* launch opens to; it never makes the current one wait. A change to
`index.html` therefore needs nothing else done to it and shows up one launch
after it is pushed. Bump the `V` constant in `sw.js` when one of the other
cached files changes — the manifest or an icon — since those are served from
the cache first and a new generation is what replaces them.

Offline it never updates — the version you leave the ground with is the version
you fly with — and now that is true of every launch, not only an offline one:
nothing here ever waits on the network to decide what to show.

When that fetch does find a new version, it is taken at once if no plan is
open. With a plan open, a bar at the top offers it instead: **Update now**
reloads into the new version with the same plan back, and **Later** puts the
bar away until the app is next brought to the front.

## Putting it on the iPhone

Worth doing once: it then runs offline and behaves like a normal app rather than
a page.

1. Open the address in **Safari** — Chrome cannot add to the home screen.
2. Share button → **Add to Home Screen** → Add.
3. Launch it from the new icon. Try it once in airplane mode to confirm the
   offline cache is in place.

## Putting it on an Android phone

Use the app rather than the page: it installs from an APK, with no store.

1. On the phone, open
   [releases/android-latest](https://github.com/rbozzhanov-web/Iphone-OFP-viewer/releases/tag/android-latest)
   and download **OFP-Viewer.apk**.
2. Open the downloaded file. The first time, Android asks to allow installs from
   the browser (or Files) — allow it, go back, and install.
3. Launch **OFP Viewer**. A plan comes in from its own picker, or by **Open
   with** / **Share** → OFP Viewer from Files, Mail or Telegram.

Folded, it is laid out like any phone; unfolded, the same tabs open out to the
wider screen. Folding or unfolding mid-read keeps the plan and the place. Each
newer APK installs over the last and keeps the open plan.

## Getting the plan in

Tap the box and pick the file: the plan is usually already on the phone, in
Files or in an attachment saved from Mail. A PDF dropped anywhere on the page
works too, on a device that can drag one — and so does one **copied** in
Files or Mail and **pasted** here, no file dialog needed.

For a PDF received directly from iOS Share Sheet, create the one-time
**Import to OFP Viewer** Shortcut in [SHORTCUT_IMPORT.md](SHORTCUT_IMPORT.md).
It keeps the PDF entirely on the device, avoids saving it in Files, and then
hands it to the app through an explicit **Paste OFP from Shortcut** tap. This
route is limited to 3 MB; the normal picker remains available for larger plans.

The plan is then kept on the device, so opening the app again brings back the
same document without going to look for the file.

A link to the airline's own [Trip Info](https://tripinfo.airastana.com/login)
site sits under the disclaimer on this screen, styled and worded to read as a
door out of the app rather than one more thing it does: a plain link that opens
in the browser, carrying nothing from a plan loaded here. Everything above it
on this screen is still true of the app itself.

The house in the header returns to this screen with the plan still loaded, so
another one can be chosen — or **Back to the plan** returns to the one open.
**Reset** puts the document down for good: the plan, what was decoded from it,
and the copy kept for the next launch. The app then opens empty.

---

## Moving about it

The five tabs are turned by **swiping sideways** across the page, or by tapping
one in the strip. The page goes with the hand as it moves — at the speed of the
hand, fading as it goes — and is carried the rest of the way only once let go; a
short drag springs back and changes nothing, and the ends of the strip give a
little and return rather than refusing. A swipe that begins on something with its
own hold on the gesture — a chart, a line set wider than the screen — belongs to
that thing. Two fingers are never a swipe. Arrow keys turn the tabs on a
computer.

**Pinching zooms the chart, not the app.** Left to the system, two fingers on a
sheet pinch the whole interface — header, tabs and all — and the sheet is no
easier to read for it. So the chart box takes the gesture for itself: the sheet
is sized and moved on its own while the app around it holds still, and two taps
go in on what is under them and back to the whole sheet. Everywhere else the
viewport itself is pinned at one scale — a page that quietly zoomed under a
thumb would not read as an app — so a pinch or a double tap outside a chart
does nothing at all.

**The document as it was sent.** The page button in the header (beside the
theme and home buttons) opens the original PDF itself — every page in order,
drawn exactly as in the file, with nothing read out of it — as one strip
scrolled from top to bottom, flicked like any long page. Two fingers zoom (the
pages are laid out larger, so they stay sharp), two taps go in and back out to
the page width, Prev/Next jump a page, and the counter shows the page at the
middle of the screen. It reopens on the page it was last left at, until another
plan is opened. Only the pages near the screen are drawn at a time.

## On its side

A phone turned sideways has four hundred points of height instead of eight
hundred, and chrome sized for the other shape takes two fifths of it. So in
landscape the bar is rebuilt: the clearance it keeps above itself in portrait is
for the island, which in landscape is at the side and wants none — that goes
first. Then the strip of tabs and the document's name, each of which takes a
whole row in portrait, share one, the name at the far end where it is out of the
way of the tab being reached for and still there to be read.

That is a quarter of the screen for the chrome instead of two fifths, and the
whole of a wind-component sheet on one screen without scrolling. Nothing is
dropped or shortened — an iPad on its side has the height for the ordinary
layout and keeps it.

## How it looks

The chrome is glass. The plan runs under the header rather than stopping at it,
and the header is a tinted, blurred sheet over whatever is passing beneath —
with the scroll edge the system uses: at the top of a tab there is nothing behind
the bar to show through, so it carries no blur and no rule and reads as part of
the page; the moment the plan starts to pass under it, the glass and the hairline
come up.

Controls are capsules. The toolbar buttons are round, the tab in hand is a
capsule lit along its top edge, and the cards are the system's grouped lists —
filled, wide-cornered, hairline-separated — rather than drawn boxes. Print
colours are untouched by any of it: what a figure means is never carried by how
it is lit.

Where **Reduce Transparency** is on, or the browser cannot make glass at all, the
chrome is simply solid. Where **Reduce Motion** is on, tabs do not slide. Nothing
is lost in either case but the effect.

The system's own glass is a moving target worth remembering before adding any
more fixed chrome. `env(safe-area-inset-top)` is what the device says the status
bar takes, but the status bar is itself drawn as glass reaching lower than that —
on an iPhone 17 running the iOS 26 beta, clearing the reported inset alone still
left a bar's own toolbar a few points under it, blurred by a system layer the
page cannot see. Every fixed bar in this app clears the inset with an extra
cushion on top of it for exactly that reason, and the number is settled on a
phone rather than computed — expect it to need revisiting as Apple's glass
changes release to release, and check any new fixed bar against a real device
before trusting the padding on paper.

## What is on the five tabs

### Flight

The page you look at first. The two aerodromes across the top with their names,
then the callsign, type, registration, date of flight and cost index; the route
ID, request number and release time under them, so the document on screen can be
checked against the one you were given.

Then STD / ETD / STA / ETA and the trip time, as figures big enough to read at
arm's length, with the time to STD counted against the clock — **STD in 3 h
12 min** — worked out from the DOF in the flight plan. Where the plan carries no
DOF the count says so, since it is then only good to the nearest half day.

Under that the weights, each against the certificate limit printed on the line
above it in the document:

```
TOW                    145 979
        −41 021 vs MTOW 187 000
```

so the margin is read rather than worked out. Then the fuel block as the plan
prints it, TRIP through BLOCK, with the planned remaining at destination taken
from the last waypoint of the main route.

Then the flight plan in brief: cruise speed and level, alternates, en-route
alternate, the FIR boundaries the plan crosses, equipment, PBN, SELCAL.

**In this package**, under the times, lists everything the package carries
that this reader does not set out itself, so none of it goes unnoticed — the
OFP companion's card, brought across. Each group folds to one line with its
count, and the card's header gives the totals:

- **Attached — read before departure**: every **Mandatory Read** ("MAN
  nnn-yy" company documents), by subject, MAN number, issue, revision, pages
  and fleet, and every other document stapled behind the brief — a station
  briefing, an Operations Manual extract, a de-icing table, the reporting-point
  maps — by the title on its first page. A page is the brief's own when it
  carries its "BRIEF PAGE n OF m" mark; anything else is attached.
- **Company NOTAMs for every flight**: the notices filed under a category
  rather than an aerodrome — ADMIN, WAYPOINT and the like — which used to be
  dropped for want of one. *View* opens them on the Weather tab.
- **Briefing contents**: the brief's own sections with the page each starts
  on, found by how the brief sets its headings rather than by a list of names,
  so a section added later is listed too.

**Open** shows a document as printed — its own pages of the original PDF in
the same viewer as the charts, the first page first, Prev and Next through the
rest; a page fills the width and moves up and down. A mandatory read is not
re-set as text: the PDF is what was issued, so it is what is shown. The page is
cut from the PDF on the spot as a one-page PDF of its own, appended after the
original bytes rather than written into them, and Safari draws it like any
picture; a browser that cannot is offered the page in its own PDF viewer.

### Route

Every waypoint with the leg times the plan gives it. The times down the right are
counted from the plan's own off-block time, which is named at the top of the
table. They are the plan's leg times, not a position report, and nothing on this
page is entered.

Every column but the waypoint's name is set to a width of its own rather than to
the width of what it happens to hold: the running total and the fuel are
`4:22 · 8 698` on one waypoint and `3:38 · 11 060` on the next, a figure wider,
and sized to content the whole row shifted along by the difference — so SR and
the level stepped left and right down the page and nothing lined up. The name is
the column that takes what is left, because it is the one that can be clipped
without a figure going with it.

Each waypoint carries its running total and the planned fuel remaining, its
level and its wind, and the rest of what is printed on its two lines — airway,
tracks, speeds, distance to go, position — as a strip underneath. The position
goes at the end of that strip: it is the longest thing on the line and the least
use at a glance, so it is what a narrow screen clips. The alternate route
follows under a heading of its own. A leg still climbing shows CLB for its level,
as the form prints it, rather than a figure it does not have.

**SR** is shown beside each waypoint where the plan carries it — the figure
printed in the ground speed's column, on the line under it. **05 and above is
marked red**, so a rough stretch is seen rather than looked for.

The level, the wind and SR all come off the headings the form prints over them,
which is the only way to be sure which figure is which. The headings are found by
the column the ETO and ATO are written in — the two the whole table is built
around — and taken as the pair of lines they are, in the order they are printed.
That order is the point: the table is two lines to the waypoint and its headings
are laid out the same way, ETO over ATO and G/S over SR, so the upper heading
line names the upper line of every waypoint and the lower names the lower. Read
the wrong one of the two and a column gives up its neighbour's figure.

Nothing is counted along the row. A waypoint with no airway prints one token
fewer than its neighbour, and whole rows shift a character sideways where a
figure runs wider, so a column is matched on the page it covers instead. Where a
row leaves a column empty, empty is the answer: reaching for the nearest figure
is how a column comes to show its neighbour's.

Guessing from the shape of a figure is the last resort, for a form that heads
nothing. It is a poor one — a ground speed is a three-figure number in the same
range as a level, and a pair of figures over a slash is as likely to be the
magnetic track as the wind.

Where the plan's own leg times do not add up to its running total, the tab says
so at the top and names how many waypoints disagree.

### Weather

The METAR, TAF and NOTAMs the package carries, one aerodrome at a time. The
aerodromes of this flight are chips across the top for a single tap — and so is
any overflown FIR carrying a company notice of its own, a special restricted
area or similar, rather than leaving it to be found by paging through however
many other FIRs the route happens to cross that carry nothing. The dropdown
under the chips holds everything else the package covers, in four groups —
this flight, company notices, areas along the route, other aerodromes.

METAR and TAF are shown raw as printed, then each NOTAM with its number,
validity and subject line above the text, then the company NOTAMs. A busy
aerodrome runs to eighty-odd NOTAMs, so the first eight are shown and the rest
open on a tap.

**Every NOTAM is listed on its own.** A NOTAM issued since the last briefing is
flagged NEW out in the margin, where the others carry their dash, and is tagged
**NEW** here; one naming two places ("NOTAMOPKR OPLR …") is listed under each;
and the briefing's own dividers — a "..D.." line, a "Fir: … Region: …" heading —
close the NOTAM above them. Each of those used to run a NOTAM into the end of
the one before it, eighteen of them in one real package.

**The TAF group the flight actually flies into is picked out.** The
departure's own TAF is read for ETD, the destination's and every alternate's
for ETA, the en-route alternate's for the flight's midpoint — a diversion has
no better instant to be judged against. FM, BECMG, TEMPO and PROB30/PROB40
are resolved the way the form prints them: FM replaces the forecast outright
and holds until the next change; BECMG's new conditions stand from the end of
its window until superseded; TEMPO and PROB30/PROB40 are highlighted only for
the window printed on their own line, alongside whichever of those governs at
that moment. An aerodrome named for no role of its own, or a plan carrying no
date of flight, gets no highlight — there is no instant here worth guessing at.

**A NOTAM in force at that same instant is marked the same way**, a line lit
along its trailing edge rather than reordered — the list stays in the order
the package prints it. WIE and UFN are read as already in effect or open-
ended, PERM as never-ending; the day and month a NOTAM carries are read as
printed, only the year resolved to whichever is nearest the instant in
question.

**What the NOTAM is about is marked too**, off its own words rather than any
code the plan does not carry: the runway is edged and tinted in the same
muted red an over-limit SR figure already uses, the taxiway in amber — either
in the plural, RWYS or TWYS, when the NOTAM names more than one — and a NOTAM
naming both is marked for the runway, the more limiting of the two. The whole
aerodrome closed outranks either and is the one NOTAM worth a solid fill —
everywhere else on this page red is a tint or an outline, so a filled row
reads at a glance as the one thing here that is not routine. A navigation aid
out of use — VOR, DME, NDB, ILS and its parts, TACAN, GNSS … together with
U/S, NOT AVBL, withdrawn or on test — has a rose red of its own and a
**NAVAID U/S** tag, and outranks the runway: "RWY 28 LLZ U/S" is about the
localizer. A procedure merely not available is not a navaid out.

**Order** sets the list as printed or **Relevant first**: what is in effect for
the flight ahead of everything else — the aerodrome closed, a navaid out or the
runway before a taxiway before the rest — then what is marked but not in
effect, then the remainder after a "The rest, as printed" line. Each group keeps
the printed order. It sorts by the highlights, so with them off it waits.

**Highlight what's relevant**, under the aerodrome dropdown, turns all three
off at once for a crew that would rather read the reports plain. It is a
device preference, kept the same way the light-or-dark choice is — set once,
left as it is after that, and shared with the OFP companion on a phone
carrying both; so is the order.

Everything here is as old as the document. Re-brief from the current source
before acting on any of it.

### Charts

The full-page sheets in the package — wind components, tropopause and MORA
profile along the route, and the significant weather charts with the route drawn
on them. The images are pulled straight out of the PDF, so nothing is re-rendered
or re-compressed.

The tab holds a picture of each of them and claims nothing: it scrolls and it
turns like every other tab. That is the point of it — a sheet that answers to
fingers cannot sit in a tab that is turned by one, and while it did, a finger
drawn sideways across it moved the sheet instead of the page, so the tab could
not be left the way the others are.

**Tap one to open it.** The viewer is over the top of everything and has the
fingers to itself: **pinch** sizes the sheet and a drag moves about it, **two
taps** go in on what is under them and back out to the whole sheet, **Fit** puts
it back and **Prev / Next** page between the four, because a sheet is read
against its neighbours. **Close**, or Escape, leaves. The sheet is held at its
edges rather than let go into the page, and a wheel or a trackpad does the same
on a computer.

### ICAO

The flight plan itself, reassembled into one text where it is printed across a
page break, with the page headers stripped out. Copy puts it on the clipboard as
a single line.

---

## What is inside

No external libraries — no pdf.js, no pdf-lib, no CDN. `index.html` carries the
OFP companion's own minimal PDF engine, reading only: it reads text with
coordinates out of FlateDecode streams, and the page images for the charts. The
overlay writer is left out, because this app has no use for it, and the dotted
blanks the companion fills in are not read at all — they are places to write.

Built for Air Astana plans: unencrypted PDF, classic xref table, uncompressed
objects, Courier font. A document of another shape is refused on load with the
reason, rather than half read — an encrypted one by name. The engine carries
the companion's hardening too: a cross-reference table claiming more entries
than the file holds is rejected rather than walked, the page tree is walked
once, and no stream is inflated past a fixed bound, so a damaged file stops the
load instead of hanging the phone.

The switch in the header has the three states the system's own setting has,
and starts in the first of them: **follow the device**, then light held, then
dark held, then back to following. Following is live — a phone that turns
itself dark at sunset, or a hand on the control centre, turns the app with it
while it sits open, no reload. The circle lit down one side is the switch
saying it is following; a sun or a moon is it saying the colour is being
held. Held is remembered through every launch until the switch is tapped
round to following again.

A held colour is kept under the key the OFP companion uses. Served from the
same host as that app — which is what github.io does for one account's
repositories — a phone carrying both does not switch to dark on one and
light on the other. What is *not* read as a choice is that key on its own:
every build up to now wrote back whatever colour it had just worked out, the
device's own included, so the first launch quietly pinned whatever the phone
was set to that evening and went deaf to the setting ever after. Only the
switch says a choice was made, so an app carrying that old value starts out
following the device again.

The plan itself is kept under keys of this app's own, so nothing any of it
does can disturb a plan open in the companion on the same device.

One reading differs from the companion's: a NOTAM that has no subject line of
its own is left without one, rather than being printed under the previous
NOTAM's.

Built by **Ramil Bozzhanov 9871** with Claude.
