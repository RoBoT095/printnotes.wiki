# How To Use the Syntax!

This is a guide for what Markdown and HTML syntax the app currently supports.

## Headings

| Markdown | HTML | Rendered Output |
| - | - | - |
| `# Heading 1` | `<h1>Heading 1</h1>` | <h1>Heading 1</h1> |
| `## Heading 2` | `<h2>Heading 2</h2>` | <h2>Heading 2</h2> |
| `### Heading 3` | `<h3>Heading 3</h3>` | <h3>Heading 3</h3> |
| `#### Heading 4` | `<h4>Heading 4</h4>` | <h4>Heading 4</h4> |

## Emphasis

### Bold

| Markdown | HTML | Rendered Output |
| - | - | - |
| `This is **bold**` | `This is <strong>bold</strong>` | This is <b>bold</b> |
| `Another way to __bold__` | `Another way to <strong>bold</strong>` | Another way to <b>bold</b> |

### Italic

| Markdown | HTML | Rendered Output |
| - | - | - |
| `This is *italicized*` | `This is <em>italicized</em>` | This is <em>italicized</em> |
| `Another way to _italicized_` | `Another way to <em>italicized</em>` | Another way to <em>italicized</em> |

### Highlight

| Markdown | Rendered Output |
| - | - |
| `How to ==Highlight==` | How to <mark>Highlight</mark> |

### Strikethrough

| Markdown | Rendered Output |
| - | - |
| `How to ~~Strikethrough~~` | How to <s>Strikethrough</s> |

## Blockquotes

### Single Quote
Text:

`> Peter Piper picked a peck of pickled peppers`

Rendering:

> Peter Piper picked a peck of pickled peppers

### Multiline Quotes

Text:

```
> Peter Piper picked a peck of pickled peppers`
>
> A peck of pickled peppers Peter Piper picked.`
```

Rendering:

> Peter Piper picked a peck of pickled peppers
>
> A peck of pickled peppers Peter Piper picked.

Use `<br/>` to force break quote to the next line
```
> Peter Piper picked a peck of pickled peppers<br/>
> A peck of pickled peppers Peter Piper picked.
```
> Peter Piper picked a peck of pickled peppers<br/>
> A peck of pickled peppers Peter Piper picked.

Otherwise, it would look like this:
> Peter Piper picked a peck of pickled peppers
> A peck of pickled peppers Peter Piper picked.

### Nested Quotes

Text:

```
> Peter Piper picked a peck of pickled peppers
>
> A peck of pickled peppers Peter Piper picked.
>
> If Peter Piper picked a peck of pickled peppers,
>
>> Where's the peck of pickled peppers that Peter Piper picked?
```

Rendering:

> Peter Piper picked a peck of pickled peppers
>
> A peck of pickled peppers Peter Piper picked.
>
> If Peter Piper picked a peck of pickled peppers,
>
>> Where's the peck of pickled peppers that Peter Piper picked?

## Lists

### Unordered List

| Markdown | HTML | Rendered Output |
| - | - | - |
| `- First item`<br/>`- Second item` | `<ul>`<br/>` <li>First item</li>`<br/>` <li>Second item</li>`<br/>`</ul>` | <ul><li>First item</li><li>Second item</li></ul> |
| `* First item`<br/>`* Second item` | `<ul>`<br/>` <li>First item</li>`<br/>` <li>Second item</li>`<br/>`</ul>` | <ul><li>First item</li><li>Second item</li></ul> |
| `- First item`<br/>` - Indented item`<br/>`- Second item` | `<ul>`<br/>` <li>First item</li>`<br/>` <ul>`<br/>`  <li>Indented item</li>`<br/>` </ul>`<br/>` <li>Second item</li>`<br/>`</ul>` | <ul><li>First item</li><ul><li>Indented item</li></ul><li>Second item</li></ul> |

### Ordered List

| Markdown | HTML | Rendered Output |
| - | - | - |
| `1. First item`<br/>`2. Second item` | `<ol>`<br/>` <li>First item</li>`<br/>` <li>Second item</li>`<br/>`</ol>` | <ol><li>First item</li><li>Second item</li></ol> |
| `1. First item`<br/>` 1. Indented item`<br/>`2. Second item` | `<ol>`<br/>` <li>First item</li>`<br/>` <ol>`<br/>`  <li>Indented item</li>`<br/>` </ol>`<br/>` <li>Second item</li>`<br/>`</ol>` | <ol><li>First item</li><ol><li>Indented item</li></ol><li>Second item</li></ol> |

## Checkboxes

For an unchecked checkbox, use `- [ ]`:
- [ ] Unchecked

For checked checkboxes, use `- [x]`:
- [x] Checked

## Code and Code Blocks

You can use single backticks (\`) on either \`side\` to wrap `code` or you can use three to make code blocks
> Add coding language in front of the first three backticks for code syntax styles.

Text:

\```Dart<br/>
import 'package:flutter/material.dart';

class HomePage extends StatelessWidget {<br/>
}<br/>
\```

Rendering:

```Dart
import 'package:flutter/material.dart';

class HomePage extends StatelessWidget {
}
```

## Horizontal Rule

To create a horizontal rule, use either three asterisks (\***), dashes (\---), or underscores (\___) with empty lines above and below for better compatibility

Looks like this:

***

## Links

### Web link
| Markdown | HTML | Rendered Output |
| - | - | - |
| `[GitHub Link](https://github.com/)` | `<a href="https://github.com/">GitHub Link</a>` | <a href="https://github.com/">GitHub Link</a> |

### WikiLinks

To link to other files in your main folder, you can do `[[file.md]]` that will take you to said file, you can also use full `[[/storage/emulated/Documents/Notes/file.md]]` or relative path `[[Notes/file.md]]` as well, be it a markdown file, image, or pdf. You can also add custom names to it like this `[[file.md|My Notes]]` which will show up as [My Notes](#wikilinks).

## Images

### From Web

| Markdown | HTML | Rendered Output |
| - | - | - |
| `![Nature](https://live.staticflickr.com/689/20815840526_ce0c35ce7d_b.jpg)` | `<img src="https://live.staticflickr.com/689/20815840526_ce0c35ce7d_b.jpg" alt="Nature" />` | <img src="https://live.staticflickr.com/689/20815840526_ce0c35ce7d_b.jpg" alt="Nature" /> |

### Local
For local images that exist in the main folder used by app, you can use just the name of the file, full path, or relative path ex:
```markdown
![](localImg.png)
or
![](/storage/1C10-3618/Documents/Notes/IMGs/localImg.png)
or
![](IMGs/localImg.png)
```

## Tags

Tags will only work if they are first on a new line

You can remove the space between the pound sign (\#) and the title, so instead of a header for a tag<br/>
Looks like this:<br/>
\#Tag = <mark>#Tag</mark>
> Note: the background color will match primary color of the theme you selected in app instead of yellow

## Superscript and Subscript

To have characters appear higher (superscript) or lower (subscript), you can do it like this:

| Markdown | Rendered Output |
| - | - |
| `X^2^` | X<sup>2</sup> |
| `H~2~O` | H<sub>2</sub>O |

## Escaping Syntax Characters

You can escape formatting syntax by using a backslash (\\) like \\` or \\> or \\#