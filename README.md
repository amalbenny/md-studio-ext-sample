# md-studio-ext-sample
A sample extension for Voalc Markdown studio markdown quirks.

Provide underline to `++text++` (inst tag) and change behaviour of `:::note` to note (aside tag)

```json

{
  "format": 1,
  "name": "sample",
  "version": "1.0.0",
  "title": "Sample: inserts and notes",
  "about": "++text++ is underlined; :::note makes a side note",
  "inline": [{ "name": "ins", "open": "++", "close": "++", "tag": "ins" }],
  "blocks": [{ "name": "note", "marker": "note", "tag": "aside" }]
}
```