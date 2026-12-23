# md-studio-ext-sample
A sample extension for Voalc Markdown studio markdown quirks.

Provide underline to `++text++` (inst tag) and change behaviour of `:::note` to note (aside tag)

```json
{
  "format": 1,
  "name": "sample",
  "version": "1.1.0",
  "title": "Sample: inserts and notes",
  "about": "++text++ is underlined; :::note makes a side note",
  "inline": [
    {
      "name": "ins",
      "open": "++",
      "close": "++",
      "tag": "ins",
      "as": { "gfm": "tag", "cm": "tag", "reddit": { "open": "*", "close": "*" } }
    }
  ],
  "blocks": [
    {
      "name": "note",
      "marker": "note",
      "tag": "aside",
      "as": { "gfm": "quote", "reddit": "quote", "cm": "quote" }
    }
  ],
  "dialects": [
    {
      "name": "bbcode",
      "label": "BBCode",
      "base": "txt",
      "styles": {
        "strong": { "open": "[b]", "close": "[/b]" },
        "em": { "open": "[i]", "close": "[/i]" },
        "del": { "open": "[s]", "close": "[/s]" },
        "link": { "open": "[url={url}]", "close": "[/url]" },
        "quote": { "open": "[quote]", "close": "[/quote]" }
      }
    }
  ]
}
```
