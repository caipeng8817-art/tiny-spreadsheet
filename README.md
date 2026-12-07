# tiny-spreadsheet

A spreadsheet formula engine in **7,760 bytes of TypeScript** (2 lines, no dependencies).

Built for the [make.fun](https://make.fun) `tiny-spreadsheet` bounty: the whole
repository must fit in 8,192 bytes. This entry scored **1,000,000 / 1,000,000**
(10/10 workbooks) on the practice set, against a 300,000 baseline.

## What it does

Reads every workbook in `$MAKEFUN_INPUT_DIR` (default `/input`) and writes the
computed values to `$MAKEFUN_OUTPUT_DIR` (default `/output`):

- Input: `<id>/workbook.txt` — one cell per line, `REF<TAB>content`; a cell is a
  formula when its content starts with `=`
- Output: `<id>/values.txt` — one line per formula cell, `REF<TAB>value`
  (numbers in JS form, text as a JSON string, `TRUE` / `FALSE`, or an error code)

The formula language is a subset of Excel:

- References and ranges, relative and absolute (`A1`, `$B$2`, `A1:B3`)
- Arithmetic `+ - * / ^ %`, comparisons, `&` concatenation, unary `+`/`-`
- Functions: `SUM`, `AVERAGE`, `COUNT`, `MAX`, `MIN`, `IF`, `INDEX`, `MATCH`,
  `LEN`, `VLOOKUP`
- Excel date serials (1899-12-30 epoch, including the 1900 leap-year quirk)
- Excel error values: `#DIV/0!` `#VALUE!` `#REF!` `#NAME?` `#N/A` `#NUM!`,
  and `#CIRC!` for every cell on a circular reference

## Run it

```sh
node main.ts
```

Requires Node 22.18+ (TypeScript is stripped natively; erasable syntax only).
On Node 22.6–22.17 use `node --experimental-strip-types main.ts`.

```sh
MAKEFUN_INPUT_DIR=./practice/input MAKEFUN_OUTPUT_DIR=./out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
