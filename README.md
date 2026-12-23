# md-studio-ext-sample
A sample extension for Voalc Markdown studio markdown quirks.

Provide underline to `++text++` (inst tag) and change behaviour of `:::note` to note (aside tag)

```json

{
  // Extension schema version. Identifies the configuration format version.
  "format": 1,

  // Unique identifier for this extension.
  "name": "sample",

  // Semantic version of this extension (MAJOR.MINOR.PATCH).
  "version": "1.1.0",

  // Human-readable extension title displayed in the extension interface.
  "title": "Sample: inserts and notes",

  // Short description explaining the syntax features provided by this extension.
  "about": "++text++ is underlined; :::note makes a side note",

  // Inline syntax extensions. These define custom delimiters
  // that wrap text within an inline HTML element or dialect-specific output.
  "inline": [
    {
      // Internal name used to identify this inline rule.
      "name": "ins",

      // Opening delimiter that starts the inline syntax.
      "open": "++",

      // Closing delimiter that ends the inline syntax.
      "close": "++",

      // HTML element generated when this syntax is parsed.
      "tag": "ins",

      // Output mappings for supported Markdown dialects.
      "as": {
        // GitHub Flavored Markdown: preserve the semantic HTML tag.
        "gfm": "tag",

        // CommonMark: preserve the semantic HTML tag.
        "cm": "tag",

        // Reddit Markdown: convert the syntax to italic formatting.
        "reddit": {
          "open": "*",
          "close": "*"
        }
      }
    }
  ],

  // Block-level syntax extensions. These define custom markers
  // that represent complete blocks of content.
  "blocks": [
    {
      // Internal name used to identify this block rule.
      "name": "note",

      // Marker following the block delimiter (e.g. :::note).
      "marker": "note",

      // HTML element generated for the parsed block.
      "tag": "aside",

      // Output mappings for supported Markdown dialects.
      "as": {
        // Convert the block into a Markdown blockquote for GFM.
        "gfm": "quote",

        // Convert the block into a Markdown blockquote for Reddit.
        "reddit": "quote",

        // Convert the block into a Markdown blockquote for CommonMark.
        "cm": "quote"
      }
    }
  ],

  // Custom output dialect definitions.
  // These allow the extension to define alternative formatting
  // conventions for exporting parsed Markdown content.
  "dialects": [
    {
      // Unique identifier used internally for this dialect.
      "name": "bbcode",

      // Human-readable name displayed in the dialect selector.
      "label": "BBCode",

      // Base dialect whose parsing and fallback behavior is inherited.
      "base": "txt",

      // Formatting rules used when converting AST nodes into BBCode.
      "styles": {
        // Bold text: [b]text[/b]
        "strong": {
          "open": "[b]",
          "close": "[/b]"
        },

        // Italic text: [i]text[/i]
        "em": {
          "open": "[i]",
          "close": "[/i]"
        },

        // Strikethrough text: [s]text[/s]
        "del": {
          "open": "[s]",
          "close": "[/s]"
        },

        // Hyperlinks: [url=https://example.com]text[/url]
        // {url} is replaced with the actual link destination.
        "link": {
          "open": "[url={url}]",
          "close": "[/url]"
        },

        // Blockquotes: [quote]quoted content[/quote]
        "quote": {
          "open": "[quote]",
          "close": "[/quote]"
        }
      }
    }
  ]
}
```
