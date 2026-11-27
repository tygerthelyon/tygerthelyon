# Carter Yott

I make tools to improve how I study, including a quizbowl practice and clue-research app and a few Anki flashcard decks.

If you have any questions, you can contact me by [email](mailto:carteryott@icloud.com). I also write a trivia blog on [Substack](https://substack.com/@carteryott).

## Projects

### Arabella & QBCards • [Web App](https://buzzdrill.qbdrill.workers.dev)

**Arabella** is my quizbowl study app for desktop, web, and mobile, built alongside my five-year Anki collection (15,461 notes and 40,892 cards across fine arts, literature, geography, philosophy, history, engineering physics, and the sciences).

- **Pack Analysis** reads tournament packets word by word (from 700+ QBReader sets or uploaded `.docx`/`.json` packs) with tossup and bonus timers, tracks conversion, BPA, PP20TUH, and PPB, replays your buzzes against real tournament rooms from [quizbowlstats.com](https://quizbowlstats.com/buzzpoints) (with Est. PPG, gap vs. top 10%, and solo parts), supports targeted miss/guess replay and grouped flashcard review of saved questions, and lets you share and combine stats with friends.
- **Database & Stock Clues** replaces my old standalone StockFisher app inside the same browser UI: search 670,000+ question units (offline SQLite/FTS5 mirror or live QBReader) with boolean, year/difficulty, and regex queries, browse packets (with Hide Answers and Drill this packet), and view recurring stock clues ranked by frequency, uniqueness, or pyramidality—precomputed across 42,000+ answers for web and phone, and diffed against your Anki decks on desktop.

| Arabella: Play | Arabella: Database & Stock Clues | Anki cards |
| :---: | :---: | :---: |
| [![Arabella tossup player interface](assets/arabella-play.png)](https://buzzdrill.qbdrill.workers.dev) | [![Arabella Database search and Stock Clues interface](assets/arabella-database.png)](https://buzzdrill.qbdrill.workers.dev) | ![Back of the Fur Traders Descending the Missouri card](assets/art-back.png) |

---

### [CEDT Health & Safety Portal](https://github.com/tygerthelyon/cedt-safety) • [Live Site](https://tygerthelyon.github.io/cedt-safety/)

The health & safety site for the Centre for Emerging Device Technologies (CEDT) and the Department of Engineering Physics at McMaster University.

Built as a fast, plain HTML/CSS/JS site with no dependencies. Includes a shared layout script across 34 safety sections, full-text search over 150+ protocols and headings, and Python scripts to audit internal links and rebuild the search index.

[![CEDT Health and Safety Portal preview](https://raw.githubusercontent.com/tygerthelyon/cedt-safety/main/assets/images/cedt-home-preview.png)](https://tygerthelyon.github.io/cedt-safety/)
