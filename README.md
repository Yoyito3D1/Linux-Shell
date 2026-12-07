# HackerRank Linux Shell: my solutions

My Bash solutions to **65 challenges from HackerRank's Linux Shell track**, grouped by the tool
they practise: `cut`, `sort`, `uniq`, `tr`, `paste`, `head`/`tail`, `grep`, `sed`, `awk`, Bash
arrays, loops and arithmetic. Practice solutions, not a university project. The problem
statements are on [HackerRank](https://www.hackerrank.com/domains/shell) and are not copied here.

## What is in it

| Folder | Challenges | What the solutions use |
| --- | --- | --- |
| `Echo`, `Loops and Conditionals` | 8 | `read`, `$(( ))` arithmetic, `while` loops, `if` / `elif` with numeric and string tests |
| `Math Operations` | 2 | `bc -l` for decimal arithmetic, `printf "%.3f"` for rounding |
| `Cut`, `Paste`, `Tr` | 16 | field and character ranges, joining lines, translating, deleting and squeezing characters |
| `Sort`, `Uniq` | 11 | numeric, reverse and keyed sorts on delimited data; counting and filtering duplicates |
| `Text Files` | 6 | `head` and `tail` by lines or bytes, both combined to print a range of lines, and one array substitution |
| `Grep`, `Sed` | 10 | case-insensitive and whole-word matching, back-references, masking and reordering card-number groups with capture groups |
| `Awk` | 4 | field counts, pass/fail and grades from per-line averages, joining pairs of lines |
| `Arrays` | 6 | reading stdin into an array, slicing, pattern removal (`${arr[@]/*[aA]*/}`), concatenation |
| `Others` | 2 | XOR to find the unpaired number; a recursive function that draws a fractal tree of `1`s on a 63x100 grid |

The fractal tree (`Others/Functions and Fractals - Recursive Trees - Bash!.txt`) is the longest
script: it fills an associative array used as a 2-D screen, draws each "Y" with a recursive
`create_y` call that halves the branch length at every level, then prints the grid.

## Run a solution

Each file is a complete Bash script that reads from standard input, saved as `.txt`:

```
bash "Cut/Cut #1.txt" < input.txt
```

## Project structure

One folder per topic, one `.txt` file per challenge, named after the challenge:

```
Arrays/  Awk/  Cut/  Echo/  Grep/  Loops and Conditionals/  Math Operations/
Others/  Paste/  Sed/  Sort/  Text Files/  Tr/  Uniq/
```
