# Complete Jira Wiki Markup Syntax

## Table of Contents
- [Text Effects](#text-effects)
- [Links](#links)
- [Lists](#lists)
- [Tables](#tables)
- [Code Blocks](#code-blocks)
- [Panels](#panels)
- [Images and Media](#images-and-media)
- [Anchors](#anchors)

## Text Effects

| Notation | Result |
|----------|--------|
| `*strong*` | Bold |
| `_emphasis_` | Italic |
| `??citation??` | Citation style |
| `-deleted-` | Strikethrough |
| `+inserted+` | Underlined |
| `^superscript^` | Superscript |
| `~subscript~` | Subscript |
| `{{monospaced}}` | Monospace/code |
| `{color:red}text{color}` | Colored text |

## Links

### External Links
```
[http://example.com]                    URL displayed as-is
[Link Text|http://example.com]          URL with custom text
[mailto:user@example.com]               Email link
[file:///c:/temp/foo.txt]               Local file
[file:///z:/share/doc.txt]              Network share
```

### Internal Links
```
[#anchor]                               Anchor on same page
[^attachment.ext]                       Link to attachment
[~username]                             User profile link (with icon, sends notification)
[Page Title#anchor]                     Anchor on different page
```

### Issue Links
Issue keys like `PROJ-123` are automatically converted to links.

## Lists

### Bullet Lists
```
* Item one
* Item two
** Nested item
*** Double nested
* Item three
```

Alternative with dash:
```
- Item one
- Item two
```

### Numbered Lists
```
# First
# Second
## Nested 2.1
## Nested 2.2
# Third
```

### Mixed Lists
```
# Numbered
#* Bullet under numbered
#* Another bullet
# Back to numbered

* Bullet
*# Numbered under bullet
* Back to bullet
```

## Tables

Headers use double pipes `||`, data uses single pipes `|`:

```
||Name||Role||Status||
|Alice|Developer|Active|
|Bob|Designer|On leave|
```

**Note:** No alignment syntax available. Use panels or formatting within cells for emphasis.

## Code Blocks

### With Syntax Highlighting
```
{code:java}
public class Example {
    public static void main(String[] args) {
        System.out.println("Hello");
    }
}
{code}
```

### With Title
```
{code:title=Example.py|borderStyle=solid}
def hello():
    return "world"
{code}
```

### Supported Languages
actionscript, ada, applescript, bash, c, c#, c++, css, erlang, go, groovy, haskell, html, java, javascript, json, lua, nyan, objc, perl, php, python, r, ruby, scala, sql, swift, visualbasic, xml, yaml

### No Formatting (Plain Preformatted)
```
{noformat}
Text here preserves whitespace
No *formatting* is applied
Special chars shown literally
{noformat}
```

## Panels

### Basic
```
{panel}
Content here
{panel}
```

### With Title
```
{panel:title=Important}
Content here
{panel}
```

### Full Styling
```
{panel:title=Warning|borderStyle=dashed|borderColor=#ccc|titleBGColor=#F7D6C1|bgColor=#FFFFCE}
Content here
{panel}
```

**Panel attributes:**
- `title` - Panel title text
- `borderStyle` - solid, dashed, etc.
- `borderColor` - Hex color for border
- `borderWidth` - Border thickness
- `bgColor` - Background color (hex)
- `titleBGColor` - Title bar background (hex)

## Images and Media

### Basic Image
```
!http://example.com/image.png!          External URL
!attached-image.png!                    Attached file
```

### With Attributes
```
!image.png|thumbnail!                   Thumbnail size
!image.png|width=300!                   Specific width
!image.png|align=right,vspace=4!        Multiple attributes
```

**Image attributes:**
- `thumbnail` - Show as thumbnail
- `align` - left, right, center
- `width` / `height` - Pixels
- `vspace` / `hspace` - Vertical/horizontal spacing
- `border` - Border width

### Embedded Media
```
!video.mov!
!video.mov|width=300,height=400!
```

Supported: .swf, .mov, .wma, .wmv, .rm, .ram, .mp3

## Anchors

### Create an Anchor
```
{anchor:section-name}
```

### Link to Anchor
```
[#section-name]                         Same page
[Other Page#section-name]               Different page
```
