# Bookmove × Siles Press

### A working proposal for an interactive edition of *How to Reassess Your Chess*

**Prepared by Abhinav Prabhakar** · December 2026
[github.com/Abhinav-Prabhakar/Bookmove](https://github.com/Abhinav-Prabhakar/Bookmove)

---

## The short version

A chess book is an argument about a position. Digital editions usually make the reader
set that position up by hand, or read about a board that is not there. Bookmove closes
the gap: the board follows the book.

I have built the fourth edition's complete instructional text into it. This is not a
mockup or a clickable PDF. The nine chapters, the test answers, the appendix and all 485
figures have been pre-processed from the press PDF. A reader opens the book and starts
reading. Every diagram is already linked to a legal board; the original scan stays one
click away.

The private demo is ready to review. The public repository contains only the reader and
the original demonstration prose — no Siles Press text is published there.

## What the reader gets

**The page and the board, together.** Scroll the prose and the position follows. Diagrams
are not illustrations at the margin; they load onto the board with one click. The reader
can move the pieces, try the author's idea, and go back to the text without losing the
thread.

**The assessment loop, not a move list.** *How to Reassess Your Chess* teaches a way of
looking: imbalances first, moves second. Bookmove has a two-column scorecard for White's
case and Black's case, a five-step thinking wizard (look, choose, dream, judge, plan), and
an optional engine that stays off until the reader asks for a second opinion.

**A book that can be studied.** Margin notes, bookmarks, search across the whole text,
page jumping by the printed page number, Read / Study / Drill modes, a warm paper palette
and a true dark mode. On a tablet the board becomes a strip above the text; on a phone it
becomes a sheet. The reader's place, notes and scorecards are kept locally.

**Nothing to install, nothing to upload.** The edition is a static pack loaded with the
app. No account, no plugin, no server-side reader, no tracking.

## The demo, measured

| | |
|---|---|
| Source | the 653-page fourth-edition press PDF |
| Reading flow | 9 chapters, test answers and appendix |
| Words | 179,617 |
| Blocks | 4,518 |
| Figures on the page | 485 |
| Diagrams linked to the board | 485 (100%) |
| Diagrams left as scans | 0 |
| Linked without a confidence and legality check | 0 |

The fallbacks matter. A diagram was linked only when the automatic recognition pass was
confident **and** the result was a legal chess position with one king per side. The 104
that did not pass were not guessed: each was checked against enlarged page crops,
corrected by hand, and revalidated. The original scan is still one click away, so the
reader can always compare the board with the printed figure.

The demo's reading flow starts with Chapter 1. Front matter and the print index are not
in this demo; a production edition would set them with the copyright page, a linked index
and a "buy the print edition" link.

## How the edition was made

The pipeline is offline, deterministic and reusable across a publisher's list.

1. **Text and geometry.** Every page is read from the PDF text layer with its line
   positions and widths.
2. **Chapters and pages.** The printed contents becomes the chapter list; running heads
   become page anchors, including blanks and plates.
3. **Paragraphs.** Lines are grouped back into paragraphs using their measured widths,
   not guessed from line breaks. Headings, captions and prose are separated.
4. **Figures.** Square diagram regions are found on the rendered page, cropped at print
   resolution, and split when two boards share a page. Captions are parsed as captions,
   not as prose that happens to mention a diagram.
5. **Positions.** The board frame is found, the 64 squares are normalised, each piece is
   separated from the printed hatching by its silhouette, and matched against clean
   templates. Colour comes from the piece's core, not its outline.
6. **Repair and checks.** ClearScan's chess-notation substitutions are repaired (`NhS` →
   `Nh5`, `l` → `1`, split move numbers, `0-0` → `O-O`). The result is parsed by chess.js;
   only legal positions with exactly two kings are accepted.
7. **The pack.** Text, chapters, page anchors, figures and positions become a folder of
   JSON and JPEGs. The reader needs no database and no server logic.

A production pass would keep a short human review queue for any figure an editor flags.
The demo's 104 recognition fallbacks have already been through that queue, and the game
scores, boxed notes and pull-quotes were proofed against the page images. The source PDF
is missing printed pp. 303 and 352–353; those gaps are left visible rather than guessed.
The demo is the honest floor of the pipeline, not its ceiling.

## Why this is a different digital edition

A PDF viewer reproduces the page. An EPUB reflows the text. Neither knows that the
diagram on page 76 is a position, that the reader is about to be asked what White should
do, or that the same position returns in the test on page 421.

Bookmove knows. That makes possible a digital edition that is *better* than the print
book at the thing the print book is for: stopping, looking, and finding a plan. It also
gives a publisher something a scanned PDF cannot: a reason to buy the digital edition
again, and a reason to recommend it to a student.

For Siles Press specifically, *How to Reassess Your Chess* is the right flagship. It is
a method book, not a repertoire book. Its value is in the positions and the questions
asked about them — exactly what a board-linked reader is built to serve.

## Rights and delivery

- The demo was built for evaluation from a copy of the fourth edition. It is **not
  published, sold or distributed**, and it will not be. It is shared privately with Siles
  Press for review.
- A production edition would be built under a licence from Siles Press and delivered to
  Siles Press or to its customers. The pack can sit behind your existing access control,
  be hosted on your domain, or ship as a branded static app.
- The public repository stays free of licensed text, figures and recognition output.
- Publisher branding, copyright page, front matter, a linked index and print-book links
  are part of the production pass.
- The reader does not upload books, create an account, or send analytics anywhere. A
  reader's notes and scorecards stay in their browser.

## Commercial shape

Three workable structures, in increasing scope:

1. **Per-title production licence.** A fixed fee to build the edition; Siles Press
   distributes it and keeps the text rights. Bookmove supplies the reader and the pack.
2. **Revenue share.** A lower upfront fee and a share of net sales of the interactive
   edition.
3. **List licence.** A multi-title agreement: each book becomes a pack, with shared
   design, updates and a growing library.

I am proposing a **paid pilot on this title**: a 60-day production window, a review at the
end, and a decision on the other two structures after the edition has been in real
readers' hands. If the pilot does not earn its place, Siles Press keeps the edition
assets; Bookmove keeps the reader.

## What I need

- A 30-minute call to walk through the demo.
- The press PDF and permission to use the fourth edition for the pilot.
- Feedback from your editorial and production side on the recognition threshold, the
  reading experience and the fallback policy.
- If it fits: a pilot agreement.

## Appendix: a five-minute tour

1. Open the library. The fourth edition is the shelf; the bundled sample sits beside it
   as a separate book.
2. **Start reading.** The board is already on Diagram 1. Scroll and it follows the prose.
3. Scroll to a diagram. Cards marked **board-linked** load the recognised position;
   cards marked **scanned** show the original page crop. Try both.
4. Open **Study** for the scorecard and the thinking wizard. Name the imbalances for
   White and Black before you touch the engine.
5. Add a margin note, search the book, switch to dark mode, then narrow the window to a
   tablet or phone width.
6. Open **Library → Import your PDF** to see the local path a reader uses for a book they
   already own. The PDF never leaves the tab.

**Technical shape.** React 19, TypeScript, Vite, chess.js, chessground, Stockfish 19 Lite
in a worker, PDF.js for local import. The edition is a static folder of JSON and images;
any static host will do.

**Contact.** Abhinav Prabhakar · [@Abhinav-Prabhakar](https://github.com/Abhinav-Prabhakar) ·
[github.com/Abhinav-Prabhakar/Bookmove](https://github.com/Abhinav-Prabhakar/Bookmove)
