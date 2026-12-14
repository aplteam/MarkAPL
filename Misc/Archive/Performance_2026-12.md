# MarkAPL performance

Baseline measurements and a profile taken before any performance work, so that the effect of that work can be judged later on.


## What is measured

The time it takes to create `MarkAPL.html` from `Files/MarkAPL.md` in memory: `Init`, `Process` and `MakeHTML_Doc`, with the same parameters `CreateDoc 1 1` uses (Dark theme, TOC and numbered headers for levels 2 to 6, link report, LeanPub extensions). Writing the file and putting it on display are **not** included.

The input document:

| Property                | Value   |
|:------------------------|--------:|
| Lines                   | 2,719   |
| Bytes                   | 110,201 |
| Lines starting with `#` | 140     |
| Fence lines             | 202     |
| Resulting HTML lines    | 2,998   |


## Baseline: 2026-10-30

Code state: commit `36602f9` (MarkAPL 16.0.0 in the making), working tree clean.

Machine: AMD Ryzen 7 7840HS (a laptop), 62 GB RAM, Windows 11 Pro.

Interpreters: the ordinary builds (18.2.54733, 19.0.54733, 20.0.54733, 21.0.54644).

Elapsed time in milliseconds for one conversion. Three rounds, the four versions interleaved within each round (so that drifting power management affects all of them equally), one session per version and round, five runs per session after one warm-up run: 15 runs per version.

| Dyalog | Median | Min   | Max   | Relative to 18.2 |
|:-------|-------:|------:|------:|-----------------:|
| 18.2   | 1,083  | 992   | 1,240 | 1.00             |
| 19.0   | 1,143  | 1,049 | 1,234 | 1.06             |
| 20.0   | 1,191  | 1,160 | 1,295 | 1.10             |
| 21.0   | 1,279  | 1,210 | 1,346 | 1.18             |

Medians per round:

| Dyalog | Round 1 | Round 2 | Round 3 |
|:-------|--------:|--------:|--------:|
| 18.2   | 997     | 1,086   | 1,124   |
| 19.0   | 1,098   | 1,153   | 1,210   |
| 20.0   | 1,219   | 1,191   | 1,190   |
| 21.0   | 1,244   | 1,292   | 1,287   |

CPU time was within a few milliseconds of the elapsed time in all runs: the work is CPU-bound.

Single sessions on this machine are not reliable (a first, non-interleaved attempt on 2026-10-29 was off by up to 60%). For the comparison after the performance work, measure the same way as above: interleaved rounds.


## After the performance work: 2026-10-30

Code state: commit `d234de9`. Same machine, same interpreters, same method as the baseline (three interleaved rounds, 15 runs per version).

| Dyalog | Baseline | After | Min   | Max | Change |
|:-------|---------:|------:|------:|----:|-------:|
| 18.2   | 1,083    | 535   | 515   | 663 | −51%   |
| 19.0   | 1,143    | 548   | 521   | 644 | −52%   |
| 20.0   | 1,191    | 627   | 549   | 708 | −47%   |
| 21.0   | 1,279    | 618   | 528   | 658 | −52%   |

Milliseconds, medians. The HTML produced is byte-for-byte identical to the one produced before the work (checked for `MarkAPL.md`, the cheat sheet, `MarkAPL_for_Programmers.md` and `LeanPubExtensions.md`, both with default parameters and with those of `CreateDoc`).


### Smaller documents

Web pages and APL wiki articles are much shorter than `MarkAPL.md`. Default parameters, median of 20 conversions; source loaded with `-script` rather than through Cider, so the numbers are a little lower than above:

| Document                               | 18.2 before | 18.2 after | 20.0 before | 20.0 after |
|:---------------------------------------|------------:|-----------:|------------:|-----------:|
| Two lines (fixed cost per conversion)  | 2           | 1          | 1           | 1          |
| `QuickIntro.md`, 112 lines (web page)  | 25          | 15         | 27          | 16         |
| `Styles.md`, 321 lines (wiki article)  | 82          | 46         | 89          | 44         |
| Cheat sheet, 695 lines (long article)  | 139         | 86         | 147         | 89         |

