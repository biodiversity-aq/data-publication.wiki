# Terms

Section | Terms | Status
:--- | :--- | :---
Geographic coverage | [Bounding box](#bounding-box) | Required
Geographic coverage | [Description](#description-1) | Required
Taxonomic coverage | [Description](#description-2) | Required
Taxonomic coverage | [Taxa](#taxa) | Required
Temporal coverage | [Temporal coverage](#temporal-coverage) | Required
Keywords | [GBIF provided keywords](#gbif-provided-keywords) | Required
Keywords | [Free keywords](#free-keywords) | Required

# Details

## Geographic coverage

### Bounding box

We recommend to use the "Automatically infer from source data" feature from IPT. 

### [Description](https://sbclter.msi.ucsb.edu/external/InformationManagement/EML_211_schema/docs/eml-2.1.1/eml-coverage.html#geographicDescription)

Keep concise and general. Bare minimum should be the name of the geographical area. We recommend to use [SCAR Composite Gazetteer](https://data.aad.gov.au/aadc/gaz/scar/). 

Useful things to mention:

- Habitats in which species were found

Examples:

> South Orkney Islands

> The samples were collected from different areas in the Southern Ocean, mainly the Weddell sea, South Orkney Islands and the Western Antarctic Peninsula. 

## Taxonomic coverage

### Description

Keep concise. Useful things to mention:

- The sampling focus (is often not a monophyletic group): `benthic invertebrates`, `waterbirds`

Example:

> Pycnogonida were identified to at least genus or species. 

### Taxa

We recommend to use the "Automatically infer from source data" feature from IPT. 

Example:

```
Kingdom 	Animalia
Phylum 	        Arthropoda
Class 	        Copepoda
Order 	        Calanoida, Cyclopoida, Harpacticoida
Family 	        Metridinidae, Peltidiidae, Calanidae, Laophontidae, Dactylopusiidae, Hemicyclopinidae, Stephidae, Ancorabolidae, Oithonidae, Harpacticidae, Ameiridae, Tisbidae, Acartiidae 
```


## Temporal coverage

We recommend to use the "Automatically infer from source data" feature from IPT. 

Example:

```
Start Date / End Date 	2018-12-29 / 2019-02-02
```

## Keywords

### GBIF provided keywords

Automatically added by the IPT:

- `GBIF Dataset Type Vocabulary: http://rs.gbif.org/vocabulary/gbif/dataset_type.xml`
- `GBIF Dataset Subtype Vocabulary: http://rs.gbif.org/vocabulary/gbif/dataset_subtype.xml`

### Free keywords

##### [Thesaurus](https://sbclter.msi.ucsb.edu/external/InformationManagement/EML_211_schema/docs/eml-2.1.1/eml-resource.html#keywordThesaurus)

- Use GCMD thesaurus: 

```
GCMD Science Keywords: https://gcmd.earthdata.nasa.gov/KeywordViewer/
```

##### [Keywords](https://sbclter.msi.ucsb.edu/external/InformationManagement/EML_211_schema/docs/eml-2.1.1/eml-resource.html#keyword)

- Keywords should only use capital letters where required
- Restrict to a maximum of 10 keywords

Keywords to avoid:

- `open data`: too general, applies to every dataset

Keywords to include (in order):

- Keywords from related article, if applicable
- Sampling focus: `alien species`, `juvenile fish`, `riparian habitat`
- Taxonomic group: `fishes`
- Region: `xxx`
- Project: `xxx`

Examples:

> COPEPODA, TERRA NOVA BAY, ROSS SEA, ZOOPLANKTON, COASTAL COPEPODA, DESALINATION UNIT