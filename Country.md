# Country Files in Vino

## Purpose of Country Notes

Country notes in Vino represent countries. It's that straightforward. Wines, regions and appellations are expected to be related to a country.

## Requirements for Country Notes

The primary requirement for a region note is the inclusion of a `country` tag alongside a `wine` tag. Other than this, there are no specific restrictions.

## Example of a Country File

Here's an example of a region file format:

```
# Example of a country file for Italy
$ cat wine/country/20200806092706-italy.org.org

:PROPERTIES:
:ID:                     008a0a41-731d-4b6f-9701-df0d1f523fbb
:END:
#+title: Italy
#+filetags: :country:wine:

- short name :: italy
- resources :: [[https://en.wikipedia.org/wiki/Regions_of_Italy][wikipedia.org]]

Italy is divided into regions, each divided into provinces:

- [[id:ae1d51c6-36b4-4138-b7c7-e9a1e5fee6f7][Abruzzo]]
- [[id:cfd7e6f8-ec70-4563-8301-7f5918761009][Basilicata]]
- [[id:5f5177da-59ce-4534-a2ef-c84a755ddce5][Calabria]]
- [[id:473c0166-4f29-4cbc-bdb6-583abada1242][Campania]]
- [[id:583e90ad-cc23-44a9-94d5-42e45e590139][Emilia-Romagna]]
- [[id:9af4a866-5460-4990-86e0-213e04178a7f][Friuli-Venezia Giulia]]
- [[id:483508e0-3117-41c0-a61a-bde4f6188458][Lazio]]
- [[id:e8585082-d61e-42f4-b041-53bf47732bdc][Liguria]]
- [[id:5fe8dd07-4ad8-41f6-91b3-1e2d953650b1][Lombardia]]
- [[id:f8f67b46-a35b-4412-8759-5fae9fc72cfd][Marche]]
- [[id:57706daf-335f-4fa6-b08a-7834b4a4355b][Molise]]
- [[id:9a97002d-d8b0-4c9b-b3ea-503bbf43c847][Piemonte]]
- [[id:86a4fb22-fcd7-4e6b-81c0-b119ff475a17][Puglia]]
- [[id:bab3cc53-b707-48de-a1fd-b53fb53c3f39][Sardegna]]
- [[id:2e9dc2fa-709b-4c8b-9e69-f1b48961fccb][Sicilia]]
- [[id:de860b84-b7fe-42a2-8d77-5b325b363096][Toscana]]
- [[id:154a7f1d-4205-402d-bba4-b0cf947255e5][Trentino-Alto Adige]]
- [[id:6a6fd0db-3aae-4462-959b-0812993235a1][Umbria]]
- [[id:31a83d4c-87fc-437e-a6a5-5177ed081031][Valle d'Aosta]]
- [[id:0edb10b4-b3d9-40c4-9eef-576fe4773312][Veneto]]
```

