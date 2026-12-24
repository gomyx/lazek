# lazek

lazek checks book lists for ISBNs with wrong check digits; this checker is one TypeScript file with no dependencies.

Finds ISBN-10 and ISBN-13 numbers in a book list and reports wrong check digits and bad prefixes.

## Install

```sh
git clone https://github.com/gomyx/lazek
cd lazek
```

It needs Node.js 22.18 or newer, which runs TypeScript directly; the whole tool is `index.ts`.

## Usage

```sh
node index.ts sample.txt
```

Pass several files at once, or `-` to read standard input. From your own code:

```ts
import { readFileSync } from "node:fs";
import { check } from "./index.ts";

for (const f of check(readFileSync("sample.txt", "utf8"))) console.log(f.line, f.message);
```

## What it checks

- An ISBN-13 whose weighted 1-3 sum is not a multiple of 10.
- An ISBN-10 whose weighted 10-to-1 sum is not a multiple of 11 (X stands for 10).
- An ISBN-13 that does not start with 978 or 979; hyphens and spaces are ignored.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.txt` file in this repository prints:

```text
sample.txt:2: 978-0-306-40615-8: wrong ISBN-13 check digit
sample.txt:4: 0-306-40615-3: wrong ISBN-10 check digit
sample.txt:5: 977-1-23456-789-4: ISBN-13 must start with 978 or 979
```

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `node index.ts <files>` as a build step. The job fails when lazek finds ISBNs with wrong check digits in your book lists, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. lazek only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

ISBN-13 check digits weight the digits 1, 3, 1, 3 and so on, modulo 10. ISBN-10 uses weights 10 down to 1 modulo 11, which is why X can appear as the last character. Every ISBN-10 maps to an ISBN-13 with the 978 prefix and a recomputed check digit. Barcode scanners catch most typos, but lists typed by hand do not.

## Limitations

It checks the numbers, not whether the book exists.

## License

MIT. See [LICENSE](LICENSE).
