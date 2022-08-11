# Terms

DwC class | Term | Status | OBIS | GBIF
:--| :--|:--|:--|:--
Occurrence | [occurrenceID](#occurrenceID) | Required | Required | Required
Occurrence | [occurrenceStatus](#occurrenceStatus) | Required | Required | 
Occurrence | [organismQuantity](#organismQuantity) | Recommend to duplicate in occurrence and MoF | Recommend using MoF | Strongly recommended
Occurrence | [organismQuantityType](#organismQuantityType) | Recommend to duplicate in occurrence and MoF | Recommend using MoF | Strongly recommended
Occurrence | [recordedBy](#recordedBy) | Strongly recommended | | 
GBIF Occurrence | [recordedByID](#recordedByID) | Strongly recommended | | 
Occurrence | [individualCount](#individualCount) | Recommended | | Strongly recommended
Occurrence | [associatedReferences](#associatedReferences) | Share if available | | 
Occurrence | [sex](#sex) |  Recommend to duplicate in occurrence and MoF | Recommend using MoF | 
Occurrence | [lifeStage](#lifeStage) |  Recommend to duplicate in occurrence and MoF | Recommend using MoF | 
Occurrence | [behavior](#behavior) |  Recommend to duplicate in occurrence and MoF | Recommend using MoF | 
Occurrence | [occurrenceRemarks](#occurrenceRemarks) | Share if applicable | | 
Event | [eventDate](#eventDate) | Required | Required | Required
Event | [eventTime](#eventTime) | Share if available | | Share if available
Event | [samplingProtocol](#samplingProtocol) | Recommended | Recommended | 
Event | [fieldNumber](#fieldNumber) | Recommended | | 
Location | [decimalLongitude](#decimalLongitude) | Required | Required | Strongly recommended
Location | [decimalLatitude](#decimalLatitude) | Required | Required | Strongly recommended
Location | [footprintWKT](#footprintWKT) | Share if applicable | | 
Location | [coordinateUncertaintyInMeters](#coordinateUncertaintyInMeters) | Required | Recommended | Strongly recommended
Location | [geodeticDatum](#geodeticDatum) | Required | Recommended | Strongly recommended
Location | [locality](#locality) | Share if available
Location | [verbatimLocality](#verbatimLocality) | Do not use
Location | [country](#country) | Share if available | | Share if available
Location | [countryCode](#countryCode) | Recommended | | Strongly recommended
Location | [minimumDepthInMeters](#minimumDepthInMeters) | Recommended | Recommended |
Location | [maximumDepthInMeters](#maximumDepthInMeters) | Recommended | Recommended |
Taxon | [scientificName](#scientificName) | Required | Required | Required
Taxon | [scientificNameID](#scientificNameID) | Required | Required | 
Taxon | [scientificNameAuthorship](#scientificNameAuthorship) | Recommended | | 
Taxon | [taxonRank](#taxonRank) | Recommended | | Strongly recommended
Taxon | [kingdom](#kingdom) | Recommended | | Strongly recommended
Identification | [identificationQualifier](#identificationQualifier) | Share if applicable | | 
Identification | [dateIdentified](#dateIdentified) | Strongly recommended | | 
Identification | [identifiedBy](#identifiedBy) | Strongly recommended | | 
Identification | [identifiedByID](#identifiedByID) | Strongly recommended | | 



# Details

## Occurrence

### occurrenceID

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

OBIS recommends that in the absence of a persistent globally unique identifier, one could be constructed by combining the `institutionCode`, the `collectionCode` and the `catalogNumber`.

### occurrenceStatus

https://dwc.tdwg.org/terms/#dwciri:occurrenceStatus

Should only be filled in with `present` or `absent`.

For records that are [basisOfRecord](https://github.com/biodiversity-aq/data-publication/wiki/Data-guidelines-for-record-level-terms#basisofrecord) == `MaterialSample`, leave this field blank.

### organismQuantity

https://dwc.tdwg.org/terms/#dwc:organismQuantity

OBIS recommends to add measurements to [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) extension.

We recommend to also fill in this field in occurrence as well as [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) if using one because eMoF is not parsed by GBIF.

### organismQuantityType

https://dwc.tdwg.org/terms/#dwc:organismQuantity

OBIS recommends to add measurements to [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) extension.

We recommend to also fill in this field in occurrence as well as [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) if using one because eMoF is not parsed by GBIF.

### recordedBy

https://dwc.tdwg.org/terms/#dwc:recordedBy

> A list (concatenated and separated) of names of people who assigned the Taxon to the subject.

We recommended to use it in the following format, separate the values in a list with space vertical bar space (` | `).

```
[first name] [last name] | [first name] [last name]
```

e.g.

```
Anton Van de Putte | Yi-Ming Gan
```

### recordedByID

https://rs.gbif.org/core/dwc_occurrence_2020-07-15.xml

> An unordered list (concatenated and separated) of IDs representing names of people responsible for recording the original Occurrence. The recommended best practice is to separate the values with a vertical bar (` | `).

We recommend to use only ORCID for this.

e.g.

```
https://orcid.org/0000-0001-6215-3617 | https://orcid.org/0000-0001-7087-2646
```

### individualCount

https://dwc.tdwg.org/terms/#dwc:individualCount

Do not use this field if the occurrence is a material ([basisOfRecord](https://github.com/biodiversity-aq/data-publication/wiki/Data-guidelines-for-record-level-terms#basisofrecord) == `MaterialSample`).

OBIS recommends to add measurements to [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) extension.

We recommend to also fill in this field in occurrence as well as [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) if using one because eMoF is not parsed by GBIF.

### associatedReferences

https://dwc.tdwg.org/terms/#dwc:associatedReferences

> A list (concatenated and separated) of identifiers (publication, bibliographic reference, global unique identifier, URI) of literature associated with the occurrence.

Example: If you want to add a record from literature you should use 

```yaml
basisOfRecord: HumanObservation 
type: Text
associatedReferences: Bibliographic reference
```

### sex

https://dwc.tdwg.org/terms/#dwc:sex

> The sex of the biological individual(s) represented in the Occurrence.

Recommended best practice is to use a controlled vocabulary: see [BODC vocab: S10](https://vocab.nerc.ac.uk/collection/S10/current/)

OBIS recommends to add measurements to [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) extension.

We recommend to also fill in this field in occurrence as well as [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) if using one because eMoF is not parsed by GBIF.

### lifeStage

https://dwc.tdwg.org/terms/#dwc:lifeStage

Recommended best practice is to use a controlled vocabulary: see [BODC vocab: S11](http://vocab.nerc.ac.uk/collection/S11/current/)

OBIS recommends to add measurements to [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) extension.

We recommend to also fill in this field in occurrence as well as [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) if using one because eMoF is not parsed by GBIF.

### behavior

https://dwc.tdwg.org/terms/#dwc:behavior

No OBIS recommended vocabulary available

OBIS recommends to add measurements to [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) extension.

We recommend to also fill in this field in occurrence as well as [extended Measurement or Fact (eMoF)](https://obis.org/manual/dataformat/#emof) if using one because eMoF is not parsed by GBIF.

### occurrenceRemarks

https://dwc.tdwg.org/terms/#dwc:occurrenceRemarks

> can hold any comments or notes about the occurrence.


---

## Event

### eventDate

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

### eventTime 

Use [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) standard.

Times can have a time zone indicator at the end, if this is not the case then the time is assumed to be local time. When a time is UTC, a `Z` is added.

### samplingProtocol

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

Please select vocabularies that are as general as possible. 

More references for vocabularies:

- BODC vocab L22: https://www.bodc.ac.uk/resources/vocabularies/vocabulary_search/L22/
- [IOOS documentation](https://ioos.github.io/bio_data_guide/intro.html#controlled-vocabularies)
- Current vocabularies used in OBIS: https://mof.obis.org/
- OBIS manual: https://obis.org/manual/dataformat/#emof 

### fieldNumber

> An identifier given to the event in the field. Often serves as a link between field notes and the Event.

We recommend to use the formal `station number` of a specific expedition.

---

## Location


### decimalLatitude

https://dwc.tdwg.org/terms/#dwc:decimalLatitude

The number of decimals should be appropriate for the level of uncertainty in [coordinateUncertaintyInMeters](#coordinateUncertaintyInMeters) (at least within an order of magnitude). 

### decimalLongitude

https://dwc.tdwg.org/terms/#dwc:decimalLongitude

Same as [decimalLatitude](#decimalLongitude)

### footprintWKT

If a sampling location is not a point, such as tracks, transects, tows, trawls, habitat extent or when an exact location is not known, `footprintWKT` can be used to represent the shape of the location.

WKT strings can be created using OBIS' [WKT tool](https://obis.org/maptool/). This tool also calculates a midpoint and a radius, which can then be added to [decimalLongitude](#decimalLongitude), [decimalLatitude](#decimalLatitude), and [coordinateUncertaintyInMeters](#coordinateUncertaintyInMeters) respectively. There is also an [R tool](#https://github.com/iobis/obistools#calculate-centroid-and-radius-for-wkt-geometries) to calculate the centroid and radius for WKT polygons.

### coordinateUncertaintyInMeters

> The horizontal distance (in meters) from the given decimalLatitude and decimalLongitude describing the smallest circle containing the whole of the location. 

Leave the value empty if the uncertainty is unknown, cannot be estimated, or is not applicable (because there are no coordinates). Zero is not a valid value for this term. This one is actually closely linked to the number of decimals in your latitude and longitude values.

decimal places | decimal degrees | DMS | Object that can be unambiguously recognized at this scale | N/S or E/W at equator | E/W at 67N/S
:--|:--|:--|:--|:--|:--|
0| 1.0 | 1° 00' 0 | country or large region | 111.32 km | 43.496 km |
1| 0.1 | 0° 06' 0 | large city or district | 11.132 km | 4.3496 km |
2| 0.01 | 0° 00' 36 | town or village | 1.1132 km | 434.96 m |
3| 0.001 | 0° 00' 3.6 | neighborhood | street | 111.32 m | 43.496 m |
4| 0.0001 | 0° 00' 0.36 | individual street | land parcel | 11.132 m | 4.3496 m |
5| 0.00001 | 0° 00' 0.036 | individual trees | door entrance | 1.1132 m | 434.96 mm |
6| 0.000001 | 0° 00' 0.0036 | individual humans | 111.32 mm | 43.496 mm |
7| 0.0000001 | 0° 00' 0.00036 | practical limit of commercial surveying | 11.132 mm | 4.3496 mm |
8| 0.00000001 | 0° 00' 0.000036 | specialized surveying (e.g. tectonic plate mapping) | 1.1132 mm | 434.96 µm

Examples:

Reasonable lower limit of a GPS reading under good conditions if the actual precision was not recorded at the time.

```
30
```

### geodeticDatum

https://dwc.tdwg.org/terms/#dwc:geodeticDatum

Use EPSG code of the spatial reference system (SRS). 

e.g. For WGS84, please use

```
EPSG:4326
```

### locality

Place name or locality description. Can be verbatim or corrected.

### verbatimLocality

We previously used this field to to indicate that locality information was not cleaned. Since this field doesn't end up in GBIF csv downloads, we now recommend to use `locality` instead.

### country

https://dwc.tdwg.org/terms/#dwc:country

> The name of the country or major administrative unit of the occurrence

Not the dataset publishing country.

### countryCode

https://dwc.tdwg.org/terms/#dwc:countryCode

> The standard code for the country in which the Location occurs.

This is the `countryCode` of the occurrence, not the `countryCode` of publisher.

Use the [ISO 3166-1-alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code.


### minimumDepthInMeters

https://dwc.tdwg.org/terms/#dwc:minimumDepthInMeters

Keep in mind while filling in `minimumDepthInMeters` and `maximumDepthInMeters` that this should be the depth at which the sample was taken and not the water column depth at that location.

### maximumDepthInMeters

https://dwc.tdwg.org/terms/#dwc:maximumDepthInMeters

Same as [minimumDepthInMeters](#minimumDepthInMeters)

---

## Taxon


### scientificName

https://dwc.tdwg.org/terms/#dwc:scientificName

Should always contain the originally recorded scientific name, even if the name is currently a synomym. This is necessary to be able to track back records to the original dataset. The name should be at the lowest possible taxonomic rank, preferably at species level or lower, but higher ranks, such as genus, family, order, class etc are also acceptable.

In case of uncertain identifications, and the scientific name contains qualifiers such as cf., ? or aff., then this name should go in `identificationQualifier`.

Authorship should be excluded in `scientificName` and goes to the [scientificNameAuthorship](#scientificNameAuthorship) field.

e.g.:

```
Charcotia obesa
```

### scientificNameID

https://dwc.tdwg.org/terms/#dwc:scientificNameID

A WoRMS LSID should be added in scientificNameID. 

OBIS will use this identifier to pull the taxonomic information from the World Register of Marine Species (WoRMS) into OBIS, such as the taxonomic classification and the accepted name in case of invalid names or synonyms.

Example LSID of Solea solea:

```
urn:lsid:marinespecies.org:taxname:127160
```

### scientificNameAuthorship

https://dwc.tdwg.org/terms/#dwc:scientificNameAuthorship

include authorship in scientificName, and only use scientificNameAuthorship for that purpose.

e.g.: 

```
Chevreux, 1906
```


### taxonRank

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


### kingdom

https://dwc.tdwg.org/terms/#dwc:kingdom

> `kingdom` and `taxonRank` can help OBIS in identifying the provided scientificName in case the name is not available in WoRMS. `kingdom` in particular can help us find alternative genus-species combinations and avoids linking the name to homonyms.

---

## Identification

### identificationQualifier

https://dwc.tdwg.org/terms/#dwc:identificationQualifier

A brief phrase or a standard term (“cf.”, “aff.”) to express the determiner’s doubts about the identification.

The use of **confer** meaning compare and abbeviated to *cf.* in a scientific name means that the person using the name is saying the animal should be compared to a given species, as it might not be exactly the same species. It’s a way of applying a provisional name to a species and is most frequently used when new fish are discovered that look slightly different to the form normally encountered. It indicates that the fish might be a variant of the same species, but could also turn out to be something completely different.

**Species affinis** (commonly abbreviated to: sp. aff., aff., or affin.) indicates that available material or evidence suggests that the proposed species is related to, has an affinity to, but is not identical to, the species with the binomial name that follows.

**Species** abbreviated as sp. commonly occurs when authors are confident that some individuals belong to a particular genus but are not sure to which exact species they belong.

Authors may also use “spp.” (**Species pluralis**) as a short way of saying that something applies to many species within a genus, but not to all.

scientificName |	scientificNameAuthorship | identificationQualifier | taxonrank | interpretation
:--|:--|:--|:--|:--
Electrona |	Goode & Bean, 1896 |	aff. risso | genus | I collected something that looks like Electrona risso but I’m not sure.
Electrona antarctica |	Günther, 1878 |	| species | I’m 100% sure this is Electrona antarctica
Electrona |	Goode & Bean, 1896 |	sp.  | genus | I’m sure about the genus, but it could be any one of multiple species
Electrona | Goode & Bean, 1896 | spp. | genus | I have this bag with fish; I’m sure about the genus but it could be a variety of species within the genus

### dateIdentified

> Use [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) standard with hyphens.

This one is very seldom filled out but it is actually an important one and it should be specific. It should be the person that did the actual identification not the suprvisor.

In case of a reindentification it is often useful to be able to contact the person who did the initial identification.

### identifiedBy

https://dwc.tdwg.org/terms/#dwc:identifiedBy

> A list (concatenated and separated) of names of people who assigned the Taxon to the subject.

We recommended to use it in the following format, separate the values in a list with space vertical bar space (` | `).

```
[first name] [last name] | [first name] [last name]
```

e.g.

```
Anton Van de Putte | Yi-Ming Gan
```

### identifiedByID

https://rs.gbif.org/core/dwc_occurrence_2020-07-15.xml

> An unordered list (concatenated and separated) of IDs representing names of people assigned the Taxon to the subject. The recommended best practice is to separate the values with a vertical bar (` | `).

We recommend to use only ORCID for this.

e.g.

```
https://orcid.org/0000-0001-6215-3617 | https://orcid.org/0000-0001-7087-2646
```


