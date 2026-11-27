# .xd futureproof crossword format 4.0-draft

.xd is a corpus-oriented format, modeled after the simplicity and intuitiveness of the markdown format.  It supports 99.99% of published crosswords, and is intended to be convenient for bulk analysis of crosswords by both humans and machines, from the present and into the future.

## Tools

* The [`xdformat`](../README.md) Python package in this repo has the reference parser and serializer, and converters from Across-Lite .puz (`puz2xd`) and .ipuz (`ipuz2xd`).

* The full download/convert/analyze pipeline, including converters for other publisher-specific formats, lives at [century-arcade/xd](https://github.com/century-arcade/xd). Its validator is on PyPI as [`xdlint`](https://pypi.org/project/xdlint/) (`pip install xdlint`, or `uvx xdlint`).

## Full Example

This is the oldest rebus crossword from the New York Times (found by `grep -r Rebus crosswords/nytimes | sort`), available thanks to the huge effort of the [Pre-Shortzian Puzzle Project](http://www.preshortzianpuzzleproject.com/):

    ## Metadata
    
    Title: New York Times, Saturday, January 1, 1955
    Author: Anthony Morse
    Editor: Margaret Farrar
    Rebus: 1=HEART 2=DIAMOND 3=SPADE 4=CLUB
    Date: 1955-01-01

    ## Grid

    1ACHE#ADAM#2LIL
    BLUER#GULL#MATA
    EATIN#APEX#ICER
    ATAR#TILE#SNEAK
    TEN#MANI#ITE###
    ##DRUB#CANASTAS
    FADED#BAGGY#OIL
    ONES#KATES#TUNA
    ETA#JOKER#JORUM
    SILLABUB#SOON##
    ###ACE#RUIN#ARK
    3WORK#JINX#4MAN
    BIRD#WADS#SCENE
    ISLE#EDGE#PANEL
    DEER#BEET#ARTEL

    ## Clues

    A1. Sadness. ~ HEARTACHE
    A6. Progenitor. ~ ADAM
    A10. Mae West stand-by. ~ DIAMONDLIL
    [...]

    D1. Vital throb. ~ HEARTBEAT
    D2. Having wings. ~ ALATE
    D3. Start the card game. ~ CUTANDDEAL
    [...]

## Format specification

The .xd format is a simple UTF-8 text file, and can often be 7-bit ASCII clean.

A file is divided into sections.  A section should start with a
`## [Section Name]` heading, which declares the lines after it as that section.
Headings are case-insensitive, and a section whose heading is not `"metadata"`,
`"grid"`, `"bars"`, `"clues"` or `"design"` is ignored.  Order is unimportant.
Other sections in common use are listed in
[Community conventions](#community-conventions).

### Implicit sections

Headings are not required.  In a file with no headings at all, sections are
delineated by two or more blank lines (3 consecutive newlines (0x0A)) and are
read in a fixed order: metadata, grid, clues, and then notes for anything
following.  The full example above can be written this way:

    Title: New York Times, Saturday, January 1, 1955
    Author: Anthony Morse
    Editor: Margaret Farrar
    Rebus: 1=HEART 2=DIAMOND 3=SPADE 4=CLUB
    Date: 1955-01-01


    1ACHE#ADAM#2LIL
    BLUER#GULL#MATA
    [...]


    A1. Sadness. ~ HEARTACHE
    A6. Progenitor. ~ ADAM
    [...]

A design section or a bars section has no place in that order, so a file
using one needs headings.  [Nearly every .xd file written so far is headingless, so this form
stays supported; new files should use headings.]

### Metadata

The metadata section is a set of metadata fields, one per line, each a
`Key: value` pair.  The spec gives a meaning to one field, Rebus (see
[Grid](#grid)).  The fields in common use, such as Title and Author, are
listed in [Community conventions](#community-conventions).  A reader
ignores a field it does not know.  Multiple fields with the same key are not
allowed.

Field keys are case-insensitive: `Title:`, `title:`, and `TITLE:` are
equivalent.

The value of a metadata field may carry inline markup for italics, links,
images and more; the syntax is given in [xdown Formatting](#xdown-formatting)
below.

### Grid

Optional leading whitespace and trailing whitespace on each line.  Never any
whitespace between characters in a grid line.

One line per row.  One Unicode codepoint per cell.  Cell contents of more
than one codepoint -- including multi-codepoint graphemes, such as emoji with
modifiers -- are represented as rebuses.

For the grid:

* Uppercase A-Z refer to that letter in the solution
* Either '#' or '.' is a block
* '\_' means a spacer or non-existing block (usually on the edges)
* '?' is an unfilled cell: a cell that takes a letter, but whose solution is
  not known, as in a grid still being constructed, or a puzzle whose solution
  is missing or only partly recovered
* Any other character is assumed to be a rebus lookup

Digits, most symbols other than '#', '.', '\_' and '?', and printable unicode
characters (if needed) can be used to indicate rebus cells.  The 'Rebus'
field provides the translation:

    Rebus: 1=ONE 2=TWO 3=THREE

The same key may be assigned more than one value; such a cell accepts any one
of its values (a Schrödinger cell):

    Rebus: 1=O 1=A

### Bars (optional section)

A `## Bars` section holds the bars of a barred grid.  It is a grid of the same
dimensions as the puzzle grid, with one character per cell:

* '.' -- no bar
* '|' -- a bar on the cell's left edge
* '-' -- a bar on the cell's top edge
* '+' -- both

    ## Grid

    AHIS
    MENO
    ATUP
    DOHI

    ## Bars

    ..|.
    ..|.
    --+-
    ..|.

    ## Clues

    A1. Sound of relief ~ AH
    A3. Exists ~ IS
    [...]

    D1. Before noon ~ AM
    D2. That guy ~ HE
    [...]

An entry ends at a bar as it does at a block or at the edge of the grid, and
cells are numbered with the bars in place.  Above, the bars cut the grid into
quarters, so the first row holds two entries, AH and IS, and the first column
holds AM and AT.  [Each bar is the left or top edge of exactly
one cell, so a grid's bars can be written only one way.]

A block may be written '#', as in the puzzle grid, and is read as '.'.  A bar
on the outer edge of the grid, or between a cell and a block, changes nothing
and is ignored.

A reader cannot skip this section: without the bars it would find the wrong
entries.  `border-top` and `border-left` in the Design section are only drawn,
and never end an entry.

### Clues

A leading 'A' or 'D' indicates whether the clue is Across or Down.

For [uniclue](https://www.xwordinfo.com/Uniclue) puzzles, where each number
carries a single clue covering both the Across and the Down entry starting at
that square, the letter is omitted:

    1. Reposition an icon, maybe ~ DRAGANDDROP
    2. Crowd's sound ~ ROAR

The clues should be sorted, with a single newline separating clue groups (Across and then Down).

#### Clue Bodies

The format is:

    A1. Big name in bricks? ~ LEGO
    ^^  ^^^^^^^^^^^^^^^^^^^   ^^^^
    |   |                     answer
    |   clue body
    clue reference

The reference runs to the first '.' on the line, and the clue body from
there to the first ' ~ '.  After each ' ~ ' the answer is the first word;
this includes non-ASCII characters and ends at the first whitespace.

Anything else in that segment is ignored:

    A6. Book look-up ~ INDEX (5 letters)

is the clue 'Book look-up' with the single answer INDEX.  Trailing text has
no defined meaning in .xd and should be ignored.

A clue body may carry inline markup for italics, links, images and more; the
syntax is given in [xdown Formatting](#xdown-formatting) below.

The clue is followed by a list of one or more full answers, all separated by
a tilde with spaces on both sides (' ~ ').  Each answer is given with any
rebuses expanded; rebus keys never appear in answers.  [This makes
clue/answer lines independently useful.]  Most clues have exactly one answer.

A clue whose slot has multiple valid fills (a Schrödinger slot) lists each of
them:

    Rebus: 1=O 1=A
  

    C1NE


    A1. Sugar ___ ~ CONE ~ CANE

An entry that runs through an unfilled cell ('?' in the grid) is not fully
known.  Its answer has a '?' in place of each such cell, so the answer keeps
the entry's length and shows which letters are known:

    A1. Big name in bricks? ~ L?GO
    A5. Toy on a string ~ ????

#### Clue Metadata

If you need to attach metadata to a clue, on a new line after the clue replace the ". "
with a " ^" - the key for the metadata is determined as being in-between the hat and
colon:

    A1. Gardener's concerns with A2 and D4. ~ BULB
    A1 ^Refs: A2 D4

Metadata keys are case-insensitive: `^Refs:`, `^refs:` and `^REFS:` are the
same key.  Tools that write .xd should emit them in titlecase (`^Refs:`).

The spec gives no key a meaning.  The keys in common use are listed in
[Community conventions](#community-conventions).

### Design (optional section)

A `## Design` section gives cells a visual style, such as a circle, shading,
a border or an image.  [It replaces the v3 'Special' field, which designated
lowercase a-z grid cells as "shaded" or "circle"; parsers may still encounter
the v3 form in older files.]

The section starts with one or more style definitions, each assigning
CSS-like properties to a single character, followed by a design grid
of the same dimensions as the puzzle grid, marking each styled cell with its
style character and each unstyled cell with '.':

    O { background: circle }
    S { background: shaded }

    ...O...
    ..OSO..
    ...O...

No delimiter is needed between the definitions and the design grid: the
design grid starts at the first non-blank line after the last definition's
closing '}'.

Style characters are case-sensitive: a design may use both 'A'-'Z' and
'a'-'z'.  [An illustrated puzzle can need more than 26 distinct styles.]

The properties in common use are listed in
[Community conventions](#design-properties).  A renderer ignores a property
it does not know.

The CSS-like parser should be able to handle:

* Whitespace around a selector, key or value being trimmed -- but whitespace
  *within* a value is kept, which is what separates the two counts in
  `background-size: 2 2`.  Newlines count as whitespace, so a definition may
  span several lines:

    ```css
    A {
      background: circle;
      border-top: true;
    }
    ```

* Re-opening a character:

    ```css
    A { background: circle }
    A { border-top: true }
    ```

* Opening many characters at once with a comma: `A, B { background: circle }`
* Separating many properties via semi colons: `A { background: circle; border-top: true }`
* An optional trailing semi colon after the last property: `A { background: circle; }`
* Quoted values inside a rule body, within which none of `}`, `:`, `;` or
  `,` delimits
* Rejecting a comma inside a rule body, where it is never a separator:
  `background-size: 2 2`, never `background-size: 2, 2`

### xdown Formatting

Clue bodies and metadata fields may contain inline markup, known as xdown.
A markup span is an opening '{', a type character, the content, the same type
character again, and a closing '}'.

Markup is available only in clue bodies and the values of metadata fields.
Metadata field keys, answers, and the grid are plain text; markup syntax
appearing in them is not interpreted.  [The markup represents the rendered
form, as it appeared in the original medium.]

Every ASCII punctuation character is reserved as a type character:

    ! " # $ % & ' ( ) * + , - . / : ; < = > ? @ [ \ ] ^ _ ` { | } ~

Only some of them are defined below; the rest are held for future span types,
so that adding one never changes the meaning of an existing file.  A '{'
followed by any other character (a letter, digit, space, and so on) is literal
text, so most clue bodies need no escaping.

A reader shows the content of a span whose type it does not define, dropping
the braces, the type characters, and anything from the first '|'.

Seven of them style their content as text:

* `{/italic/}`
* `{*bold*}`
* `{_underscore_}`
* `{-strike-through-}`
* `{~subscript~}`
* `{^superscript^}`
* `{=small caps=}`

An example clue line:

    A51. {/Italic/}, {*bold*}, {_underscore_}, or {-strike-thru-} ~ MARKUP

Text spans nest, and a renderer applies every enclosing style:

    A15. Captain in {/{*Moby-Dick*}/} ~ AHAB

Two of them point at something outside the clue:

* `{@link@}` - text with somewhere to go
* `{!image!}` - an image with its alt text

These two take attributes as well as content: the content, then a '|', then a
list of `key: value` pairs separated by ';', written the same way as a rule
body in the [Design](#design-optional-section) section.  A value containing
';' must be quoted, as a data URI does:

    src: 'data:image/png;base64,iVBORw0KGgo='

The attributes start at the first '|' outside of any nested span, so the
content may itself contain markup.  A renderer ignores an attribute it does
not know, so a later version can add one without breaking a file.

A link is its text, with the target in `href`:

    A16. See {@the notes | href: https://example.com@} ~ AHAB
    A16. See {@{*the notes*} | href: https://example.com@} ~ AHAB

An image is its alt text, with the image in `src`.  `width` and `height` are
optional:

    A17. Pictured: {!A sperm whale | src: https://example.com/whale.png!} ~ AHAB

`display` says how the image sits in the clue: `inline`, the default, puts it
in the run of text, and `block` renders it on its own line:

    A17. Pictured: {!A sperm whale | src: https://example.com/whale.png; display: block!} ~ AHAB

<!-- A color is its text, with `light` and `dark` giving the color to render it
in under a light theme and under a dark theme:

    A18. The {#red | light: #c00000; dark: #ff6666#} planet ~ MARS

Both are required. -->

One of them turns markup off:

* `{\literal\}` -- content passed through untouched

Nothing inside a literal is interpreted, and it takes no attributes.

A clue body that needs ' ~ ' writes the tilde this way, leaving the spaces
outside the literal, so that the clue line can still be split on ' ~ ' before
any markup is read:

    A1. What {\~\} means in π {\~\} 3.14 ~ ROUGHLY

is the clue 'What ~ means in π ~ 3.14' with the answer ROUGHLY.  A literal is
also how to write a '{' followed by a type character:

    A2. Empty set {\{}\} ~ NULL

The backslash has no meaning of its own: outside a literal sequence it is
ordinary text.  Nothing else in a clue body needs escaping, since a bare '~'
is fine, and a '{' is literal unless a type character follows it.

An empty literal, `{\\}`, is a line break.

## Community conventions

The xd specification above says how a file is read.  This part names the
metadata fields, clue metadata keys, sections and Design properties that
tools have agreed to use collectively.

A field, key or section holds free text that may carry
[xdown](#xdown-formatting) markup, unless its entry says otherwise.

### Metadata fields

* `Title` -- the puzzle's title.
* `Author` -- the constructor, or constructors.
* `Editor` -- the editor.
* `Copyright` -- the copyright notice.
* `Date` -- the date the puzzle was first published, as `YYYY-MM-DD`.  Plain
  text.
* `Byline` -- the credit exactly as published, when it says more than Author
  and Editor: initials, a pen name, an address, a split credit ("Puzzle by
  John Doe, clues by Mary Jane").  Author and Editor still name the people.
* `Meta` -- the prompt for a meta, as published.  A meta is a further answer
  the solver works out from the finished puzzle, as in a contest crossword.
* `Meta-Answer` -- the meta's answer.  It runs to the end of the line, so it
  may be a phrase.  Either field may appear without the other.
* `Notes` -- a short note about the puzzle, on one line.  The gxd converters
  write the notes of a .puz or ipuz file here.  A longer note goes in a
  `## Notes` section.

### Clue metadata keys

* `^Refs:` -- the other clues this one refers to, as clue references
  separated by spaces (`A1 ^Refs: A2 D4`).
* `^Hint:` -- an easier clue for the same answer, which a solving app may show
  when the solver asks for help.
* `^Cite:` -- sources for the facts in the clue, as URLs separated by spaces.
* `^Printed:` -- the clue's label exactly as the source printed it, when that
  differs from its xd reference (`A6 ^Printed: 4-5`).  Plain text.
* `^Fits:` -- the label that fits the grid, when the printed one is a
  misprint.  Plain text.

### Sections

* `## Notes` -- notes about the puzzle, which a reader may show before the
  solve.  In a file with headings, this holds what a headingless file has
  after its clues.
* `## End Message` -- text to show once the puzzle is solved.
* `## Start` -- letters printed in the grid for the solver to start from.  It
  is a grid the same shape as the puzzle, with each given letter in its cell
  and `.` or `#` in every other cell.

Notes and End Message hold free text with xdown markup, and a blank line
starts a new paragraph.

### Design properties

These go in a rule body in the [Design](#design-optional-section) section.

* `background: circle` -- a circle in the cell.
* `background: shaded` -- the cell is shaded; the renderer chooses the color.
* `background-image: url('...')` -- an image drawn in the cell, over its
  background if it has one.
* `background-size: N M` -- the image covers N cells to the right and M cells
  downward.  Defaults to `1 1`.
* `border-top: true` -- a line drawn on the top edge of the cell.
* `border-left: true` -- a line drawn on the left edge of the cell.

A border is only drawn.  A bar that ends an entry goes in the
[Bars](#bars-optional-section) section.

An image is a CSS `url()` with a quoted argument, either a data URI, which
keeps the image in the file, or a reference to an image elsewhere.  The quotes
are required, since a url may contain ':', ';' and ','.

    A { background-image: url('data:image/png;base64,iVBORw0KGgo=') }
    B { background-image: url('https://example.com/petal.png') }

    ..A..
    ..B..

Prefer a data URI.  An .xd file aims to be a single self-contained document,
and an external image makes the puzzle depend on a host that may not answer
for as long as the file exists.

An image covering more than one cell is marked at its top-left cell only,
with `background-size` giving its size in cells, width first.  The cells it
covers are left unstyled:

    B { background-image: url('data:image/png;base64,iVBORw0KGgo='); background-size: 2 2 }

    B....
    .....

[The two counts are in cells, not the lengths or percentages CSS allows.  A
crossword is drawn on a grid and a renderer sizes the cells, so an image's
size is only meaningful as a count of them.]

Explicit colors and light/dark variants are under discussion in
[#5](https://github.com/century-arcade/xdformat/issues/5).

## CHANGELOG

### 4.0-draft

Decisions from the 2026-07-10 spec discussion with Puzzmo and Ingrid; details
still open are tracked in [issues](https://github.com/century-arcade/xdformat/issues).

* [BREAKING] Dropping using capitals in the grid to indicate special blocks (use `## Design`)
* [BREAKING] `.` can now be used as a block
* [BREAKING] `?` is reserved in the grid for an unfilled cell, and can no
  longer be a rebus key
* An answer has a '?' for each unfilled cell in its entry.
* [BREAKING] The 'Cluegroup' field is dropped
* Section headings are recommended, and required to use a design section; the
  implicit section order is still valid
* A grid cell holds exactly one Unicode codepoint; larger graphemes are rebuses.
* Metadata field keys and clue metadata keys are case-insensitive; writers
  should emit titlecase.
* Metadata fields can now be xdown formatted
* A Community conventions part lists the metadata fields, clue metadata
  keys, sections and Design properties that tools agree on, apart from the
  syntax.  It takes over the list of standard fields and the Design
  section's properties, and adds Byline, Meta, Meta-Answer, `^Hint:`,
  `^Cite:`, `^Printed:`, `^Fits:`, `## Notes`, `## End Message` and
  `## Start`.
* A rebus key may be assigned multiple values, declaring a Schrödinger cell.
* The `## Design` section (adopted from Puzzmo's extension, without its
  `<style>` wrapper) replaces the 'Special' field and lowercase special cells.
* A `## Bars` section holds the bars of a barred grid.
* [BREAKING] The Design properties `bar-top` and `bar-left` are renamed
  `border-top` and `border-left`.  They are only drawn; a bar that ends an
  entry goes in the Bars section.
* It is possible to represent background images in the grid
* A clue line holds a ' ~ '-separated list of answers, usually of size one;
  a Schrödinger slot lists all valid fills.  Answers always spell out rebus
  expansions.  An answer is a single word; text following it is ignored.
* Markup adds subscript, superscript, and small caps, and formally nests.
* A reader shows the content of a span whose type it does not know, so a
  later version can add span types.
* Links and images take named attributes (`href`, `src`, `display`) rather
  than a positional list of parts.
* A `{\literal\}` span passes its content through untouched; it replaces
  backslash escapes, and is how a clue body writes ' ~ '.
* `{\\}`, an empty literal, is a line break.

### 3.0

Includes syntax support for arbitrary clue metadata.

### 2.0

The 2.0 version of the specification adds support for `## [Section Name]` headings for sections of xd content. You can read more in [format specification](#format-specification) above.
