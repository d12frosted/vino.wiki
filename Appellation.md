# Appellation Files in Vino

## Purpose of Appellation Notes

Appellation notes in Vino represent protected appellations. he distinction between region and appellation notes, although somewhat artificial, is crucial for separating administrative and historical regions (like Central Otago in New Zealand or Zakarpattia Oblast in Ukraine) from protected appellations of origin (AOPs) such as Cerasuolo di Vittoria DOCG or Morgon AOC.

## Requirements for Appellation Notes

The primary requirement for an appellation note is the inclusion of a `appellation` tag alongside a `wine` tag. Other than this, there are no specific restrictions.

## Example of a Appellation File

Here's an example of a appellation file format:

```
# Example of an appellation file for Sicilia DOC
$ cat wine/appellation/italy/20201209101533-sicilia_doc.org

:PROPERTIES:
:ID:                     12a64e53-09b9-4c6b-a49a-c754ab90c09e
:END:
#+title: Sicilia DOC
#+filetags: :wine:appellation:barberry/public:italy:

- country :: [[id:008a0a41-731d-4b6f-9701-df0d1f523fbb][Italy]]
- region :: [[id:2e9dc2fa-709b-4c8b-9e69-f1b48961fccb][Sicilia]]
- established :: 2011
- resources :: [[https://italianwinecentral.com/denomination/sicilia-doc/][italianwinecentral.com]]
- parent :: [[id:2e9dc2fa-709b-4c8b-9e69-f1b48961fccb][Sicilia]]

Previously it was a IGT, but in 2011 it was promoted to DOC and the relevant IGP is [[id:26f8a459-7699-4ec8-97a1-0398d9b5940c][IGP Terre Siciliane]].
```
