# Carter Yott

I make tools to improve how I study, including a quizbowl practice and clue-research app and a few Anki flashcard decks.

If you have any questions, you can contact me by [email](mailto:carteryott@icloud.com). I also write a trivia blog on [Substack](https://substack.com/@carteryott).

## Projects

### [Arabella & QBCards](https://github.com/tygerthelyon/qbcards) • [Web App](https://buzzdrill.qbdrill.workers.dev) • [Mobile Install](https://tygerthelyon.github.io/arabella/)

This repository holds **[Arabella](https://github.com/tygerthelyon/qbcards#arabella)**—my quizbowl study app for desktop, web, and mobile—alongside my five-year [Anki collection](https://github.com/tygerthelyon/qbcards#anki-decks) (12,084 notes and 35,191 cards across fine arts, geography, philosophy, history, and the sciences).

- **[Pack Analysis](https://github.com/tygerthelyon/qbcards#pack-analysis)** reads tournament packets word by word (from 700+ QBReader sets or uploaded `.docx`/`.json` packs), tracks conversion, BPA, PP20TUH, and PPB, replays your buzzes against real tournament rooms from [quizbowlstats.com](https://quizbowlstats.com/buzzpoints), and lets you share and combine stats with friends.
- **[Database & Stock Clues](https://github.com/tygerthelyon/qbcards#database)** replaces my old standalone StockFisher app inside the same browser UI: search 670,000+ question units (offline SQLite/FTS5 mirror or live QBReader) with boolean and regex queries, browse packets, and view recurring stock clues ranked by frequency and answer exclusivity—precomputed across 42,000+ answers for web and phone, and diffed against your Anki decks on desktop.
- **[Deck Drill](https://github.com/tygerthelyon/qbcards#deck-drill)** pulls real tournament tossups matching studied cards in your Anki collection and tracks your recall over time.

| Arabella: Play | Arabella: Database & Stock Clues | Anki cards |
| :---: | :---: | :---: |
| [![Arabella tossup player interface](https://raw.githubusercontent.com/tygerthelyon/qbcards/main/docs/images/arabella-play.png)](https://github.com/tygerthelyon/qbcards#pack-analysis) | [![Arabella Database search and Stock Clues interface](https://raw.githubusercontent.com/tygerthelyon/qbcards/main/docs/images/arabella-database.png)](https://github.com/tygerthelyon/qbcards#database) | [![Back of the Fur Traders Descending the Missouri card](https://raw.githubusercontent.com/tygerthelyon/qbcards/main/docs/images/cards-v2/art-back.png?v=fur-traders)](https://github.com/tygerthelyon/qbcards/blob/main/docs/card-gallery.md) |

---

### [CEDT Health & Safety Portal](https://github.com/tygerthelyon/cedt-safety) • [Live Site](https://tygerthelyon.github.io/cedt-safety/)

The health & safety site for the Centre for Emerging Device Technologies (CEDT) and the Department of Engineering Physics at McMaster University.

Built as a fast, plain HTML/CSS/JS site with no dependencies. Includes a shared layout script across 34 safety sections, full-text search over 150+ protocols and headings, and Python scripts to audit internal links and rebuild the search index.

[![CEDT Health and Safety Portal preview](https://raw.githubusercontent.com/tygerthelyon/cedt-safety/main/assets/images/cedt-home-preview.png)](https://tygerthelyon.github.io/cedt-safety/)
