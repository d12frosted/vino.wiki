# Grape Files in Vino

## Purpose of Grape Notes

Grape notes in Vino are specifically for documenting different wine grapes. To manage synonyms effectively and avoid clutter, it's recommended to use Org Roam aliases.

## Requirements for Grape Notes

The primary requirement for a grape note is the inclusion of a `grape` tag alongside a `wine` tag. Other than this, there are no specific restrictions.

## Example of a Grape File

Here's an example of a grape file format:

```
# Example of a grape file for Surah
$ cat wine/grape/20200803081943-syrah.org

:PROPERTIES:
:ID:                     8bfad5bf-0da6-4e66-97ac-d263bad2fb8a
:ROAM_ALIASES:           Shiraz
:END:
#+title: Syrah
#+filetags: :wine:grape:

- resources :: [[https://winefolly.com/grapes/syrah/][Winefolly]]

Powerful and rich, sometimes meaty red wine. Originates from [[id:b64f51a8-7202-44ff-8b08-bdf303df1b87][Rhône Valley]].
Massively planted in [[id:28c02d55-066f-46e9-a6f3-1b80eac5fa49][Australia]].

Primary flavours:

- Blueberry
- Black Plum
- Milk Chocolate
- Tobacco
- Green Peppercorn

Taste profile:

- sweetness: dry
- body: full
- tannins: medium-high
- acidity: medium
- alcohol: 13.5-15% ABV

Handling:

- serve: 15-20°C
- glass type: Universal
- decant: 1 hour
- cellar: 10+ years
```

This example illustrates the typical structure of a grape file in Vino. It starts with a properties section including a unique ID and aliases, followed by the title and tags. The body of the file provides detailed information about the grape variety, including its flavour profile, taste characteristics, and handling recommendations. Everything except for ID and tags is optional from Vino point of view.
