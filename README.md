# SynthV2 English-to-German Pronunciation Dictionary

An extensive English-to-German pronunciation dictionary for **Synthesizer V Studio 2**, designed to improve lyric-to-phoneme conversion and reduce repetitive manual pronunciation corrections.

## ENG-GER Ultimate Dictionary

This project provides a large-scale English-to-German pronunciation resource for Synthesizer V Studio 2. It contains 671,327 unique entries, mapping written words to phoneme sequences.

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

The dictionary contains a broad collection of vocabulary and pronunciation entries, including:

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

The file contains 42 distinct phoneme tokens. The complete inventory can be found by inspecting the pronunciation fields of the dictionary entries.

## Intended use

The dictionary is intended for use as a custom pronunciation dictionary in Synthesizer V Studio 2.

Custom dictionaries allow users to override default lyric-to-phoneme conversion for registered words, helping maintain more consistent pronunciation throughout vocal projects.

## Installation

1. Download `ENG-GER_UltimateDictionary.zip` from the repository.
2. Extract the JSON file from the ZIP archive.
3. Open Synthesizer V Studio Pro 2, on the top click on Scripts -> Open Scripts Folder -> dicts -> english (open this folder and place the unzipped JSON).
4. Restart Synthesizer V Studio 2.
5. Select or enable the dictionary in the appropriate dictionary settings (Choose your singing voice, set it to English. On the right, click "Dictionary Panel" and under "current Dictionary" pick "ENG-GER_UltimateDictionary".

## Troubleshooting

### Synthesizer V Studio 2 has loading or startup problems

I encountered a loading issue because an old or previously deleted dictionary was still present in:

`dicts/english-arpabet`

After removing that outdated dictionary file, Synthesizer V Studio 2 started normally again.

If Synthesizer V Studio 2 has trouble starting or loading after installing this dictionary:

1. Close Synthesizer V Studio 2.
2. Open the `dicts/english-arpabet` folder.
3. Check whether an old, unused or previously deleted dictionary file is still present.
4. Remove the outdated file if you no longer need it.
5. Start Synthesizer V Studio 2 again.

**Note:** Only remove dictionary files you recognize as outdated or no longer needed. Keep any dictionaries you still use.

### First installation takes a long time to load

After installing a large dictionary for the first time, Synthesizer V Studio 2 may take noticeably longer to load.

Give the software some time to finish loading before assuming that it has frozen. Subsequent startups may be faster.

## Validation

The release file was programmatically checked for:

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

Designed for custom dictionaries in Synthesizer V Studio 2. Use the appropriate dictionary phoneme format setting when loading the file.

## Disclaimer & AI Assistance

This is an independently developed project and is not an official product of Dreamtonics.

The full vocabulary has not been manually reviewed entry by entry. Some words may be missing, and some pronunciations may be incomplete or inaccurate. Please treat the entries as helpful pronunciation references rather than guaranteed linguistic standards.

AI tools were used to assist with compiling, processing, checking and refining parts of the dictionary. The project was guided, reviewed and maintained through human decisions and corrections. That decision was made by me, because 671,327 words are just too much for a single person to handle LOL.

## Contributions

Corrections, pronunciation improvements and additional vocabulary are welcome, provided changes preserve the dictionary's JSON structure and phoneme notation.
