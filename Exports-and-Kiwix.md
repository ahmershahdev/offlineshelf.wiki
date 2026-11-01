# Exports and Kiwix

| Format | What you get | Limit | Kept |
|---|---|---|---|
| TSV | Title, page ID, revision ID, with `#` licence lines | none (100,000 per list) | made on request |
| HTML bundle | Zip: one page per article, local links, index, attribution | 1,000 articles | 7 days |
| ZIM | One file for Kiwix: same pages, full-text search, library metadata | 1,000 articles | 7 days |

## USB stick or laptop

Unzip the HTML bundle and open `index.html`. No server, no install.

## School or clinic server

```bash
unzip offlineshelf-12-v4.zip -d /srv/shelf
cd /srv/shelf && python3 -m http.server 8000
# devices on the same Wi-Fi open http://<server-address>:8000
```

## Kiwix

Choose *Make ZIM file for Kiwix*, download it, and open it in Kiwix on Android, iOS, Windows, macOS or Linux, or copy it to a Kiwix hotspot. For collections over 1,000 articles, feed the TSV titles to [mwoffliner](https://github.com/openzim/mwoffliner).

## Attribution

Wikipedia text is CC BY-SA 4.0. Every export already credits the authors (a history link per article) and carries the licence; keep the attribution page with the files when you share them. Images are linked, not copied.

## Reading a TSV in Python

```python
import pandas as pd
df = pd.read_csv("offlineshelf-12-v4.tsv", sep="\t", comment="#")
```
