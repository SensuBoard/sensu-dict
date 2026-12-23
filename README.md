# SensuBoard Dictionaries

Custom precompiled dictionaries for [SensuBoard](https://github.com/SensuBoard/app).

## Structure

```text
v1/uk.dict   # Ukrainian dictionary (cdict format v1, gzip-compressed)
```

`v1` refers to the **binary format version** returned by `Cdict.format_version()`, not the word-list revision. Content updates overwrite `v1/uk.dict` in place.

Direct raw URL:

```text
https://raw.githubusercontent.com/SensuBoard/dict/refs/heads/main/v1/uk.dict
```

## Sources, Modifications & License

`v1/uk.dict` is a compiled, filtered, and modified dictionary built from the following open datasets, plus custom Ukrainian word-list and emoji curations (the source curation scripts and lists are not stored in this repository):

- **[LineageOS / AOSP LatinIME](https://github.com/LineageOS/android_packages_inputmethods_LatinIME)** (`dictionaries/uk_wordlist.combined.gz`, branch `lineage-21.0`) — base Ukrainian vocabulary.
  - Copyright © 2008, The Android Open Source Project (see upstream [`NOTICE`](https://github.com/LineageOS/android_packages_inputmethods_LatinIME/blob/lineage-21.0/NOTICE)).
  - License: [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0).
- **[hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords)** (`content/2018/uk/uk_50k.txt`, derived from the OpenSubtitles 2018 corpus) — conversational frequency calibration.
  - License: [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/) for the word-list content (the upstream generator code is MIT).
- **[Unicode CLDR](https://github.com/unicode-org/cldr)** (`common/annotations/uk.xml`, `common/annotationsDerived/uk.xml`) — Ukrainian emoji annotations and titles.
  - Copyright © 2001–2026 Unicode, Inc.
  - License: [Unicode-3.0](https://github.com/unicode-org/cldr/blob/main/LICENSE).

### Modifications

The upstream word lists and annotations were merged, filtered, apostrophe- and case-normalized, frequency-recalibrated, extended with custom Ukrainian entries and emoji triggers, compiled to `cdict` format v1, and gzip-compressed.

### Licensing Note

Each upstream dataset remains under its respective license linked above. Because `v1/uk.dict` incorporates content from `hermitdave/FrequencyWords` (OpenSubtitles 2018, CC-BY-SA-4.0), the compiled dictionary is subject to the ShareAlike terms of [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/) alongside the notice and attribution requirements of Apache-2.0 and Unicode-3.0.
