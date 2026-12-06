# SynthV2-English-to-German-Pronunciation-Dictionary
A large German pronunciation dictionary for Synthesizer V Studio 2

# ENG-GER Ultimate Dictionary

A large-scale German pronunciation dictionary for **Synthesizer V Studio 2**, designed to improve German lyric-to-phoneme conversion and reduce the need for repetitive manual pronunciation corrections.

## Dictionary statistics

| Property | Value |
|---|---:|
| Unique entries | 671,327 |
| Distinct pronunciation sequences | 604,629 |
| Total phoneme tokens | 7,013,908 |
| Distinct phoneme tokens | 42 |
| File size | 53.25 MiB |
| Format | JSON |
| Dictionary version | 2 |
| Encoding | UTF-8 |
| Duplicate headwords | 0 |

## Contents

The dictionary includes a broad range of German-language vocabulary, including:

- Common vocabulary and inflected word forms
- Compound words and derived forms
- Abbreviations and initialisms
- Proper names and geographical names
- Foreign loanwords
- Specialist and technical terminology

Entries are stored as word-to-pronunciation mappings.

## File structure

The dictionary uses a JSON structure with a top-level version field and a data array.

Each entry contains:

- `w`: written word or expression
- `p`: phoneme sequence

Example:

```json
{
  "version": 2,
  "data": [
    {
      "w": "A",
      "p": "aa"
    },
    {
      "w": "A-Dur",
      "p": "aa d uw dx"
    }
  ]
}
```

## Phoneme notation

The dictionary uses a simplified, token-based phoneme notation intended for Synthesizer V.

The file contains 42 distinct phoneme tokens. The complete inventory can be found by inspecting the pronunciation field of the dictionary entries.

## Intended use

The dictionary is intended to be used as a custom pronunciation dictionary in Synthesizer V Studio 2.

Custom dictionaries allow users to override default lyric-to-phoneme conversion for registered words, helping maintain consistent pronunciation throughout a vocal project.

## Validation

The uploaded release file was programmatically checked for:

- Valid JSON syntax
- Expected version and data structure
- Missing or empty word entries
- Missing or empty pronunciation entries
- Duplicate headwords
- Alphabetical ordering

The inspected file contains 671,327 unique entries and no duplicate headwords.

## Notes

This is a pronunciation resource, not a conventional explanatory dictionary. It does not provide definitions, translations, grammatical descriptions or semantic information for every entry.

Pronunciation quality may vary between individual entries. The presence of an entry does not imply that its pronunciation has been independently reviewed by a native speaker.

## Compatibility

Designed for Synthesizer V Studio 2 custom dictionaries. Use the appropriate dictionary phoneme format setting when loading the file.

## Contributions

Corrections, pronunciation improvements and additional vocabulary are welcome, provided changes preserve the dictionary's JSON structure and phoneme notation.
