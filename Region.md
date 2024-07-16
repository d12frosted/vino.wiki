# Region Files in Vino

## Purpose of Region Notes

Region notes in Vino specifically represent wine regions. The distinction between region and appellation notes, although somewhat artificial, is crucial for separating administrative and historical regions (like Central Otago in New Zealand or Zakarpattia Oblast in Ukraine) from protected appellations of origin (AOPs) such as Cerasuolo di Vittoria DOCG or Morgon AOC.

## Requirements for Region Notes

The primary requirement for a region note is the inclusion of a `region` tag alongside a `wine` tag. Other than this, there are no specific restrictions.

## Example of a Region File

Here's an example of a region file format:

```
# Example of a region file for Central Otago
$ cat wine/region/new-zealand/20201214120801-central_otago.org

:PROPERTIES:
:ID:                     c6dd1260-758e-47a2-add4-145cb7fb1413
:END:
#+title: Central Otago
#+filetags: :wine:region:barberry/public:new-zealand:

- country :: [[id:d66fda8a-7b51-431d-8e85-704859703711][New Zealand]]
- region :: [[id:5462490f-6600-4ad8-8a43-e67141d3d70f][Otago]]
- district :: [[id:0607e2f4-9b22-4267-9511-62215f544fc9][Central Otago]]
- resources :: [[https://www.nzwine.com/en/region/central-otago/][nzwine.com]]
```

