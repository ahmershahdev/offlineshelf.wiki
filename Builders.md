# Builders

| You have | Use | Notes |
|---|---|---|
| A topic Wikipedia already groups | **Category** | Depth 0 to 5, loop-safe |
| Things with a property: rivers, laureates, drugs | **Wikidata** | A SPARQL query, items mapped to articles |
| A syllabus or reading list | **Pasted titles** | Up to 20,000, redirects followed |
| What people actually read | **Pageviews** | Top N (up to 1,000) for a month |
| Two or more lists | **Combination** | See [[Combinations]] |

## Category

`{"kind": "category", "category": "Vaccines", "depth": 2}`

Breadth-first through subcategories down to the depth. Type the name with or without `Category:`; on other languages leave out the local prefix (`Impfstoff`, not `Kategorie:Impfstoff`). Every article is pinned to its revision at build time. Report: categories visited, depth reached, loops skipped.

## Wikidata

```sparql
SELECT ?item WHERE {
  ?item wdt:P31 wd:Q4022 ;   # instance of: river
        wdt:P17 wd:Q843 .    # country: Pakistan
}
```

Each row becomes one item: `?item` if your query selects it, otherwise the first variable holding a Wikidata item. Items without an article on your wiki are listed in the report. 10,000 characters, 60 second limit.

## Pasted titles

One per line. Titles are normalised the way MediaWiki does it (underscores, spacing, first letter except on Wiktionary). Redirects are followed; missing, invalid and non-article titles are reported, never silently dropped.

## Pageviews

`{"kind": "pageviews", "year": 2026, "month": 8, "limit": 1000}`

The main page, `Special:` pages, project pages and files are removed and listed in the report.

## Reading the report

Report lists show their first 100 entries; `<name>_total` says how many there were. Typical keys: `found`, `redirected`, `missing`, `invalid`, `not_articles`, `items_without_article`, `skipped`.
