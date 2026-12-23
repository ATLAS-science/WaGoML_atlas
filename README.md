# WaGoML Authors Atlas

**Open the atlas: https://atlas-science.github.io/WaGoML_atlas/**

A map of the people of **WaGoML, the Workshop on Geometry and Machine Learning**: a workshop on the help that geometry gives to machine learning.

- Every circle is a person who took part in WaGoML.
- The programme has talks only, no written papers, so a line joins people who organized the workshop or gave a talk together.

Click a circle to see what the person did at WaGoML.
Type a name or a word of a title in the search box.

## Where it was held

WaGoML has its own organizers. The first meeting was held in 2016 on the joint workshop day of STOC, the symposium on theory of computing, and SoCG, the symposium on computational geometry. Since 2017 it has met with SoCG.

| Host | Conference | Years in this atlas |
|---|---|---|
| STOC | The ACM Symposium on Theory of Computing | 2016 |
| SoCG | The Symposium on Computational Geometry | 2017, 2018, 2019, 2021, 2022, 2023, 2024 |

## Where the data come from

- The programmes come from the pages of the workshop (their addresses are in data/sources/editions.tsv). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: meetings after 2024.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
