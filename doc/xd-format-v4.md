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
`"grid"`, `"bars"`, `"clues"`, `"design"` or `"media"` is ignored.  Order is
unimportant, except that a media section is the last section in the file.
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
`Key: value` pair.  Title, Author, Editor, Copyright, and Date are the standard
metadata fields: a writer that has one of these should write it under that
key.  Rebus is described under [Grid](#grid).  These and the other fields in
common use are listed in [Community conventions](#community-conventions).  A
reader ignores a field it does not know.  Multiple fields with the same key
are not allowed.

Field keys are case-insensitive: `Title:`, `title:`, and `TITLE:` are
equivalent.

The standard metadata fields can use [xdown formatting](#xdown-formatting).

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
* '?' is an unfilled cell: a white cell whose solution is not known, whether
  a letter, a rebus or an empty cell, as in a grid still being constructed, or
  a puzzle whose solution is missing or only partly recovered
* Any other character is a rebus key, declared in the 'Rebus' field

### Rebus

The 'Rebus' field gives each rebus key the strings its cells accept:

    Rebus: 1=ONE 2=TWO 3=THREE

The field's grammar is:

    field   := rule (ws rule)*
    rule    := key "=" value ("|" value)*
             | key key+ "=" linked ("|" linked)+
    value   := text | "(" text? ")"
    linked  := segment+
    segment := char | escape | "(" text? ")"
    text    := (char | escape)+
    escape  := "\" ("|" | "," | "(" | ")" | "\")

Here `ws` is one or more spaces or tabs, `key` is one grid character, and
`char` is any codepoint other than a space, a tab, '|', ',', '(', ')' or '\'.
On top of the grammar:

* Every rebus key in the grid is declared, and no key is declared twice,
  whether in two rules or twice in one.  A declared key that isn't in the grid
  is ignored.  A key cannot be '=', '|', ',', '(', ')' or '\', so those can't
  appear in the grid.
* An option of a rule with several keys has one segment per key.

[',' separated rules in v3.  It is reserved so that a v3 field such as
`1=OIL,2=WATER` is an error, rather than one rule whose value is
`OIL,2=WATER`.]

#### Options

The first option is the cell's solution, which an app shows when the cell is
revealed.  The others are also accepted:

    Rebus: 1=HEART 2=EIGHT|8

The field doesn't record why a cell has several options.  They may be
different answers, as in a Schrödinger cell, a reading per direction, or ways
of typing one answer, such as EIGHT and 8.  The answers on the clue lines
record that.

`()` is a cell that is correct when left empty.  The cell is still a white
cell, numbered and counted in its entries like any other.  An option can't be
empty, so an empty cell is always written `()`.  Here cell 1 is always empty,
cell 2 is empty or H, and cell 3 is H or empty:

    Rebus: 1=() 2=()|H 3=H|()

Apart from the escapes, every character is literal, including '/' and '=':

    Rebus: 1=/ 2=\| 3=\, 4=\( 5=\\

Cells that share the key of a rule with one key each choose among its options
on their own.  In HEIGHTANDWEIGHT, either EIGHT may be written as 8:

    Rebus: 1=EIGHT|8

    H1ANDW1

#### Schrödinger cells

A Schrödinger cell's options are different answers, and every entry through
the cell is built to work either way:

    Rebus: 1=O|A

    TILE
    APEX
    C1NE
    ODDS

    A6. Sugar ____ ~ CONE ~ CANE
    D2. Apple tech ~ IPOD ~ IPAD

#### Linked cells

A rule with several keys links every cell marked with any of them, wherever
they are in the grid.  Each option has one segment per key, in key order, and
the cells all take their segments from the same option:

    Rebus: 12345=CIGAR|PENIS

This accepts CIGAR or PENIS, and never CEGIR.

In SHORTLINE/CHORTLING, the cells read SC and EG down, and S or C and E or G
across:

    Rebus: 12=(SC)(EG)|SE|CG

A segment in parentheses can hold any string, so `(S)` is the same as `S`,
and `()` is an empty cell.  A slot that reads TEN or is left empty:

    Rebus: 123=()()()|TEN

Rules are independent of one another.  In `THE[N|S]O[R|U]TH[E|W][A|E]ST`,
either of NORTH or SOUTH can go with either of EAST or WEST:

    Rebus: 12=NR|SU 34=EA|WE

#### Checking a solve

The grid is solved when every A-Z cell holds its letter and every rule is
solved.  A rule with one key is solved when each of its cells holds one of its
options.  A rule with several keys is solved when there is a position p at
which every cell marked with one of its keys holds that key's segment of
option p.  An empty cell holds the empty string.  Strings are compared
codepoint by codepoint, so case matters.  Answers on clue lines are never
used.

A cell may hold the same segment at two positions, so cells 1 and 2 here
accept LAT, LUG and LAG, but not LUT:

    Rebus: 12=AT|UG|AG

    L12

#### Readings that differ by direction

A cell holds one string, which its across and down entries both read.  For a
cell read PH across and F down, the field lists both, and the answers carry
the direction:

    Rebus: 1=PH|F

    AL1A
    CARD
    EGOS

    A1. First in a series ~ ALPHA
    D3. To and ____ ~ FRO

#### Converted puzzles

A source format may list alternates for a cell without saying what they are.
A converter that can't tell leaves the cells unlinked, with the source's
solution first, so the file accepts exactly what the source accepts:

    Rebus: 1=W/T|T/W|WT|TW|W|T 2=A/R|R/A|AR|RA|A|R 3=R/E|E/R|RE|ER|R|E 4=S/K|K/S|SK|KS|S|K

Linking is left to an editor who knows the puzzle, here that the cells spell
STARWARS or STARTREK:

    Rebus: 1234=WARS|TREK|(W/T)(A/R)(R/E)(S/K)|(T/W)(R/A)(E/R)(K/S)|(WT)(AR)(RE)(SK)|(TW)(RA)(ER)(KS)

### Bars (optional section)

A `## Bars` section holds the bars of a barred grid.  It is a grid of the same
dimensions as the puzzle grid, with one character per cell:

* '.' -- no bar
* '|' -- a bar on the cell's left edge
* '-' -- a bar on the cell's top edge
* '+' -- both

For example:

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

Other references are allowed.  A number alone is a
[uniclue](https://www.xwordinfo.com/Uniclue), one clue for both entries
starting at that square; anything else up to the first '.' is kept but not
placed in the grid.  A solver may decline either kind.

    1. Reposition an icon, maybe ~ DRAGANDDROP
    1-2. A barber's implement ~ RAZOR

The clues should be sorted, with a single newline separating clue groups (Across and then Down).

#### Clue Bodies

The format is:

    A1. Big name in bricks? ~ LEGO
    ^^  ^^^^^^^^^^^^^^^^^^^   ^^^^
    |   |                     answer
    |   clue body
    clue reference

The reference runs to the first '.' on the line, and the clue body from there
to the first ' ~ ', or to the end of the line if it has none.  After each
' ~ ' the answer is the first word, which includes non-ASCII characters and
ends at the first whitespace.  The rest of that segment has no defined meaning
and is ignored:

    A6. Book look-up ~ INDEX (5 letters)

is the clue 'Book look-up' with the single answer INDEX.

A clue body may carry inline markup for italics, links, images and more; the
syntax is given in [xdown Formatting](#xdown-formatting) below.

An answer is what the clue means, written out in full with any rebuses
expanded; rebus keys never appear in answers.  [This makes clue/answer lines
independently useful.]  Most clues have exactly one answer.

A clue whose slot has several fills that answer it (a Schrödinger slot) can
list them, with the one the cells' solutions spell first.  Which fills to list
is the author's choice; a slot that can spell thousands of messages might give
only one.  Other typings of the same answer, such as 8 for EIGHT, add no
answers:

    Rebus: 1=O|A

    C1NE

    A1. Sugar ___ ~ CONE ~ CANE

An entry that runs through an unfilled cell ('?' in the grid) is not fully
known.  Its answer has a '?' in place of each such cell, which shows which
letters are known:

    A1. Big name in bricks? ~ L?GO
    A5. Toy on a string ~ ????

An answer doesn't have to be something its slot can spell.  A theme can read
a cell twice, as in TEENSYWEENSY in a six-cell slot `1EENSY` with `1=TW`, or
supply letters that appear in no cell, as in SILVERBACK in a slot spelling
BACK, with SILVER supplied by the grid's border:

    A7. Minuscule, in cutesy lingo ~ TEENSYWEENSY
    A1. Kind of gorilla ~ SILVERBACK

A tool that compares answers with their slots should report these as
unverified, not as errors.

An empty answer is written as a ' ~' that ends the line, ignoring trailing
whitespace.  The ' ~' is removed, the rest of the line is read as above, and
the empty answer is listed last, even when it is the solution.  [A trailing
space would be lost to editors that trim whitespace.]

    A5. What's uttered by a mime ~

A slot that reads TEN or is left empty can list both answers:

    A5. Number that pulled a disappearing act ~ TEN ~

A line with no ' ~ ' and no ' ~' at its end states no answer.

Where the puzzle printed more than one clue for a slot, such as one per fill,
each clue gets its own line at the same position:

    D1. Took a chair ~ SAT
    D1. Had dinner ~ EAT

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

A `## Design` section describes per-cell visual attributes: circles, shading,
colors, borders, and images.  [It replaces the v3 'Special' field, which designated
lowercase a-z grid cells as "shaded" or "circle"; parsers may still encounter
the v3 form in older files.]

The section records how the puzzle looked as published.  Everything in it is
presentation only: it changes nothing about the solution, the entries, the
numbering or the clues, and a reader who does not wish to draw the puzzle may
ignore the whole section.  A bar that ends an entry goes in the
[Bars](#bars-optional-section) section.

The section starts with one or more style definitions, each assigning
CSS-like properties to a single character, followed by a design grid
of the same dimensions as the puzzle grid, marking each styled cell with its
style character and each unstyled cell with '.':

    O { decoration: circle }
    S { background: shaded }

    ...O...
    ..OSO..
    ...O...

No delimiter is needed between the definitions and the design grid: the
design grid starts at the first non-blank line after the last definition's
closing '}'.

Style characters are case-sensitive: a design may use both 'A'-'Z' and
'a'-'z'.  [An illustrated puzzle can need more than 26 distinct styles.]

Defined properties:

* `decoration: circle` -- a circle in the cell
* `background: shaded` -- the cell is shaded; the renderer chooses the color
* `background: #RRGGBB` -- the cell has this background color
* `color: #RRGGBB` -- the cell's letter is drawn in this color
* `background-image: url('...')` -- an image drawn under the cell's letter
* `foreground-image: url('...')` -- an image drawn over the cell's letter
* `ref(key)` in place of `url('...')` -- the image is taken from the
  [Media](#media-optional-section) section
* `background-size: N M` -- an image spans N cells to the right and M cells
  downward; defaults to `1 1`
* `border-top: true` -- a line drawn on the top edge of the cell
* `border-left: true` -- a line drawn on the left edge of the cell

A color is a '#' followed by six hexadecimal digits, red, green and blue, in
either case: `#FF69B4`.  It is the color as published; where the source only
says that a cell is shaded, use `background: shaded`.  A property holds one
color.  [Other color forms, such as names, three-digit hex and `rgb()`, are
not accepted, so that a color has one spelling.]

A cell may be circled and colored together:

    R { decoration: circle; background: #FF69B4 }
    W { background: #000000; color: #FFFFFF }

The syntax is borrowed from CSS, but this is not CSS.  There is no cascade
beyond the variants below, no inheritance between cells, and no selector
other than a single style character.  The properties above are the whole
list.  A reader ignores a property it does not know, and a value it does not
understand for a property it does, and keeps the rest of the definition.

An image is given as a CSS `url()` with a quoted argument.  The url is either
a data URI, which keeps the image in the file, or a reference to an image
elsewhere:

    A { background-image: url('data:image/png;base64,iVBORw0KGgo=') }
    B { background-image: url('https://example.com/petal.png') }

    ..A..
    ..B..

The quotes are required.  Inside them, the ':', ';' and ',' of either form
of url are not read as delimiters.

Prefer a data URI.  An .xd file aims to be a single self-contained document,
and an external image makes the puzzle depend on a host that may not answer
for as long as the file exists.

An image may instead be named by its key in the Media section, which keeps a
long data URI out of the style definitions.  The key is not quoted:

    A { background-image: ref(petal) }

An image covering more than one cell is marked at its top-left cell only,
with 'background-size' giving its size in cells, width first.  The cells it
covers are left unstyled:

    B { background-image: url('data:image/png;base64,iVBORw0KGgo='); background-size: 2 2 }

    B....
    .....

[The two counts are in cells, not the lengths or percentages CSS allows.  A
crossword is drawn on a grid and a renderer sizes the cells, so an image's
size is only meaningful as a count of them.]

A cell is drawn in this order: its background, or the fill of a block;
`background-image`; its circle, borders, number and letter;
`foreground-image`.  A block may be styled like any other cell.

An image may be animated, as a GIF or an APNG is.  A reader that can play it
should, and should not show a single frame in its place.

The CSS-like parser should be able to handle:

* Whitespace around a selector, key or value being trimmed -- but whitespace
  *within* a value is kept, which is what separates the two counts in
  `background-size: 2 2`.  Newlines count as whitespace, so a definition may
  span several lines:

    ```css
    A {
      decoration: circle;
      border-top: true;
    }
    ```

* Re-opening a character:

    ```css
    A { decoration: circle }
    A { border-top: true }
    ```

* Opening many characters at once with a comma: `A, B { decoration: circle }`
* Separating many properties via semi colons: `A { decoration: circle; border-top: true }`
* An optional trailing semi colon after the last property: `A { decoration: circle; }`
* Quoted values inside a rule body, in `'` or `"`, within which none of `}`,
  `:`, `;` or `,` delimits.  Inside one, `\'`, `\"` and `\\` stand for the
  character after the backslash
* Rejecting a comma inside a rule body, where it is never a separator:
  `background-size: 2 2`, never `background-size: 2, 2`

#### Design variants

A design can change with the state of the reader.  A variant is a section
headed `## Design:` and one or more modes, with style definitions and no
design grid:

    ## Design

    R { background: #FF69B4 }

    .....
    .RRR.
    ..C..

    ## Design: dark

    R { background: #C71585 }

    ## Design: solved

    C { decoration: circle }

Defined modes:

* `dark` -- the reader is showing a dark theme
* `solved` -- the puzzle has been solved

A variant applies when all of its modes hold.  A reader starts from the
Design section and applies `dark`, then `solved`, then `dark solved`.  Each
overrides only the properties it names, the same merge as re-opening a
character.

A variant cannot mark new cells.  A character may be in the design grid with
no definition in the Design section, as C is above.

`none` turns a property off: `background: none`.

A reader skips a variant with a mode it does not know.  [An older reader then
never shows the solver something meant for after the solve.]

Modes are case-insensitive and their order in a heading does not matter.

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

Three of them point at something outside the clue:

* `{@link@}` - text with somewhere to go
* `{!image!}` - an image with its alt text
* `{%clip%}` - a sound or a video, with the text to show in its place

These three take attributes as well as content: the content, then a '|', then a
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

A clip is a sound or a video.  Its content is the text a reader shows when it
cannot play the clip, and may be empty.  `type` is required, and is `audio`
or `video`.  [A link to a clip often doesn't show which it is.]

    A18. Name this tune: {%Listen | src: https://example.com/tune.mp3; type: audio%} ~ YESTERDAY

An image or a clip may take `ref` in place of `src`.  `ref` names a key in
the [Media](#media-optional-section) section, where the URI is given.  A span
has one or the other, not both:

    A17. Pictured: {!A sperm whale | ref: whale!} ~ AHAB
    A18. Name this tune: {%Listen | ref: tune; type: audio%} ~ YESTERDAY

[`ref` keeps the clue readable.  A data URI in `src` puts thousands of
characters in the middle of a clue line.]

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

The backslash has no meaning of its own: outside a literal sequence and a
quoted attribute value it is ordinary text.  Nothing else in a clue body
needs escaping, since a bare '~' is fine, and a '{' is literal unless a type
character follows it.

An empty literal, `{\\}`, is a line break.

### Media (optional section)

A `## Media` section holds the images, sounds and videos a puzzle uses, one
per line, each a `key: value` pair:

    ## Media

    whale: https://example.com/whale.png
    tune: data:audio/mpeg;base64,SUQzBAAAAAAA
    petal: data:image/png;base64,iVBORw0KGgo=

The value is a URI, either a link or a data URI.  It runs to the end of the
line and is not quoted.  A key is made of letters, digits, '-' and '\_', is
case-insensitive, and is defined once.  Blank lines are ignored.

An entry is used by naming its key: `ref: whale` on an image or a clip in a
clue, a metadata field or the notes, and `ref(petal)` for an image in the
Design section.  Every `ref` names a key that the section defines.  An
entry may be used more than once.

When a file has a media section, it is the last section in the file.  [The
media is the bulk of a file that has any, and none of it is needed to read
the puzzle.  Kept at the end, it leaves the rest readable, a reader that does
not show media can stop at the heading, and a tool can cut it off or collect
it without parsing what comes before.]

The section says where each item is, not what it is: the image or clip that
refers to an entry says how it is used.  A short link may as well stay in
`src`; a data URI belongs here.

A media section needs headings, like a design section.

## Community conventions

The xd specification above says how a file is read.  This part names the
metadata fields, clue metadata keys and sections that tools have agreed on.
A writer that records one of these things should use the name given here.

A value is free text and may carry [xdown](#xdown-formatting) markup, unless
its entry says otherwise.

### Metadata fields

The standard fields:

* `Title` -- the puzzle's title.
* `Author` -- the constructor, or constructors.
* `Editor` -- the editor.
* `Copyright` -- the copyright notice.
* `Date` -- the date the puzzle was first published, as `YYYY-MM-DD`.  Plain
  text.

Additional fields:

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
* Standard metadata fields can now be xdown formatted
* [BREAKING] A rebus value is a '|'-separated list of options, the first being
  the solution, and `()` is a cell that is correct when left empty.  '/' has
  no meaning in it.  [v3 corpus files that used '/' by convention for
  Schrödinger or directional cells read differently now, and need migrating.]
* [BREAKING] Rules in the 'Rebus' field are separated only by whitespace.
  ',', '(' and ')' are reserved and '\' escapes, so a v3 field such as
  `1=OIL,2=WATER` is now an error and needs migrating to `1=OIL 2=WATER`.
* Cells that change together are linked by giving their keys to one rule
  (`12345=CIGAR|PENIS`).
* A clue line ending in ' ~' has an empty answer.
* A Community conventions part lists the metadata fields, clue metadata
  keys and sections that tools agree on, apart from the syntax.  It
  describes the standard fields, and adds Byline, Meta, Meta-Answer, Notes,
  `^Hint:`, `^Cite:`, `## Notes`, `## End Message`
  and `## Start`.
* The `## Design` section (adopted from Puzzmo's extension, without its
  `<style>` wrapper) replaces the 'Special' field and lowercase special cells.
* A `## Bars` section holds the bars of a barred grid.
* [BREAKING] The Design properties `bar-top` and `bar-left` are renamed
  `border-top` and `border-left`.  They are only drawn; a bar that ends an
  entry goes in the Bars section.
* A design cell may carry a background color and a letter color, as published.
  A circle is `decoration: circle`, so that a cell can be circled and colored.
* It is possible to represent images in the grid, under or over the letters
* `## Design: dark` and `## Design: solved` sections override the Design
  section in dark mode and once the puzzle is solved.
* [BREAKING] A clue line holds a ' ~ '-separated list of answers, usually of
  size one; a Schrödinger slot can list more than one fill.  A tool
  that expects one answer should take the first, or at least not fail on a
  list.  Answers always spell out rebus expansions.  An answer is a single
  word; text following it is ignored.
* Answers are what the clue means, and are never used to check a solve.
* [BREAKING] A clue reference is no longer unique.  A slot the puzzle clued
  more than once has a line per clue at the same position, as in
  `D1. Took a chair ~ SAT` and `D1. Had dinner ~ EAT`.  A tool that looks
  clues up by reference should handle more than one, or at least not fail on
  a repeated reference.
* A clue reference may be anything up to the first '.'.
* Markup adds subscript, superscript, and small caps, and formally nests.
* A reader shows the content of a span whose type it does not know, so a
  later version can add span types.
* Links and images take named attributes (`href`, `src`, `display`) rather
  than a positional list of parts.
* A value is quoted with `'` or `"`, in a markup attribute or a Design rule.
  Inside a quoted value, `\'`, `\"` and `\\` stand for the character after
  the backslash.
* A `{%clip%}` span carries a sound or a video.
* A `## Media` section, last in the file, holds a puzzle's images, sounds and
  videos by key.  An image, a clip or a Design image refers to an entry
  with `ref`, in place of giving the URI where it is used.
* A `{\literal\}` span passes its content through untouched; it replaces
  backslash escapes, and is how a clue body writes ' ~ '.
* `{\\}`, an empty literal, is a line break.

### 3.0

Includes syntax support for arbitrary clue metadata.

### 2.0

The 2.0 version of the specification adds support for `## [Section Name]` headings for sections of xd content. You can read more in [format specification](#format-specification) above.
