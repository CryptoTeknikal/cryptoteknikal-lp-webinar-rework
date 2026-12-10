# cryptoteknikal-lp-webinar-rework

Landing page for the **Crypto Teknikal Academy webinar**, built to replace the
Scalev page at `crypto-teknikal.myscalev.com/lpwebinarct-v2`.

It is the front half of a two-step funnel: this page sells a Rp79.000 seat at a
three-hour live webinar, and the membership page
([cryptoteknikal-lp-rework](https://github.com/CryptoTeknikal/cryptoteknikal-lp-rework))
sells the year to whoever turns up and wants more. The two look like one brand
because this page is built out of that one.

- **Layout** follows the Scalev webinar page section for section - the running
  order, what each section argues, and what the reader is asked to do at the end
  of it. See [Section order](#section-order).
- **Copy** is split. Where the two pages say the same thing - the hero promise,
  the mentors, the bonuses, the Buffett line - the membership page's newer
  wording is used, because that is the copy that was rewritten. Where the
  webinar page says something only a webinar page can - the seven materi, the
  bonus values, the two ticket prices - its own words are kept.
  The reader's problem and why the academy are the webinar page's too: the
  five rows under the film (*Lo lagi ngerasa gini gak sih?*) and the four
  after the proof wall (*Kenapa Crypto Teknikal bisa bantu lo cuan 2 digit*)
  are the Scalev page's, word for word.
- **Visual language** is the membership page's, unchanged: near-black surfaces,
  a pure magenta (`#ff00ff`) accent, rounded cards, pill badges, neon glow
  instead of drop shadows, reveal-on-scroll. Anything the webinar page has and
  the membership page does not - the zigzag rows and their 3D objects, the
  benefit lists, the stacked offers - is drawn in that same language rather
  than in Scalev's.

The page is one self-contained file, `index.html`: no build step, no
dependencies, no external CSS, JS, fonts or images. Fonts and every screenshot
are inlined as base64, so it makes no network request of its own. The two assets
beside it are the member films, `testimoni-member.mp4` and
`testimoni-mahasiswa.mp4`, which nothing fetches until someone presses play.
(`dev.mjs` is a local preview server and `tools/` redraws the poster's date;
neither is part of the page.)

## Preview locally

```sh
node dev.mjs          # http://localhost:8899, opens the browser for you
```

Live reload: CSS-only edits are swapped in place without a reload, everything
else reloads and restores the scroll position. Flags: `--port 9000`, `--no-open`.
Same server as the membership repo - see that README for the details.

## Section order

1. Sticky nav (brand lockup only, no link menu)
2. Hero - a pre-headline (*Buat lo yang mau upgrade skill trading pake AI
   sebelum bull market*) and **the two mentors** standing in front of four
   members' profit cards of one size, two to a side, each pair, profit, side
   and leverage, and date read off a real member screenshot (NEAR and COAI from
   Brian's calls, the two BTC shorts from Farhan's). The mentors are cut out of
   their real photos and set side by side, nothing generated
   (`tools/mentors-duo.png`: Brian from his Indonesia Blockchain Week 2026
   poster, Farhan from his own photo, cut with a segmentation model), so their
   heads cover the cards' inner ends and each card says its piece on the
   outer side. The six member screenshots drift past behind it all; then a
   *Mentor* card each with the name and the win, and one line saying the
   profits are members' trades. On a phone the pre-headline opens the
   page and the photos come right under it, above the copy; on a wide screen the photos
stand beside the copy and the pre-headline tops the copy. Then the webinar's
   own headline, the sub-headline (*Trading lebih profitable dan hemat waktu
   berjam-jam*), and **an offer card
   under them**, *Telah membantu 1000+ member* under its button: the seat,
   Rp79.000, against the struck Rp8.000.000 the set is worth, the kuota, and
   the page's first ask, so a reader the headline sold can buy without
   scrolling; then four numbers
   (1000+ member, 2 mentor juara, 7 materi, 3 jam live)
3. **Testimoni member** - a member's video and a CTA under it, the only ask
   between the hero and the proof wall.
4. ***Lo lagi ngerasa gini gak sih?*** - five problems, one to a row, each
   beside a drawn 3D object that changes sides from row to row; then *Kalo lo
   ngerasain hal di atas...* and a *Crypto Teknikal Academy Siap Bantu Lo!* pill. The
   pill is a label, not a button, so the ask under the film stays the only one
   there.
5. **Cara lama vs cara baru** - screening coins by hand against AI
   screening first, then the trader's own analysis; entry stays the trader's call
6. Proof - *Nih... temen lo yang udah cuan 2 digit*, then a moving wall of
   member screenshots, two columns against each other
7. ***Kenapa Crypto Teknikal bisa bantu lo cuan 2 digit*** under a *Pertanyaan
   besarnya* eyebrow - the logo sting, then four reasons in the same zigzag
   rows as the problem list
8. *Pendidik dan Analis Crypto Teknikal Academy* - the two mentors
9. **7 materi** + what the set is worth (Rp5.000.000), and a CTA under it.
   Materi 01, *Screening Coin Pakai AI*, is the webinar's AI topic and runs
   the full width above the other six
10. *Siapa yang cocok ikut webinar ini?* - the membership page's six personas,
    the last one turned to the AI screening
11. ***Cuan 2 Digit Dari Trading Crypto Itu Realistis!*** - a second member's
    film (Billy, a student), under a *Sudah kebayang?* eyebrow, and a CTA
    under it
12. **2 bonuses**, each with the shots that prove it, then *Isi paket
    Webinar* - the seven materi and the two bonuses in one list - and the total
    value Rp8.000.000 it adds up to, right under it
13. **Pricing** - an *Investasi* eyebrow, the Scalev page's webinar poster with
    the date, time and kuota in words under it, then the two offers stacked one
    under the other: *Webinar*, then *Webinar + 2 E-Book + CustomGPT* with
    *Isi paket Webinar + 2 E-Book + CustomGPT* under its button - only what that
    ticket adds, since the list both share is above the total
14. Warren Buffett quote - a ruled band, the portrait standing on the bottom
    rule, a last CTA under it
15. Footer (brand lockup + blurb, Social Media, Contact, legal disclaimer)

Bold is where this page departs from the membership one. What the membership
page carries and this one does not - the brand marquee, before/after, the nine modules, four of the seven bonuses, the FAQ - is absent
because the webinar page does not have those sections; the markup and the CSS
for them are still in the membership repo if any are wanted back. The Scalev
page's date row and its *Lo pasti pernah ngerasa* list are gone the other way
round: they were built here and then dropped, so `git show be0e70e` is where
their markup and CSS live now. The date came back later, but as the poster
above the prices rather than as that row.

## The offer

| | |
|---|---|
| Date | Selasa, 29 Desember 2026, 19.30 - 22.30 WIB |
| Where | Live via Zoom |
| Seats | 100 |
| Webinar | Rp79.000 |
| Webinar + 2 E-Book + CustomGPT | Rp128.000 |
| Stated value | Rp8.000.000 |

The first three are the webinar's own logistics, and the page states them
once, above the prices: in the poster and in the lines under it. See
[The poster and the date](#the-poster-and-the-date) for everywhere the date
lives.

The value adds up from the seven materi (Rp5.000.000) and the two bonuses
(Rp2.000.000 + Rp1.000.000), which is what the Rp79.000 seat gets. Change any
one of those numbers and the total in the `.totalbox`, the
`<meta name="description">` and the *Isi paket Webinar* list have to move with it - they
are copies of the same arithmetic.

Everything else is the second ticket's only, so none of it is in the bonus
stack or the total: the two e-books, *30 Hari Jago Trading Crypto* and *Maximum
Trading Psychology* (Rp499.000 each), and the *CustomGPT AI Profit Booster*
(Rp799.000). The page never shows above the prices, as free, what it sells
below them. The three are priced once in the second ticket - Rp1.797.000 struck
through, Rp49.000 paid - and the box under it splits that the way the offer is
built: the first e-book is what the Rp49.000 buys, the second e-book and the
CustomGPT come free with it.

### Checkout links

Both ticket buttons point at the site's own checkout on lp.cryptoteknikal.id
(built in cryptoteknikal-lms, `landing-webinar/`), Scalev being no longer used:

```
https://lp.cryptoteknikal.id/checkout
```

It carries both offers as one *Pilih Paket* choice: *Webinar Crypto Teknikal* at
Rp79.000, and *Webinar Crypto Teknikal + 2 E-Book + CustomGPT* at Rp128.000. The
second ticket's button adds `#webinar-ebook`, which picks that ticket there. The
checkout's poster is the same redrawn one as this page's.

So does every other CTA on the page - each *Daftar Webinar Sekarang*, the poster
and the sticky bar at the foot of the screen on mobile - straight to the
checkout, where both tickets are the *Pilih Paket* choice.

## Customising

Colours, type, the brand lockup, decks, the proof wall, the testimonial video,
the mentor portraits and the intro sting are all unchanged from the membership
page - bar the sting's Replay button, which this page drops (a click on the
stage still replays it, with its sound) - and its README documents each of them:
<https://github.com/CryptoTeknikal/cryptoteknikal-lp-rework#customising>

What is new here, and only here:

| what | where |
|------|-------|
| The zigzag rows, both lists (`.flip` starts the object on the left) | `.zigstack`, `.zigrow`, `.zigart` |
| Their nine objects, drawn as SVG | `#zo-ask` ... `#zo-pct` (problems), `#zo-coin` ... `#zo-chat` (reasons) |
| The problem list's closing pill | `.painsiap` |
| The list the seat buys, above the total | `.benefitbox.paketbox` |
| The box under the second ticket: its three blocks (two e-books, the CustomGPT) | `.benefitbox.pro`, `.bbextra` |
| The two offers stacked, the second's box under it | `.pricewrap`, `.pricewrap .plan + .plan`, `.plan .pflag` |
| The webinar poster and the lines under it | `.webposter`, `.webinfo` |
| The hero's pre-headline | `.prehead` |
| The mentors in the hero: the cut-out photo, the profit cards behind it, the screenshots behind them, the name cards, the line under them | `.herostage`, `.hsfront`, `.hsduo`, `.pnls`, `.pnl`, `.hsback`, `.hstrack`, `.heromentors`, `.hm`, `.hscap` |
| The hero's four numbers | `.herostats` |
| Cara lama vs cara baru | `.vsgrid`, `.vscard.old`, `.vscard.new`, `.vschips`, `.vssteps` |
| The wide AI materi card | `.mcard.mfeat`, `.mtag .new` |
| The hero's offer card: struck value, price, tags, button, 1000+ line, date | `.heroffer`, `.hotags`, `.hoproof`, `.hodate` |

Six materi reuse the membership page's module stills - `#mfig1` to `#mfig5`
and `#mfig8` - and the four unused ones are dropped from the sprite. The AI
one, `#mfigai`, is drawn here: a list of coins narrowed by an AI chip to three.
Adding another materi means bringing its `<symbol>` back from the membership repo.

### The second film

`testimoni-mahasiswa.mp4` is the channel's 89-second *Mahasiswa Dengan
Penghasilan 2 Digit Dari Trading Crypto* clip, encoded the way the membership
README describes for the first: 1280x720 at 30fps, H.264 high profile `crf 24`,
AAC 112k, `+faststart`. The busier background makes it about 18MB where the
first is 10MB. Its poster is the video's cover art as a 46KB inlined `webp`.
Both boxes share `.vidbox` and one script, and starting either film pauses the
other.

### The poster and the date

The poster above the prices is the Scalev page's own
(`tools/poster-source.webp`, 640x640 - there is no larger cut), with only the
date on its Zoom line redrawn. It is drawn in Poppins Bold at the size and
tracking that reproduce the original date's pixels, and the logo and the time
either side of it move in by half the width the new date gives up, so the line
stays centred. The poster is shown no wider than 460px, which is as far as a
640px image stays sharp.

**The date goes stale, and it lives in four places.** When the webinar moves:

1. `python3 tools/poster-date.py "Selasa, 29 Desember 2026"` - redraws the poster
   from the untouched source and inlines it into `index.html` (needs Pillow;
   Poppins Bold is fetched once into `tools/.cache/`).
2. The `.webinfo` lines under the poster, and the poster's `alt`.
3. The `<meta name="description">`.
4. The `.hodate` line in the hero's offer card.

## Notes

- The poster above the prices is a link to the checkout, since it draws a *Daftar
  Sekarang Juga!* button of its own. The films' play button sits in their bottom right
  corner, the one place neither poster draws a title.
- One scarcity line throughout: *Khusus untuk 100 orang tercepat*, the kuota the poster
  and the lines under it give.

- The fourth problem row is finished here: Scalev's image of it stops at
  "...bantuin lo mulai dengan cara yang", so the page ends it on "bener".
- Responsive down to 360px, with a sticky bottom CTA bar on mobile. It stays
  parked until the hero has scrolled away, since the hero carries its own
  button, and it parks again whenever one of the page's own buttons is on
  screen.
- `prefers-reduced-motion` disables every animation; the proof wall stops being
  a window and runs to its full height so all eight shots still show.
- The footer disclaimer covers scope of service - the academy sells education,
  not lending, fund management or any licensed financial product - and warns
  that anyone offering those in its name is an impostor.
