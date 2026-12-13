<p align="center">
  <img src="public/icon.svg" width="64" height="64" alt="Bookmove" />
</p>

<h1 align="center">Bookmove</h1>

<p align="center"><em>A chess book is an argument about a position. Keep the position in front of you while you read.</em></p>

<p align="center">
  <a href="https://github.com/Abhinav-Prabhakar/Bookmove/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/Abhinav-Prabhakar/Bookmove?style=flat&color=8C2F39&label=stars"></a>
  <img alt="React 19" src="https://img.shields.io/badge/React-19-8C2F39?logo=react&logoColor=FAF7F0">
  <img alt="TypeScript 7" src="https://img.shields.io/badge/TypeScript-7-2C5AA0?logo=typescript&logoColor=white">
  <img alt="Vite 8" src="https://img.shields.io/badge/Vite-8-7053A8?logo=vite&logoColor=white">
  <img alt="chess.js" src="https://img.shields.io/badge/chess.js-1.4-17786B">
  <img alt="Stockfish 19" src="https://img.shields.io/badge/Stockfish-19-1C1B18">
</p>

<p align="center">
  <img alt="Local first" src="https://img.shields.io/badge/local--first-8C2F39">
  <img alt="No tracking" src="https://img.shields.io/badge/no%20tracking-ever-17786B">
  <img alt="Bring your own book" src="https://img.shields.io/badge/bring%20your%20own-book-B4761C">
  <img alt="PRs welcome" src="https://img.shields.io/badge/PRs-welcome-6E675B">
</p>

<p align="center">
  <a href="https://abhinav-prabhakar.github.io/Bookmove/"><b>Open the live demo →</b></a>
</p>

<img src="docs/shots/reader-light.png" alt="Bookmove reading a chapter with the board and move list docked at the right" width="100%" />

Bookmove keeps the board in front of you while you read. Every paragraph can carry a
position; scroll and the board follows. When the book stops to ask a question, the
scorecard is already there: **name the imbalances, pick a side, dream the position, say
the plan.** The engine can wait.

The bundled edition is original demo prose over real annotated positions. Your own
books come in through a PDF you already own — parsed, page-anchored and stored entirely
in your browser. A publisher edition is the same reader with a pre-processed pack: the
press PDF becomes chapters, page anchors, figures and, where the recognition pass is
confident, a position for every diagram.

## The loop

Bookmove is built around Silman's assessment loop, not around a move list.

1. **Look.** List what actually matters in the position: the imbalances.
2. **Choose.** Decide which side owns more of them.
3. **Dream.** Move the pieces into the position you want to reach.
4. **Judge.** Say who stands better, and why.
5. **Plan.** Write the one sentence you would play by.

The scorecard is the instrument. The engine is a second opinion, and only after you
have one of your own.

<table>
  <tr>
    <td width="50%"><img src="docs/shots/wizard-light.png" alt="The Bookmove thinking technique, step one: choose the imbalances" /></td>
    <td width="50%"><img src="docs/shots/drill-light.png" alt="A Bookmove drill: find the move from the position" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Think it through.</b> Six steps from board to card.</sub></td>
    <td align="center"><sub><b>Then drill it.</b> The same position, without the prose.</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="60%"><img src="docs/shots/reader-dark.png" alt="Bookmove in dark mode" /></td>
    <td width="40%"><img src="docs/shots/scorecard-light.png" alt="The two-column imbalance scorecard beside the board" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>True dark.</b> Same paper logic, no blue glow.</sub></td>
    <td align="center"><sub><b>The scorecard.</b> White's case, Black's case, your call.</sub></td>
  </tr>
</table>

## What is inside

**Reading**
- Scroll-synced board, with a draggable rail of every position in the chapter
- Board-first diagrams with imbalance tags, book notes, scans one click away, and
  previous/next figure navigation
- Replayable lines quoted in the prose, with a branching variation explorer beside the board
- Diagram study cards turned into drills and spaced review, labelled **Book move** or
  **Engine's choice** — the app never passes an engine answer off as the author's
  Chapter 1 alone offers 33 drills, from 1,047 across the book.
- Game cards, exercises, callouts and margin notes
- Figurine algebraic notation; every move, square and piece in the prose is live
- Printed page numbers, page markers and jump-to-page
- Read / Study / Drill modes, warm paper and true dark, tablet strip and mobile sheet

**Assessment**
- Two-column Imbalance Scorecard: White's case and Black's case, side by side
- Explainable imbalance hints — the app offers, you decide
- Dream position, verdict, plan and side fields per position
- Stockfish behind a switch, off by default, with an eval bar you can hide

**Your copy**
- **Library → Import your PDF.** Chapters come from the printed contents; page anchors
  come from the running heads; diagrams are cropped out of the rendered pages