The fixed cost per conversion is about one millisecond, so there is nothing to gain there.


### Larger documents

`MarkAPL.md` five times over (13,605 lines), `CreateDoc` parameters, 18.2, single runs:

| Code   | 1× (2,719 lines) | 5× (13,605 lines) | Growth |
|:-------|-----------------:|------------------:|-------:|
| Before | 1,159            | 12,095            | 10.4×  |
| After  | 480              | 3,559             | 7.4×   |

What still grows with the square of the length is mainly `Drop` (about 14% at 5×): every block drops the processed lines from six vectors of the remaining document. Changing that means switching some 40 functions from "the current block is at position 1" to a pointer; not worth it for documents of the size MarkAPL is used for.


### What was done

* Code-block fences are found with a single search over the whole document (`FenceLines`) instead of two regular-expression calls per line (`IsFence`, 55,192 calls).
* LeanPub extensions look for code blocks only after one of them changed the document, not eight times.
* The end of a code block and the extent of a table are found without scanning the rest of the document.
* Smart typography: two instead of nine `⎕R` calls per paragraph, and none when there is nothing to replace; the same for smart quotes.
* Emphasis, images and links skip the code mask when their markers do not occur.
* Header numbers are injected in a single pass over the HTML.
* Footnotes, link references, definition lists, HTML blocks and paragraphs no longer copy or scan the whole document (or the whole HTML) again and again.


## Earlier measurement with AFFIRM-check builds (2026-10-29)

On 2026-10-29 the 20.0 and 21.0 interpreters were special builds with additional AFFIRM checks (18.2.54382, 19.0.54382, 20.0.54361, 21.0.54630). Same code, same method:

| Dyalog | With AFFIRM checks | Ordinary build | Factor |
|:-------|-------------------:|---------------:|-------:|
| 18.2   | 1,142              | 1,083          | 1.05   |
| 19.0   | 1,129              | 1,143          | 0.99   |
| 20.0   | 3,023              | 1,191          | 2.54   |
| 21.0   | 3,096              | 1,279          | 2.42   |

The checks cost a fixed amount per call, line and primitive, while throughput on large arrays is unaffected:

| 200,000 × …                         | 18.2 | 19.0 | 20.0 checks | 21.0 checks | 20.0 ordinary | 21.0 ordinary |
|:------------------------------------|-----:|-----:|------------:|------------:|--------------:|--------------:|
| dfn calls                           | 13   | 11   | 24          | 24          | 11            | 12            |
| tradfn calls                        | 43   | 43   | 119         | 143         | 48            | 43            |
| `:For` iterations with a small `⍷`  | 101  | 103  | 308         | 303         | 104           | 104           |

Milliseconds. With the ordinary builds all four versions are on par for these operations.

MarkAPL does almost nothing but small operations on single lines, which is why the checks hit it so hard. The remaining difference between the versions (up to 18% for 21.0) is small compared with what the planned work should gain.


## Profile: where the time goes

`⎕PROFILE` (CPU timer) of one conversion in 18.2 (taken on 2026-10-29; 18.2 was not affected by the AFFIRM checks), after a warm-up run. Profiling itself is expensive here because there are tens of thousands of tiny calls (1.2 s become 3.3 s), so the absolute numbers are inflated; the proportions are what matters.

