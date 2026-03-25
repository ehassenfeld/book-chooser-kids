# Book Chooser for Kids

A weighted ranking tool for ~250 books suited to advanced young readers (ages 8–14). Adjust sliders to prioritize what matters — readability, plot-driven pacing, target age, and recency — and the table re-ranks in real time.

## Features

- **Weighted ranking** across four dimensions with instant re-ranking
- **Filterable columns** for genre, readability, plot score, age floor, and series vs. standalone
- **Search** by title or author
- **Libby integration** — check ebook and audiobook availability at Berkeley Public Library via OverDrive's API (on-demand, not automatic)

## Dataset

251 books spanning dystopian, sci-fi, mystery/thriller, realistic fiction, historical fiction, adventure, fantasy, horror, humor, and graphic novels. Mix of YA and accessible adult literary fiction, from classics (To Kill a Mockingbird, Lord of the Flies) to recent YA (Scythe, The Hunger Games, Keeper of the Lost Cities).

## How it works

Everything runs client-side in a single HTML file with no build step. Book data is embedded as inline JSON. The only external call is the optional Libby availability check, which hits OverDrive's Thunder API.

## Built with

Claude Code (Anthropic) — both the code and the dataset.