- The PDF never leaves the tab. Packs live in IndexedDB, not on a server
- The public build ships only the demo edition; licensed editions load from a private
  pack served beside the app

<table>
  <tr>
    <td width="58%"><img src="docs/shots/library-light.png" alt="The Bookmove library with the demo edition and an own-edition card" /></td>
    <td width="42%"><img src="docs/shots/import-done.png" alt="A 653-page PDF imported locally: 9 chapters, 483 diagrams, 198.3k words" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>One shelf.</b> A demo edition and the book you own.</sub></td>
    <td align="center"><sub><b>One import.</b> Text, chapters, pages and diagrams, locally.</sub></td>
  </tr>
</table>

## Bring your own book

Open **Library → Import your PDF**. Bookmove reads the file in your browser, finds the
contents, maps the printed page numbers, groups the text back into paragraphs and crops
the chess diagrams out of the page images. It finishes with a pack you can read with the
same board, scorecard and notes.

What it does today, honestly:

- **Imported diagrams are scans, not positions.** The card says so and leaves the board
  alone. The recognition pass used for publisher editions is not part of the local
  importer yet; bringing it into the browser is the next import milestone.
- **Text quality follows the PDF's text layer.** A clean digital PDF reads best. A
  scan-only PDF needs OCR before import.
- **Local means local.** An imported pack belongs to this browser profile; there is no
  sync or account.

The public demo contains no text from *How to Reassess Your Chess*. It is a demonstration
edition written for Bookmove. The importer exists so a reader can study a book they
already own; it is also the bridge a publisher would use to ship a licensed pack.

## Licensed editions

A publisher edition is built offline from the press PDF: chapters from the printed
contents, page anchors from the running heads, paragraphs rebuilt from the text layer,
figures cropped from the rendered pages, and piece recognition for the diagrams that can
be placed with confidence. The pack is a folder of JSON and JPEGs; the reader needs no
server, database or account.

The private Siles Press demo takes the fourth edition's instructional text, test answers
and appendix through that pipeline: 9 chapters, 485 figures, 4,518 blocks and 179.6k
words. Every diagram is linked to a legal board; the 104 scans that once fell back from
automatic recognition were hand-checked against enlarged crops, corrected and revalidated,
and the original scan remains one click away. No guessed position is ever shown as a book
position. The text is the press PDF's text layer with ClearScan's systematic substitutions
repaired; game scores, boxed notes, pull-quotes and the printed diagram order were proofed
against the page images. Two leaves missing from the source PDF are noted in `plan.md`.

The licensed text and images are **not** in this repository. The public build contains
only the demo edition; a licensed pack is served beside a private build and is
gitignored.

<table>
  <tr>
    <td width="68%"><img src="docs/shots/tablet.png" alt="Bookmove on a tablet, with the board strip above the text" /></td>
    <td width="32%"><img src="docs/shots/mobile.png" alt="Bookmove on a phone, with the floating board over the text" /></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Tablet.</b> A board strip stays above the page.</sub></td>
    <td align="center"><sub><b>Phone.</b> The book first; tap the board for the full sheet.</sub></td>
  </tr>
</table>

## Run it

```bash
npm install
npm run dev
```

Then open the local URL. `npm run build` produces the static site; `npm run build:pages`
builds the public GitHub Pages bundle into `docs/` with base-aware asset paths and
physically excludes `public/edition`. There is no backend and no build-time secret.

<details>
<summary><b>Under the hood</b></summary>

- **React 19 + TypeScript 7 + Vite 8**, hand-written CSS design system
- **chessground** board, **chess.js** rules, **Zustand** state with persistence
- **pdf.js** for local import, **Stockfish 19 Lite** in a worker for optional analysis
- **Source Serif 4** and **Inter** self-hosted; Merida and Cburnett pieces from Lichess
- A single board snapshot is driven by scroll, diagrams, games, notation, or a manual
  move; `followBoard` and `pinned` decide who wins
- No CI by design — typecheck, build and smoke tests run locally

</details>

## Roadmap

The plan and the honest progress tracker live in [plan.md](plan.md). The next milestones
are the recognition pass in the browser, answer scoring and SRS polish, and a scorecard
export that can be printed or shared.

## Credits

Piece artwork from [Lichess](https://lichess.org). Board logic by
[chessground](https://github.com/lichess-org/chessground) and
[chess.js](https://github.com/jhlywa/chess.js). Engine by
[Stockfish](https://stockfishchess.org) (GPLv3). PDF parsing by
[PDF.js](https://mozilla.github.io/pdf.js/). Source Serif 4 and Inter are licensed under
the SIL Open Font License.

<p align="center"><sub>Built for the paperback on your desk.</sub></p>