| Where                                         | Inclusive ms | Share | Why                                                                                                   |
|:----------------------------------------------|-------------:|------:|:------------------------------------------------------------------------------------------------------|
| Inline markup (`ProcessInlineMarkUp_`)         | 1,105        | 34%   | Runs per paragraph/item/cell: `GetMaskForCode` (11,895 calls), `SmartTypography`/`SmartQuotes` (`⎕R` per paragraph), `ProcessLinks` |
| `WhereAreCodeBlocks` → `IsFence`               | 513          | 16%   | `IsFence` is called 55,192 times (twice per line, each with a `⎕S` and a `⎕R`); `WhereAreCodeBlocks` runs 52 times over the whole document |
| `ProcessLeanPubExtensions_`                    | 404          | 12%   | Almost all of it from running `WhereAreCodeBlocks` once per extension letter (8 times)               |
| `ProcessTable`                                 | 282          | 9%    | `ProcessTable[3]`: `↑ns.withoutBlanks` builds a matrix of the whole remaining document per table      |
| `InjectSubTOCs`                                | 258          | 8%    | One `⎕S` per HTML line to find the placeholders, plus a nested conversion per SubTOC                  |
| `NumberHeaders` / `InjectNumberedHeaders`      | 182          | 6%    | Full search, code mask and rotations of the entire HTML per header                                    |
| `FindFenceEnd`                                 | 144          | 4%    | One `⎕S` over the entire rest of the document for each of the 98 code blocks                          |
| `Drop`                                         | 60           | 2%    | Copies six vectors of the remaining document for each of 1,695 blocks                                 |

Top single lines (exclusive): `IsFence[6]` 216 ms, `FindFenceEnd[5]` 143 ms, `SmartQuotes[18]` 70 ms, `ProcessTable[3]` 63 ms, `Drop[2]` 55 ms, `InjectNumberedHeaders[9]` 49 ms.

The same profile in 21.0 (with the AFFIRM checks) showed the same hot spots.


## How to reproduce

Each version is started as a normal session (not with `-script`, which has no `⎕SE`), fed from a file of expressions on stdin:

~~~
DYALOG_NOPOPUPS=1 "C:/Program Files/Dyalog/Dyalog APL-64 18.2 Unicode/dyalog.exe" lx=0 < perf_in.txt
~~~

`perf_in.txt` opens the project with Cider (batch mode, import only, so nothing is written back), then times one warm-up run plus five runs:

~~~
⎕PW←500
p←⎕SE.Cider.CreateOpenParms ''
p.folder←'C:/Users/kai/Projects/APLTree/MarkAPL'
p.batch←1
p.importFlag←1
p.checkPackageVersions←0
p.verbose←0
⎕←'### OPEN: ',⍕⊃⎕SE.Cider.OpenProject p
M←#.MarkAPL.MarkAPL
⎕FX'parms←MakeParms' 'parms←M.CreateParms' 'parms.ignoreEmbeddedParms←1' 'parms.cssURL←#.MarkAPL.CiderConfig.HOME,''/Files''' 'parms.toc←2 3 4 5 6' 'parms.numberHeaders←2 3 4 5 6' 'parms.bookmarkLink←6' 'parms.width←1000' 'parms.reportLinks←1' 'parms.linkToCSS←1' 'parms.leanpubExtensions←1' 'parms.verbose←0' 'parms.inputFilename←#.MarkAPL.CiderConfig.HOME,''/Files/MarkAPL.md''' 'parms.screenCSS←''Dark_screen.css''' 'parms.printCSS←''Dark_print.css'''
⎕FX'r←Once;ns;html;t0' 't0←⎕AI[2 3]' 'ns←M.Init MakeParms''''' 'ns←M.Process ns' 'html←ns.parms M.MakeHTML_Doc ns.html' 'r←(⎕AI[2 3]-t0),≢html'
{}Once
res←↑{Once}¨⍳5
⎕←'### RUNS (cpu ms, elapsed ms, html lines): ',⍕,res
⎕←'### APL: ',(1⊃'.'⎕WG'APLVersion'),' ',2⊃'.'⎕WG'APLVersion'
)OFF
~~~

Run it in three rounds, each round going through 18.2, 19.0, 20.0 and 21.0, and take the median of all runs per version.

For the profile, replace the last three expressions before `)OFF` by:

~~~
{}⎕PROFILE'clear'
{}⎕PROFILE'start' 'CPU'
{}Once
{}⎕PROFILE'stop'
d←⎕PROFILE'data'
~~~

`d[;1 2 3 4 5]` are function name, line (empty for the function as a whole), calls, exclusive and inclusive milliseconds.
