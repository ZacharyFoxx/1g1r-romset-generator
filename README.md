### 1G1R ROM set generator

A small utility written in Python that uses No-Intro DATs to generate 1G1R ROM sets

> **This is a fork of [andrebrait/1g1r-romset-generator](https://github.com/andrebrait/1g1r-romset-generator).**
>
> The upstream project has been inactive, and this fork extends it with:
>
> - Hash selection between **SHA1**, **MD5** and **CRC32** (`--hash-sha1`,
>   `--hash-md5`, `--hash-crc`), so arcade DATs that only carry MD5 or CRC
>   digests can be processed.
> - A dedicated **`--arcade` mode** that implies the `UNK` region and
>   recommends a hash option for proper validation.
> - **Merge-aware filtering** — ROMs inherited from a parent set (indicated
>   by the `merge` attribute in the DAT) are excluded from candidate scoring,
>   so a 1G1R arcade set contains only the ROMs a game actually owns.
> - **UNK fallback** — games without any region information (typical of
>   FB Neo/MAME DATs) become `UNK` candidates instead of being discarded.
> - **Multi-path hash index** with full-match requirement — if two zips share
>   some ROMs (e.g. `breakers.zip` and `breakrev.zip`), each one is matched
>   only to the game whose ROMs it fully contains, eliminating duplicates
>   in the output.
> - **`nodump`-aware validation** — DAT entries marked `status="nodump"`
>   no longer abort validation, since they have no hash by definition.
> - **Extension auto-detection** with `--no-scan` when `-e` is omitted.
> - **Deduplicated output** — repeated paths are collapsed before printing
>   or copying.

> **Acknowledgments**
>
> The design, review and documentation of the arcade/hash features described
> above were developed in collaboration with an AI assistant (**DeepSeek**,
> by DeepSeek / 深度求索). The implementation, testing and validation were
> carried out by the fork maintainer. All changes were reviewed, tested
> against real DATs (No-Intro and FB Neo) and validated before being merged
> into this fork.

#### Requirements

* Python 3 (tested with versions 3.6+, but probably works on earlier versions)
* That's it! This project has no external dependencies! :sunglasses:

#### Usage

For a comprehensive guide on how to use this tool, check out the 
[wiki page](https://github.com/andrebrait/1g1r-romset-generator/wiki) for the upstream repository.

```
Usage: python3 generate.py [options] -d input_file.dat
Options:

# ROM selection and file manipulation:
        -r,--regions=REGIONS    A list of regions separated by commas
                                Ex.: -r USA,EUR,JPN
        --arcade                Arcade mode. Implies UNK region and allows omitting -r.
                                Use with --hash-crc or --hash-md5 for proper validation;
                                --no-scan works but does not validate the internal zip
                                contents (a warning is emitted).
        -l,--languages=LANGS    An optional list of languages separated by commas
                                This is a secondary prioritization criteria, not a filter
                                Ex.: -l en,es,ru
        -d,--dat=DAT_FILE       The DAT file to be used
                                Ex.: -d snes.dat
        -i,--input-dir=PATH     Provides an input directory (i.e.: where your ROMs are)
                                Ex.: -i "C:\Users\John\Downloads\Emulators\SNES\ROMs"
        -o,--output-dir=PATH    If provided, ROMs will be copied to an output directory
                                Ex.: -o "C:\Users\John\Downloads\Emulators\SNES\ROMs\1G1R"
        --move                  If set, ROMs will be moved, instead of copied, to the output directory
        --symlink               If set, ROMs will be symlinked (soft linked) to the output directory
                                Please note newer versions of Windows 10 require elevated privileges to create symlinks
        --hardlink              If set, ROMs will be hardlinked to the output directory
                                Please note hardlinks will not work across file systems
        --relative              If set along with --symlink, will create relative symlinks instead of absolute
        --group-by-first-letter If set, groups ROMs on the output directory in subfolders according to the first letter in their name

# File scanning:
        --header-file=PATH      Sets the header file to be used when scanning headered ROMs
                                You can also just add the file to the headers directory
        --threads=THREADS       Sets the number of I/O threads to be used to read files
                                Default: 4
        --chunk-size=BYTES      Sets the chunk size for buffered I/O operations (bytes)
                                Default: 33554432 (32 MiB)
        --max-file-size=BYTES   Sets the maximum file size for header information processing (bytes)
                                Default: 268435456 (256 MiB)
        --no-scan               If set, ROMs are not scanned and only file names are used to identify candidates
                                When -e is omitted, the extension is auto-detected from the input dir
                                (informational files like .txt/.nfo/.xml are ignored).
                                Assumes a flat input directory.
        --hash-sha1             Use SHA1 digests from the DAT for matching (default)
        --hash-md5              Use MD5 digests from the DAT for matching
                                Useful for arcade DATs that lack SHA1 digests
        --hash-crc              Use CRC32 digests from the DAT for matching
                                Useful for MAME/FBNeo DATs; for ZIPs the stored CRC is used
                                without decompressing
        -e,--extension=EXT      When not scanning, ROM file names will use this extension
                                Ex.: -e zip

# Filtering:
        --no-bios               Filter out BIOSes
        --no-program            Filter out Programs and Test Programs
        --no-enhancement-chip   Filter out Ehancement Chips
        --no-proto              Filter out prototype ROMs
        --no-beta               Filter out beta ROMs
        --no-demo               Filter out demo ROMs
        --no-sample             Filter out sample ROMs
        --no-pirate             Filter out pirate ROMs
        --no-aftermarket        Filter out aftermarket ROMs
        --no-homebrew           Filter out homebrew ROMs
        --no-promo              Filter out promotion ROMs
        --no-all                Apply all filters above (WILL STILL ALLOW UNLICENSED ROMs)
        --no-unlicensed         Filter out unlicensed ROMs
        --all-regions           Includes files of unselected regions, if a selected one is not available
        --all-regions-with-lang Same as --all-regions, but only if a ROM has at least one selected language
        --only-selected-lang    Filter out ROMs without any selected languages

# Adjustment and customization:
        -w,--language-weight=N  The degree of priority the first selected languages receive over the latter ones
                                Default: 3
        --prioritize-languages  If set, ROMs matching more languages will be prioritized over ROMs matching regions
        --early-revisions       ROMs of earlier revisions will be prioritized
        --early-versions        ROMs of earlier versions will be prioritized
        --input-order           ROMs will be prioritized by the order they appear in the DAT file
        --prefer-parents        Parent ROMs will be prioritized over clones
        --prefer-prereleases    Prerelease (Beta, Proto, etc.) ROMs will be prioritized
        --prefer=WORDS          ROMs containing these words will be preferred
                                Ex.: --prefer "Virtual Console,GameCube"
                                Ex.: --prefer "file:prefer.txt" 
        --avoid=WORDS           ROMs containing these words will be avoided (but not excluded).
                                Ex.: --avoid "Virtual Console,GameCube"
                                Ex.: --avoid "file:avoid.txt" 
        --exclude=WORDS         ROMs containing these words will be excluded.
                                Ex.: --exclude "Virtual Console,GameCube"
                                Ex.: --exclude "file:exclude.txt"
        --exclude-after=WORDS   If the best candidate contains these words, skip all candidates.
                                Ex.: --exclude-after "Virtual Console,GameCube"
                                Ex.: --exclude-after "file:exclude-after.txt"
        --ignore-case           If set, the avoid and exclude lists will be case-insensitive
        --regex                 If set, the avoid and exclude lists are used as regular expressions
        --separator=SEP         Provides a separator for the avoid, exclude & exclude-after options.
                                Default: ","

# Help and debugging:
        -h,--help               Prints this usage message
        -v,--version            Prints the version
        -V,--verbose            Logs more messages (useful when troubleshooting)
        --debug                 Logs even more messages (useful when troubleshooting)
```

#### Hash selection

By default, the tool reads **SHA1** digests from the DAT and computes SHA1 for
each ROM on disk. Two other options are available for DATs that do not carry
SHA1:

| Flag | Algorithm | When to use |
| :--- | :--- | :--- |
| `--hash-sha1` | SHA1 (default) | No-Intro console DATs |
| `--hash-md5` | MD5 | DATs that only carry MD5 (some arcade and custom DATs) |
| `--hash-crc` | CRC32 | MAME / FB Neo DATs; legacy DATs |

The three flags are mutually exclusive. They are also mutually exclusive with
`--no-scan` (which matches by file name only).

Notes on `--hash-crc`:

- For **ZIP archives**, the CRC stored in the ZIP central directory is used
  directly (`ZipInfo.CRC`), so archives are matched without decompressing.
  This makes `--hash-crc` on ZIPs significantly faster than SHA1 or MD5.
- For **loose files**, `zlib.crc32` is computed incrementally.
- CRC values are normalized to lowercase and padded to 8 hex digits, matching
  the format used in MAME/FB Neo DATs (even when a DAT omits leading zeros).

#### Arcade DAT support

Arcade DATs (MAME, FB Neo) differ from No-Intro console DATs in several ways,
and the tool handles all of them:

- **No region information.** Arcade `name` attributes are short identifiers
  (`breakrev`, `kof98`) and `description` has no region tags. Games without
  any recognizable region automatically become **`UNK`** candidates.
- **Parent/clone relationships via `romof` and `merge`.** A game with a
  `romof` attribute inherits ROMs from its parent through `merge="..."`.
  These inherited ROMs are excluded from the candidate's ROM list, so the
  resulting set contains only what the game actually owns. The parent set
  (typically a BIOS like `neogeo`) is indexed normally and can be included
  in the output with `--no-bios` disabled.
- **`nodump` entries.** DATs often list `status="nodump"` entries for ROMs
  that were never dumped. These have no hash and are silently skipped during
  validation, indexing and matching.
- **Shared ROMs between sets.** Two games can share some ROMs (e.g.
  `breakers.zip` and `breakrev.zip` have four identical files). The tool
  requires a **full match** to accept a zip as a valid candidate for a game,
  so it will not misassign a shared zip to the wrong entry.
- **`--no-scan` semantics.** In arcade, `--no-scan` matches by ZIP filename
  only and does not validate the contents. A warning is emitted and
  `--hash-crc` / `--hash-md5` is strongly recommended.

The `--arcade` flag bundles the conveniences above:

- Implies `UNK` region, so `-r UNK` does not need to be passed explicitly
- Allows running without `-r` at all
- Warns if `--no-scan` is used (contents will not be validated)
- Warns if no explicit `--hash-*` is given (arcade DATs rarely contain SHA1)

Example:

```bash
python3 generate.py --arcade --hash-crc --no-bios --prefer-parents \
    -d fbneo.dat -i /path/to/roms -o /path/to/output
```

#### Available Regions/Countries and Languages for selection and filtering

According to [No-Intro Naming Convention documents](https://wiki.no-intro.org/index.php?title=Naming_Convention#Region), ROMs are ordered by flags, wich determines it's countries as far as it's main regions. It is put in parentheses on the DAT files, but this is unneeded for using the tool. While full country names are used at current convention (since 2017), this tool uses old three letters pattern, as show at example above. 

```
Single region codes and respective usual languages (not exhaustive):
        - (Argentina) - ARG, es;
        - (Australia) - AUS, en | Don’t use with Europe;
        - (Brazil) - BRA, pt;
        - (Canada) - CAN, en, fr | Don’t use with USA;
        - (China) - CHN, zh;
        - (Denmark) - DAN, da;
        - (Finland) - FYN, fi;
        - (France) - FRA, fr;
        - (Germany) - GER, de;
        - (Greece) - GRE, el;
        - (Hong Kong) - HK, zh;
        - (Italy) - ITA, it;
        - (Korea) - KOR, ko;
        - (Mexico) - MEX, es;
        - (Netherlands) - HOL, nl;
        - (Norway) - NOR, no;
        - (New Zealand) - NZ, en;
        - (Portugal) - POR, pt;
        - (Russia) - RUS, ru;
        - (Spain) - SPA, es;
        - (Sweden) - SWE, sv;
        - (Taiwan) - TAI, zh;
        - (United Kingdom) - UK, en;
```

```
Multi/Major region codes:
        - (Asia) - ASI, zh + ko + ru + ja;
        - (Europe) - EUR, en + es + da + de + fi + fr + el + it + nl + no + sv;
        - (United States/USA) - USA, en;
        - (Japan) - JPN, ja;
        - (Unknow) - UNK, en | Also used as fallback for arcade DATs
                                    without region information;
        - (World) - EUR or USA or JPN.
 ```
 
About avaliable languages, the same methodology mentioned above is applied - but usually abranges a very widely range of possibilities, since a game targeted to specific region can cover a variety of languages on the same ROM, as part of it's original code. To this, please refeer to [ISO 639-1 Code List](http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes).

If the list of regions nor languages specified as filters becomes wider than the avaliable at the input_file.dat, the tool will just skip/ignore the unnecessary arguments, working only with the matched ones.

#### Motivation

1. Parent/Clone XML DATs (the ones used to generate 1G1R ROM sets) sometimes lack data such as the *Region* or *Languages* of a game, even though the of data is often present in a ROM's name (thanks to No-Intro's naming convention).
2. Parent/Clone XML DATs often conflate retail versions of a game and its many _Prototype_, _Beta_, _Demo_ and _Sample_ versions in the same chain of parent and clone ROMs of a given game.
3. ClrMamePro, while an awesome tool, has a not-so-great way of picking ROMs based on the data provided by these DAT files:
    1. Its scoring system is capable of electing **one** best candidate for a ROM, and if you happen to not have that one candidate in your set, the game is not included in your resulting 1G1R set at all, even though you have alternatives to it.
    2. It has no concept of _pre-release_ and _retail_ ROMs.
    3. It has no concept of _revision_ or _versions_ of a game.
4. ClrMamePro is not the most cross-platform-friendly tool out there, and is often too complex for someone who just wants to generate a 1G1R ROM set from an existing ROM set.
5. Automated batch scripts are easy and practical, but inflexible. What if I prefer European ROMs over North-American ones? What if I prefer ROMs in Spanish? 

As fixing all these shortcomings would involve a lot of effort, I decided to:

1. Propose a new scoring system to achieve a better ROM selection for the 1G1R sets, relative to the scoring system used in popular ROM organization tools such as ClrMamePro.
2. Implement the scoring system in a small, cross-platform tool, able to work with a pre-existing ROM collection without requiring a full-fledged ROM organization tool.

#### Scoring strategy

The scoring system implemented here uses additional information provided by the 
DAT file and/or the ROM names (following the No-Intro naming convention) to 
better select the ROMs that should be part of the generated set, according to the user's preferences.

Sorting happens with the following criteria:
1. Good dumps
2. Released ROMs (unless `--prefer-prereleases` is used)
3. Non-avoided items (if `--avoid` is used)
4. Best region match (this can be switched with item #5 by using `--prioritize-languages`)
5. Best language match (this can be switched with item #4 by using `--prioritize-languages`)
6. Parent ROMs (if `--prefer-parents` is used)
7. Input order (if `--input-order` is used)
8. Preferred items (if `--prefer` is used)
9. Latest revision (unless `--early-revisions` is used)
10. Latest version (unless `--early-versions` is used)
11. Latest sample
12. Latest demo
13. Latest beta
14. Latest prototype
15. Most languages supported
16. Parent ROMs
