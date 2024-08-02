# Terms

Term | Status
:--- | :---
[Shortname](#shortname) | Required
[Title](#title) | Required
[Publishing organization](#publishing-organization) | Required
[Type](#type) | Required
[Subtype](#subtype) | Share if available
[Metadata language](#metadata-language) | Required
[Data language](#data-language) | Required
[Update frequency](#update-frequency) | Required
[Data license](#data-license) | Required
[Description](#description) | Required

# Details

## Shortname

The shortname is used to reference the dataset on the IPT or GitHub (it is part of the URL). It should be lowercase, hyphenated and stable. It cannot be changed once the dataset is created. Shortname generally starts with the name of project, institute, expedition code or taxonomic group, so datasets of the same origin appear together (`raatd_`, `seastars_`, `antarxvii_`). Use hyphen within group of words and underscore to delimit the groups.

Example:

```yaml
<institution-code>_<expedition-code>_<taxonomic-group>
bas_jr275_holothuroidea
```

## [Title](https://sbclter.msi.ucsb.edu/external/InformationManagement/EML_211_schema/docs/eml-2.1.1/eml-resource.html#title)

The title is a human readable name for the dataset, succinctly describing its scope and with capitalization where necessary. This will be the long title of the dataset and how the dataset will be cited.

If it is linked to a paper, use the same name as the paper but add `-data` suffix.

Example:

```
Sea cucumbers (Echinodemata, Holothuroidea) from the JR275 expedition to the Eastern Weddell Sea, Antarctica - Data
```

https://ipt.biodiversity.aq/resource?r=bas_jr275_holothuroidea

## Publishing organization

Is set by the IPT when registering the dataset and cannot be changed later.

Publishing organization | Type of datasets
:--|:--
Antarctic Biodiversity Information Facility (AntaBIF) | terrestrial 
SCAR - AntOBIS | marine 
SCAR - Microbial Antarctic Resource System | microbial 

We can also publish on behalf of others. Currently we have agreements with

- British Antarctic Survey
- Italian Antarctic National Museum (MNA, section Genoa)

Please get in touch with us at data-biodiversity-aq@naturalsciences.be if you like us to publish data on your behalf but your institute is not listed above.

## Type

> The type of resource. The value of this field depends on the core mapping of the resource and is no longer editable if the Darwin Core mapping has already been made.

```
Metadata-only
Occurrence
Sampling event
Checklist
```

## Subtype

A dropdown menu:

```yaml
The subtype of the resource. The options for this field depend on the Type field.

    Taxonomic Authority: a taxonomic checklist that is authoritative in its classification and synonymy
    Nomenclator Authority: a nomenclatoral checklist that is authoritative in the pure names and publication information
    Inventory Thematic: a thematic checklist that has a theme for grouping names, e.g. parasites of elephants
    Inventory Regional: a regional checklist that has a regional commonality in grouping names, e.g. species in a protected area
    Global Species Dataset: a taxonomic checklist with a global, spatial coverage. This subtype is used in particular by the Catalogue of Life to assemble its aggregated checklist
    Derived from Occurrence: a taxonomic checklist that has been derived from data that was originally occurrence data
    Specimen: Specimen data. Possible museum collection
    Observation: Observation data. Possible monitoring and field observations
```

## Metadata language

> The language in which the metadata document is written.

```
English
```

## Data language

> The primary language in which the described data (not the metadata document) is written.

```
English
```

## Update frequency

> The frequency with which changes are made to the resource after the initial resource has been published. For convenience, its value will default to the auto-publishing interval (if auto-publishing has been turned on), however, it can always be overridden later. Please note a description of the maintenance frequency of the resource can also be entered on the Additional Metadata page.

A dropdown menu:

```
Not planned # For datasets that are no longer updated
As needed   # For datasets with irregular updates
Annually    # Or similar, for ongoing monitoring
Unknown
```

## Data license

The license that you apply to a dataset provides a standardized way to define appropriate uses of your work. We encourages publishers to adopt the least restrictive license possible from among three machine-readable options (CC0 1.0, CC-BY 4.0 or CC-BY-NC 4.0) to encourage the widest possible use and application of data. If you are unable to choose one of the three options, and your dataset contains occurrence data, you will not be able to register your dataset with GBIF or make it globally discoverable through GBIF.org. If you feel unable to select one of the three options, please contact us at data-biodiversity-aq@naturalsciences.be or open an issue in this repo.

For other publishing organizations, this should be discussed, but note that GBIF only allows [three licenses](https://www.gbif.org/terms) and that `CC BY-NC` does technically not meet the requirements of open data (as it excludes certain use).

```
Creative Commons — Attribution 4.0 International — CC BY 4.0
```

## Description

> A brief overview of the resource that is being documented broken into paragraphs.

The description acts as the abstract for the dataset: it should allow the user to understand its origin, scope, and terms of use. It is often the only descriptive metadata that appears on metadata portals, such as ...

The description is divided in 4 paragraphs:

Paragraph | Content | Status
:--- | :--- | :---
1 | Description of the dataset | Required
2 | Generalized and/or withheld information | Share if available
3 | Terms of use | Required
4 | Project/funding acknowledgement | Strongly recommended

### Paragraph 1

Paragraph 1 describes the dataset and has the following structure:

- First sentence: `Dataset title is a x type dataset published by y`. Reference the data paper if applicable:
- More loose description of context, including geographic, temporal and taxonomic scope.


Occurrence dataset [Sea cucumbers (Echinodemata, Holothuroidea) from the JR275 expedition to the Eastern Weddell Sea, Antarctica - Data](https://ipt.biodiversity.aq/resource?r=bas_jr275_holothuroidea):

> 37 holothuroid species including 6 potentially new are reported from the Eastern Weddell Sea in Antarctica. Information regarding sea cucumbers in this dataset is based on Agassiz Trawl (AGT) samples collected during the British Antarctic Survey cruise JR275 on the RRS James Clark Ross in the austral summer of 2012. Species presence by site and an appendix of holothuroid identifications are included. Species occurrence in the Weddell Sea as reported by O’Loughlin et al. 2010 is updated to include new holothuroids from this expedition. 

- Indicate standardization to Darwin Core Archive and describe most relevant fields: `Here it is published as a standardized Darwin Core Archive and includes ...`
- Last sentence with GitHub link: `Issues with the dataset can be reported at <GitHub repo of the dataset>` 

### Paragraph 2

Paragraph 2 generally only applies to occurrence datasets, and describes how data are generalized and/or withheld, so users are informed of any significant information loss.

> Generalized and/or withheld information: as these are sensitive priority species, location information is generalized to 1, 5 or 10 km Universal Transverse Mercator (UTM) grid cells. Original locations are available upon request.

### Paragraph 3

This paragraph contains a standard phrasing regarding biodiversity.aq usage norms, acknowledgement for support and how to contact the people involved. It can be copy/pasted verbatim for biodiversity.aq datasets, but can deviate a bit for other publishing organizations.

> This dataset was published as open data with technical support provided by SCAR Antarctic Biodiversity Portal (biodiversity.aq) (BELSPO project RT/23/ADVANCE). Please follow the guidelines from the SCAR Data Policy (SCAR, 2023) when using the data. Please contact us via the contact information provided in the metadata or via data-biodiversity-aq@naturalsciences.be for any inquiry about this dataset. Issues with dataset can be reported at https://github.com/biodiversity-aq/data-publication/

The SCAR Data Policy referenced should be included in the bibliography section of the dataset:

> The Scientific Committee on Antarctic Research. “SCAR Report 42 - September 2022 - SCAR Data Policy (2022)”. Zenodo, April 13, 2023. https://doi.org/10.5281/zenodo.7825314.

### Paragraph 4

Paragraph 4 acknowledges the project and/or funding. Examples:

> This dataset is part of the Biodiversity, Evolution and Adaptation Project of the Environmental Change and Evolution Program of the British Antarctic Survey.