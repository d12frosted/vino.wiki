# Producer Files in Vino

Producer note within Vino represents a wine producer, such as Occhipinti or Vino di Anna. The key requirement for these files is the inclusion of both `producer` and `wine` tags. Beyond this, there are no specific restrictions on the content or structure of these files.

## Example of a Producer File

Here's an example of how a producer file might look:

```
# Example of a producer file for Arianna Occhipinti
$ cat wine/producer/20200511140611-arianna_occhipinti.org

:PROPERTIES:
:ID:                     8f62b3bd-2a36-4227-a0d3-4107cd8dac19
:END:
#+title: Arianna Occhipinti
#+filetags: :wine:producer:@AriannaOcchipinti:

- resources :: [[https://www.bowlerwine.com/producer/occhipinti][bowlerwine.com]]

Arianna Occhipinti is a winemaker from [[id:3717adb1-4815-4ba6-9730-a884554214c9][Vittoria]] who founded her own winery in
2004, bottled her first commercial vintage in 2006 and today works exclusively
with estate fruit. Her 25 hectares feature only autochthonous varieties - 50%
[[id:b968250e-2035-4b18-bd9f-fce99d5f9915][Frappato]], 35% [[id:c9731b65-61f8-4007-9dbf-d54056f55cc4][Nero d'Avola]] and 15% white varieties [[id:63532852-c67a-4b8d-ac42-1ae9be28610e][Albanello]] and [[id:ab59e210-e7ed-4362-832c-4c4daa2b9e05][Zibibbo]]. Almost
all vines are young as she planted them, most of them a guyot-trained. But she
also added to her holdings 60-years-old albarello-trained vines which she
initially rented.

...
```

This example illustrates the typical structure of a producer file. It starts with a properties section, including a unique ID, followed by the title and tags. The body of the file is optional - it provides detailed information about the producer, in this case, Arianna Occhipinti, her winery, and the specific grape varieties she cultivates.
