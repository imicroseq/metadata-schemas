# consensus_sequence

SONG analysis schema for clinical consensus sequences, with its Elasticsearch and Arranger configuration.

## Picklists

The picklists in `schemas/consensus_sequence.json` follow CIDGOH's CanCOGeN Covid-19 template, last compared with [Pathogen Genomics Package 5.6.5](https://github.com/cidgoh/pathogen-genomics-package/releases/tag/PGPv5.6.5). Labs prepare their metadata with that template in DataHarmonizer, so a value the template offers that this schema lacks fails their upload. Compare the two again with each CIDGOH release, keeping the departures below.

Departures from the template:

- `host_age_bin` groups every age above 89 as `90+`, where the template offers `90 - 99` and `100+`. Ages that high are rare enough that a finer bin, read with a record's collection date and region, can point to one person. Don't add the template's finer bins.
- `geo_loc_country` accepts only Canada, since the iMicroSeq Data Portal holds only Canadian data.
- Values the template has since dropped or corrected stay, because records already submitted may use them: `Wash` in `collection_method`, `Nunuvut` in `sample_collected_by`, and `nsp1` to `nsp10` with a trailing space in `gene_name`.
