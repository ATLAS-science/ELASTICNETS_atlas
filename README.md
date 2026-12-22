# ELASTICNETS Authors Atlas

**Open the atlas: https://atlas-science.github.io/ELASTICNETS_atlas/**

A map of the people of **ELASTICNETS, the International Workshop on Elastic Networks Design and Optimisation**: a workshop of a Spanish research network on "elastic" networks: optical and mobile networks that stretch or shrink to carry just as much traffic as is needed.

- Every circle is a person who took part in ELASTICNETS.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at ELASTICNETS.
Type a name or a word of a title in the search box.

## Where it meets

ELASTICNETS has its own organizers. It met five times from 2016 to 2018: with ONDM in 2016, with IWQoS in 2017, and three times on its own in Spain.

| Host | Conference | Years in this atlas |
|---|---|---|
| ONDM | International Conference on Optical Network Design and Modeling | 2016 |
| IWQoS | IEEE/ACM International Symposium on Quality of Service | 2017 |

## Where the data come from

- The papers come from the pages of the workshop. Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the exact titles of the papers of 2016 (they are shortened here) and the full author lists of two papers of October 2017.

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
