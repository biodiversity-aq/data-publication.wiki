# Terms

Term | Status | OBIS | GBIF
:--|:--|:--|:--
[occurrenceID](#occurrenceID) | Required | Required | Required
[scientificName](#scientificName) | Required | Required | Required
[scientificNameID](#scientificNameID) | Required | Required | 
[eventDate](#eventDate) | Required | Required | Required
[eventTime](#eventTime) | Share if available | | Share if available
[country](#country) | Share if available | | Share if available
[decimalLongitude](#decimalLongitude) | Required | Required | Recommended
[decimalLatitude](#decimalLatitude) | Required | Required | Recommended
[occurrenceStatus](#occurrenceStatus) | Required | Required | 
[geodeticDatum](#geodeticDatum) | Required | Recommended | Recommended
[minimumDepthInMeters](#minimumDepthInMeters) | Recommended | Recommended |
[maximumDepthInMeters](#maximumDepthInMeters) | Recommended | Recommended |
[coordinateUncertaintyInMeters](#coordinateUncertaintyInMeters) | Recommended | Recommended | Recommended
[samplingProtocol](#samplingProtocol) | Recommended | Recommended | 
[countryCode](#countryCode) | Recommended | | Recommended
[taxonRank](#taxonRank) | Recommended | | Recommended
[kingdom](#kingdom) | Recommended | | Recommended
[individualCount](#individualCount) | Recommended | | Recommended
[organismQuantity](#organismQuantity) | Recommend to duplicate in occurrence and MoF | Recommend using MoF | Recommended
[organismQuantityType](#organismQuantityType) | Recommend to duplicate in occurrence and MoF | Recommend using MoF | Recommended
[locality](#locality) | Share if available
[verbatimLocality](#verbatimLocality) | Do not use



# Details

## occurrenceID

Should be globally unique and ideally stable. We recommend to construct `occurrenceID` with the following structure:

```
[expedition code]_[station number]_[sampling method]_[sample ID]
```

- `-` hypen should be used to delimit within `expedition code`, `station number`, `sampling method` and `sample ID`
- `_` underscore can be used to delimit between these terms.

```yaml
ANTARXXVII-Leg1_EST51_VV_BS17
Expedition code: ANTARXXVII-Leg1
Station number: EST51
Sampling method: Van Veen grab sampler
Sample ID: BS17 (brittle star)
```

This makes the structure of dataset easier to understand. 

### OBIS recommendation

> In the absence of a persistent globally unique identifier, one could be constructed by combining the `institutionCode`, the `collectionCode` and the `catalogNumber`.

## scientificName

https://dwc.tdwg.org/terms/#dwc:scientificName

Should always contain the originally recorded scientific name, even if the name is currently a synomym. This is necessary to be able to track back records to the original dataset. The name should be at the lowest possible taxonomic rank, preferably at species level or lower, but higher ranks, such as genus, family, order, class etc are also acceptable.

In case of uncertain identifications, and the scientific name contains qualifiers such as cf., ? or aff., then this name should go in `identificationQualifier`.

Authorship should be excluded in `scientificName` and goes to the [scientificNameAuthorship](#scientificNameAuthorship) field.

e.g.:

```
Charcotia obesa
```

## scientificNameAuthorship

https://dwc.tdwg.org/terms/#dwc:scientificNameAuthorship

include authorship in scientificName, and only use scientificNameAuthorship for that purpose.

e.g.: 

```
Chevreux, 1906
```

## scientificNameID

https://dwc.tdwg.org/terms/#dwc:scientificNameID

A WoRMS LSID should be added in scientificNameID. 

OBIS will use this identifier to pull the taxonomic information from the World Register of Marine Species (WoRMS) into OBIS, such as the taxonomic classification and the accepted name in case of invalid names or synonyms.

Example LSID of Solea solea:

```
urn:lsid:marinespecies.org:taxname:127160
```

## eventDate

https://dwc.tdwg.org/terms/#dwc:eventDate

Use [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) standard with hyphens.

Date and time are separated by `T`. Times can have a time zone indicator at the end, if this is not the case then the time is assumed to be local time. When a time is UTC, a `Z` is added.

```
1973-02-28T15:25:00
2005-08-31T12:11+12
1993-01-26T04:39+12/1993-01-26T05:48+12
2008-04-25T09:53Z
1948-09-13
1993-01/02
1993-01
1993
```

[ISO 8601 durations](https://en.wikipedia.org/wiki/ISO_8601#Durations) should not be used.

## eventTime

## country

## decimalLatitude

https://dwc.tdwg.org/terms/#dwc:decimalLatitude

The number of decimals should be appropriate for the level of uncertainty in `coordinateUncertaintyInMeters` (at least within an order of magnitude). 

## decimalLongitude

https://dwc.tdwg.org/terms/#dwc:decimalLongitude

## occurrenceStatus

https://dwc.tdwg.org/terms/#dwciri:occurrenceStatus

Should only be filled in with `present` or `absent`.

For records that are [basisOfRecord](https://github.com/biodiversity-aq/data-publication/wiki/Data-guidelines-for-record-level-terms#basisofrecord) == `MaterialSample`, leave this field blank.

## geodeticDatum

https://dwc.tdwg.org/terms/#dwc:geodeticDatum

Use EPSG code of the spatial reference system (SRS). 

e.g. For WGS84, please use

```
EPSG:4326
```

## coordinateUncertaintyInMeters



## minimumDepthInMeters

https://dwc.tdwg.org/terms/#dwc:minimumDepthInMeters

Keep in mind while filling in `minimumDepthInMeters` and `maximumDepthInMeters` that this should be the depth at which the sample was taken and not the water column depth at that location.

## maximumDepthInMeters

https://dwc.tdwg.org/terms/#dwc:maximumDepthInMeters

Same as [minimumDepthInMeters](#minimumDepthInMeters)

## samplingProtocol

https://dwc.tdwg.org/terms/#dwciri:samplingProtocol

OBIS recommends to add sampling facts to [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) extension.

Recommended to use vocabulary for this field:

- BODC Parameter Usage Vocabulary (P01)
	- documentation: https://github.com/nvs-vocabs/P01
	- vocabulary: http://vocab.nerc.ac.uk/collection/P01/current/
	- search: https://www.bodc.ac.uk/resources/vocabularies/vocabulary_search/P01/
- OBIS sampling instruments and methods attributes (Q01)
	- vocabulary: http://vocab.nerc.ac.uk/collection/Q01/current/
	- search: https://www.bodc.ac.uk/resources/vocabularies/vocabulary_search/Q01/

Please select vocabularies that are as general as possible. If you don't know how, please contact your data manager.

## countryCode

https://dwc.tdwg.org/terms/#dwc:countryCode

> The standard code for the country in which the Location occurs.

This is the `countryCode` of the occurrence, not the `countryCode` of publisher.

Use the [ISO 3166-1-alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code.

## taxonRank

https://dwc.tdwg.org/terms/#dwc:taxonRank

Determines the level of identification.

Please use vocabulary for this field:

```
kingdom
phylum
class
order
family
genus
species
subspecies
```

> `kingdom` and `taxonRank` can help OBIS in identifying the provided scientificName in case the name is not available in WoRMS. `kingdom` in particular can help us find alternative genus-species combinations and avoids linking the name to homonyms.


## kingdom

https://dwc.tdwg.org/terms/#dwc:kingdom

> `kingdom` and `taxonRank` can help OBIS in identifying the provided scientificName in case the name is not available in WoRMS. `kingdom` in particular can help us find alternative genus-species combinations and avoids linking the name to homonyms.


## individualCount

https://dwc.tdwg.org/terms/#dwc:individualCount

Do not use this field if the occurrence is a material (`basisOfRecord` == `MaterialSample`).

OBIS recommends to add measurements to [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) extension.

We recommend to also fill in this field in occurrence as well as [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) if using one because eMoF is not parsed by GBIF.


## organismQuantity

https://dwc.tdwg.org/terms/#dwc:organismQuantity

OBIS recommends to add measurements to [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) extension.

We recommend to also fill in this field in occurrence as well as [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) if using one because eMoF is not parsed by GBIF.

## organismQuantityType

https://dwc.tdwg.org/terms/#dwc:organismQuantity

OBIS recommends to add measurements to [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) extension.

We recommend to also fill in this field in occurrence as well as [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) if using one because eMoF is not parsed by GBIF.

## locality

Place name or locality description. Can be verbatim or corrected.

## verbatimLocality

We previously used this field to to indicate that locality information was not cleaned. Since this field doesn't end up in GBIF csv downloads, we now recommend to use `locality` instead.


