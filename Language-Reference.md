# Language Constructs

## Statement

    STMT
    …

The top level of a KnitScript document is a sequence of statements. `STMT` can be a pattern definition, using statement, or call expression. If `STMT` is a call expression, the call must not return a value.

## Pattern

    pattern NAME
      LINE
      …
    end

    pattern NAME (PARAM, …)
       LINE
       …
    end

Defines a pattern named `NAME`. `LINE` can be a row, row repeat, or block.

## Row

    row: STITCH, ….
    row SIDE: STITCH, ….
    row: empty.

`STITCH` can be a stitch symbol or stitch repeat.

`SIDE` can be `RS` (right side) or `WS` (wrong side). When `SIDE` is specified, the stitches are viewed from the perspective of the given side and will be automatically reversed if the side they are knitted from is different.

## Stitch Repeat

    STITCH TIMES
    (STITCH, …) TIMES

Repeats a stitch or sequence of stitches `TIMES` number of times. `TIMES` may be any natural expression.

    STITCH to end
    (STITCH, …) to end

Repeats a stitch or sequence of stitches to the end of the row.

    STITCH to last REMAINING
    (STITCH, …) to last REMAINING

Repeats a stitch or sequence of stitches until `REMAINING` stitches are left over at the end of the row. `REMAINING` may be any natural expression.

## Row Repeat

    repeat TIMES
      LINE
      …
    end

Repeats a sub-pattern (row, row repeat, block, or any sequence of them) `TIMES` times. `TIMES` may be any natural expression.

## Block

    PATTERN, ….

Combines patterns horizontally from left to right. `PATTERN` can be a call that returns a pattern or a pattern repeat.

## Pattern Repeat

    PATTERN TIMES
    (PATTERN, …) TIMES

Repeats a pattern or sequence of patterns `TIMES` number of times. `PATTERN` may be any pattern expression and `TIMES` may be any natural expression.

## Expression

    CALL (ARG, …)

A call expression is the same type as the result of the call, which is usually (but not always) a pattern. `ARG` can be any expression.

    VARIABLE

A variable expression is the same type as the value referred to by the variable.

    NATURAL

A natural expression is any natural number (0, 1, 2, …).

    "STRING"

A string expression is any expression surrounded by double quotes.

## Using

    using NAME, … from MODULE

A using statement imports the patterns `NAME, …` from file `MODULE.ks` into the current document.

## Comment

    -- COMMENT

A comment starts with `--` and continues until the end of the line. Comments can appear anywhere in the document.

# Stitches

| Stitch              | Symbol     |
|---------------------|------------|
| **Common Stitches**              |
| Cast-on             | `CO`       |
| Bind-off            | `BO`       |
| Knit                | `K`        |
| Purl                | `P`        |
| **Slipped Stitches**             |
| Slip                | `SL`       |
| Slip Purlwise       | `SL_P`     |
| Slip 2 Knitwise     | `SL2TOG_K` |
| Slip 2 Purlwise     | `SL2TOG_P` |
| **Increases**                    |
| Yarn Over           | `YO`       |
| Knit Front and Back | `KFB`      |
| Purl Front and Back | `PFB`      |
| Make 1 Left         | `M1`       |
| Make 1 Right        | `M1_R`     |
| **Decreases**                    |
| Knit 2 Together     | `K2TOG`    |
| Purl 2 Together     | `P2TOG`    |
| Slip Slip Knit      | `SSK`      |
| Slip Slip Purl      | `SSP`      |

# Standard Patterns

## Common Textures

### `garter`

Garter stitch: knit every row. Size: 1×1.

### `stst`

Stockinette stitch: knit then purl. Size: 1×1.

### `reverseStst`

Reverse stockinette stitch: purl then knit. Size: 1×1.

### `rib (a, b)`

Rib stitch: knit `a` times, purl `b` times on one row, then knit `b` times, purl `a` times on the next row. Size: (a+b)×(a+b).

### `seed`

Seed stitch: knit, purl then purl, knit. Size: 2×2.

## Fancy Textures

### `basketweave`

Basketweave stitch. Size: 8×8.

### `stripes`

Horizontal stripes stitch. Size: 1×4

### `oldShale`

Old shale stitch. Size: 18×4.

### `seersucker`

Seersucker stitch. Size: 4×8.

### `slippedWaves`

Slipped waves stitch. Size: 2×4.

## Transformations

### `fill (p, width, height)`

Tiles pattern `p` horizontally and vertically so that it fills a rectangle. Size: width × height.

### `tile (p, n, m)`

Tiles pattern `p` horizontally `n` times and vertically `m` times. Size: (n × width (p)) × (m × height (p)).

### `pad (p, before, after)`

Adds empty rows before and after pattern `p`. Size: width (p) × (before + height (p) + after).

### `garterBorder (p, topBottom, leftRight)`

Adds a garter stitch border around pattern `p`. The border is `topBottom` rows tall along the top and bottom and `leftRight` stitches wide along the left and right. Size: (2 × leftRight + width (p)) × (2 × topBottom + height (p)).

### `standalone (p)`

Makes pattern `p` a standalone pattern by automatically casting on and binding off the right number of stitches. Size: width (p) × (2 + height (p)).

### `reflect (p)`

Reflects pattern `p` horizontally. Size: width (p) × height (p).

# Standard Functions

## `show (p, [description])`

Shows the knitting instructions for pattern `p` as well as any knitting errors in the pattern. The pattern description is optional.

## `note (message)`

Shows a message.

## `width (p)`

Returns the width of pattern `p`. It can be used like:

    row: K width (p).
    p.
    row: K width (p).

## `height (p)`

Returns the height of pattern `p`. It can be used like:

    repeat height (p)
      row: K.
    end