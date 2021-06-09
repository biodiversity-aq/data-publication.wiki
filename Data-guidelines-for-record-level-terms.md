# Record level terms

Term | Status
--- | ---
[type](#type) | Required *
[modified](#modified) | Do not use
[language](#language) | Required
[license](#license) | Required
[rightsHolder](#rightsholder) | Required
[accessRights](#accessrights) | Strongly recommended
[bibliographicCitation](#bibliographiccitation) | Do not use
[references](#references) | Share if available
[institutionID](#institutionid) | Avoid use
[collectionID](#collectionid) | Do not use
[datasetID](#datasetid) | Required *
[institutionCode](#institutioncode) | Required
[collectionCode](#collectioncode) | Strongly recommended *
[datasetName](#datasetname) | Required
[ownerInstitutioncode](#ownerinstitutioncode) | Do not use
[basisOfRecord](#basisofrecord) | Required
[informationWithheld](#informationwithheld) | Strongly recommended *
[dataGeneralizations](#datageneralizations) | Required *
[dynamicProperties](#dynamicproperties) | Avoid use

`*` Conditional, see Details section

# Details

## type

https://dwc.tdwg.org/terms/#dwc:type

The nature or genre of the resource. Must be populated with a value from the [DCMI type vocabulary](https://www.dublincore.org/specifications/dublin-core/dcmi-type-vocabulary/2010-10-11/).

Options include

```
Image
StillImage
MovingImage
Interactive Resource
PhysicalObject
Sound
Text
PhysicalObject
Collection
Dataset
Event
Service
Software
```

## modified

https://dwc.tdwg.org/terms/#dcterms:modified

Information we might have in our databases is often not reflective of all changes, such as changes in related tables or changes in the mapping. A better metric is the last modified information calculated by GBIF.

## language 

https://dwc.tdwg.org/terms/#dc:language

Must be English

```
en
```

## license 

https://dwc.tdwg.org/terms/#dcterms:license

According to [GBIF occurrence license processing data blog](https://data-blog.gbif.org/post/gbif-occurrence-license-processing/)

> GBIF would in all cases use the license given by the data owner in their metadata, while the data owner / publisher would ensure that this accurately reflects the content of the dataset - choosing the most restrictive available license for datasets with mixed licensing, and excluding records from the published dataset that cannot be satisfied by the agreed licensing schemes.

Recommendation: 

## rightsHolder 

https://dwc.tdwg.org/terms/#dcterms:rightsHolder

Organization who has the rights to the data and in the case of multiple rights holder, the organization who managed/made the decision to release those rights under CC0. Is often the same as publishing organization. Should be a single organization. 

* Acronym of publishing organization - for other datasets
  * Example: `BGM` for Botanical Garden Meise

## accessRights 

https://dwc.tdwg.org/terms/#dcterms:accessRights


## bibliographicCitation

https://dwc.tdwg.org/terms/#dcterms:bibliographicCitation

`bibliographicCitation` allows for providing different citations on record level, while a single citation for the entire dataset can and should be provided in the metadata (see EML). The citation at record level can have the format of a chapter in a book, where the book is the dataset citation. The record citation will have preference over the dataset citation. We do not, however, recommend to create different citations for every record, as this will explode the number of citations and will hamper the re-use of data. 

This field should not be used, it just stuffs the record with a citation that is easily outdated. Metadata is the place for citation. For checklists, the only valid use of this term is to indicate the source of the taxon record (a field `source` is not available in the taxon core, in contrast with distribution extension).
 
## references 

https://dwc.tdwg.org/terms/#dcterms:references

Should be a URL to that record on a public website.

Example:

```
http://waarnemingen.be/waarneming/view/113530380
```

## institutionID 

https://dwc.tdwg.org/terms/#dwc:institutionID

There is no single, widely-used registry for institutions, so avoid use.

For physical specimens, the recommended best practice is to use a code and identifier from a collections registry such as the [Global Registry of Biodiversity Repositories](http://grbio.org/).
Institution code | Institution name
:--|:--
AAS | British Antarctic Survey
BRM | Alfred-Wegener-Institut für Polar- und Meeresforschung
MNA | The Museo Nazionale dell’Antartide (Italian National Antarctic Museum in Genoa)
RBINS | Royal Belgian Institute of Natural Sciences 

## collectionID 

https://dwc.tdwg.org/terms/#dwc:collectionID

We hardly have any collection information, so do not use.

## datasetID 

https://dwc.tdwg.org/terms/#dwc:datasetID

Should be the full URL DOI of the dataset. Is generated after first publication of the dataset on GBIF, so can only be included on second publication.

May be a globally unique identifier or an identifier specific to a collection or institution.

Examples:

* `https://doi.org/10.15468/wtda1m` - for the Manual of Alien Plants Belgium
* `https://doi.org/10.15468/2dboyn` - for the Catalogue of the Rust Fungi of Belgium

## institutionCode 

https://dwc.tdwg.org/terms/#dwc:institutionCode

> institutionCode identifies the custodian institute (often by acronym)

Acronym of the organization who is custodian of the data. Should be the same as rightsholder. Should be a single organization.

* Acronym of publishing organization - for other datasets
  * Example: `BGM` for Botanical Garden Meise

## collectionCode 

https://dwc.tdwg.org/terms/#dwc:collectionCode

> `collectionCode` identifies the collection or dataset within that institute. Collections cannot belong to multiple institutes, so all records within a collection should have the same `institutionCode`. 

Strongly recommended if data are kept in a recognizable data system. Use the name, acronym, coden, or initialism identifying the collection or data set from which the record was derived. Avoid spaces.

Examples:

```
NBN
VIS
ABV
UvA-BiTS
```

## datasetName 

https://dwc.tdwg.org/terms/#dwc:datasetName

Title of the published dataset (same as [title in metadata](https://github.com/biodiversity-aq/data-publication/wiki/Metadata-guidelines#title)) identifying the data set from which the record was derived. Is useful as a human readable name of originating dataset in aggregated data.

## ownerInstitutionCode 

https://dwc.tdwg.org/terms/#dwc:ownerInstitutionCode

Do not use this field, it is too similar in definition to rightsHolder.

## basisOfRecord 

https://dwc.tdwg.org/terms/#dwc:basisOfRecord

basisOfRecord describes the nature of record. It has a to follow a specific vocabulary. Some of these might overlap sometimes. That is why it is useful to use `type` as well.

Vocabulary | Definition 
:--|:--
PreservedSpecimen | A specimen that has been preserved. This can be a museum specimen, a plant on an herbarium sheet, fish in a bag in a freezer.
FossilSpecimen | A resource describing a fossilized specimen.
LivingSpecimen | A resource describing a living specimen. For instance an animal in a zoo.
MaterialSample | A resource describing a material sample. For instance a material sample from an organism in the wild and sample put into a collection (blood sample, biopsy).
HumanObservation | A resource describing an observation made by one or more people. For instance an organism observed in the wild and written in field notes. Samples that were collected during an expedition but thrown back into the sea.
MachineObservation | An output of a machine observation process. Any kind of automated sensor like camera traps.
Occurrence | A resource describing an instance of the Occurrence class. NOTE: this value is ambiguous and hence should only be used when the resource type is unknown.

When the `basisOfRecord` is a `preservedSpecimen`, `LivingSpecimen` or `FossilSpecimen` please also add the `institutionCode`, `collectionCode` and `catalogNumber`, which will enable people to visit the collection and re-examine the material. 

Sometimes, for example in case of living specimens, a dataset can contain records pointing to the origin, the in-situ sampling position as well as a record referring to the ex-situ collection. In this case please add the event type information in `type` (e.g. `eventID`, `parentEventID`).


## informationWithheld 

https://dwc.tdwg.org/terms/#dwc:informationWithheld

Strongly recommended if substantial information is withheld (measurements, etc.). Only use the value “see metadata” and indicate in [second paragraph of description](https://github.com/biodiversity-aq/data-publication/wiki/Metadata-guidelines#paragraph-2-share-if-available).

## dataGeneralizations 

https://dwc.tdwg.org/terms/#dwc:dataGeneralizations

`dataGeneralizations` refers to actions taken to make the shared data less specific or complete than in its original form. Suggests that alternative data of higher quality may be available on request. This can be the case for occurrences of vulnerable or endangered species and there positions are converted to the center of grid cells.

Required if data are generalized. As this affects use of the data, it is preferred to have a short sentence rather than referring to metadata.

Example:

```
Coordinates are generalized to a 5x5km UTM grid
```

## dynamicProperties 

https://dwc.tdwg.org/terms/#dwc:dynamicProperties

Avoid use. Use [measurements or facts extension](http://rs.gbif.org/extension/dwc/measurements_or_facts.xml) instead. If included, format as JSON.


# See also 

This section also include recommendations from 

- [OBIS manual](https://obis.org/manual/darwincore/#records)
- [Darwin Core quick reference guide](https://dwc.tdwg.org/terms/#record-level)
- [EGABI19 cource material](https://scar.github.io/EGABIcourse19/metadata-darwin-core.html#darwin-core-details)
