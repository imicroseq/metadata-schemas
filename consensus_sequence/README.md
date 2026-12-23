# consensus_sequence

SONG analysis schema for clinical consensus sequences, with its Elasticsearch and Arranger configuration.

## Registering in SONG

SONG renders a registered schema with only its own base definitions, so a `$ref` into this file's `definitions` block never resolves. SONG still accepts the registration, and then every validation against that version fails. Write every rule out where it applies, and before registering a change in prod, register it in dev and submit an analysis that uses it.

## Picklists

The picklists in `schemas/consensus_sequence.json` follow CIDGOH's CanCOGeN Covid-19 template, last compared with [Pathogen Genomics Package 5.6.5](https://github.com/cidgoh/pathogen-genomics-package/releases/tag/PGPv5.6.5). Labs prepare their metadata with that template in DataHarmonizer, so a value the template offers that this schema lacks fails their upload. Compare the two again with each CIDGOH release, keeping the departures below.

Departures from the template:

- `host_age_bin` groups every age above 89 as `90+`, where the template offers `90 - 99` and `100+`. Ages that high are rare enough that a finer bin, read with a record's collection date and region, can point to one person. Don't add the template's finer bins.
- `geo_loc_country` accepts only Canada, since the iMicroSeq Data Portal holds only Canadian data.
- `collection_method` keeps `Wash`, which the template has since dropped, because published records use it.
