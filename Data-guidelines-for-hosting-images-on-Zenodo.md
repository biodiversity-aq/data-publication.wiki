## Fields

Field | Status
:--|:--
[Communities](#communities) | Required
[Upload type](#upload-type) | Required
[Publication date](#publication-date) | Required
[Title](#title) | Required
[Authors](#authors) | Required
[Description](#description) | Required
[Language](#language) | Required
[License](#license) | Required
[Contributors](#contributors) | Required
[DOI](#doi) | Leave blank
[Version](#version) | Recommended
[Related works](#related-works) | Recommended
[Keywords](#keywords) | Recommended
[Additional notes](#additional-notes) | Recommended
[References](#references) | Share if available

## Details

### Tips when uploading multimedia files to Zenodo to be hot-linked to simple multimedia extension

All multimedia files need to be uploaded to root, otherwise it cannot be hot-linked. Please see example: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.4942307.svg)](https://doi.org/10.5281/zenodo.4942307)

It is best to avoid having whitespace and special characters for the file names as they will be used to form the urls for the hotlink. Use `-` (hyphen) or `_` (underscore) for delimiter instead. Example:

> https://zenodo.org/record/4942307/files/st10_ikmt_a1.jpg


### Communities

Please add the Zenodo repository to

- [SCAR Scientific Committee on Antarctic Research](https://zenodo.org/communities/scar)
- [SCAR Antarctic Biodiversity Portal](https://zenodo.org/communities/scar-biodiversity-aq)

### Upload type

For specimen/still images:

```yaml
Upload type: Image
Image type: Photo
```

For video/audio, moving images:

```
Video/Audio
```

### Publication date

ISO 8601 format (YYYY-MM-DD) date of the first publication. e.g.

```
2021-06-14
```

### Title

Follow the format of:

```
[Title of dataset] - images
```

### Authors 

[Resource creators](https://github.com/biodiversity-aq/data-publication/wiki/Contacts#resource-creators) of dataset on EML.

Field | Recommendation
:--|:--
Name | Please use the format recommended by Zenodo: `[family name], [given name]`
Affiliation | Use the full affiliation
ORCID | Please provide whenever possible

### Description

3 paragraphs of description.

Paragraph 1 contains brief description of the content of upload.

> This upload contains photographs of [main taxonomic groups] taken by [photographers name] at [place/expedition code] from [start date] to [end date].

Paragraph 2 indicates the dataset associated with this upload.

> The full dataset is available at [IPT url]. 

Paragraph 3 is a standard paragraph across all datasets about data policy.

> The photographs of this upload are published under the license . Please follow the guidelines from the SCAR Data Policy (SCAR, 2023) when using the data. If you have any questions regarding this dataset, please contact us via the contact information provided in the metadata or via data-biodiversity-aq@naturalsciences.be. 

### Language

```
English
```

### License

We recommend `Creative Commons Zero v1.0 Universal` or `Creative Commons Attribution 4.0 International`. Please note that this is the license for the media and it does not need to be the same as your dataset.

```yaml
Access right: Open Access
License: Creative Commons Attribution 4.0 International
```

### Contributors

We recommend to include photographers, data collectors and data managers.

### DOI

Let Zenodo registers a new DOI for you.

### Version 

1.0 for first version. We recommend to follow [semantic versioning](https://semver.org/). Minor changes - version number incremental with 0.1. Major changes - incremental by 1.0.

```
1.0
```


### Related works

Please include DOI of GBIF dataset here. For example:

```yaml
Relation: Is supplement to
Identifier: 10.15468/wm92xr
Scheme: DOI
Resource type: Dataset
```


### Keywords

You may use the same keywords as your dataset.


### Additional notes

Please include funding source/funding agency requirement.


### References

Please include references in Chicago Manual of style 17th edition (author-date) citation format.




