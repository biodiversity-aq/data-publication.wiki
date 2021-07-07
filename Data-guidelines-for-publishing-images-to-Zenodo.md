# Fields

Field | Status
:--|:--
[Communities](#communities) | Required
[Upload type](#upload-type) | Required
[DOI](#doi) | Leave blank
[Publication date](#publication-date) | Required
[Title](#title) | Required
[Authors](#authors) | Required
[Description](#description) | Required
[Version](#version) | Recommended
[Language](#language) | Required
[Keywords](#keywords) | Recommended
[Additional notes](#additional-notes) | Recommended
[License](#license) | Required
[Related/alternate identifiers](#relatedalternate-identifiers) | Required
[Contributors](#contributors) | Required
[References](#references) | Share if available


## Upload

All images need to be uploaded to root, otherwise it cannot be hot-linked. See example: https://zenodo.org/record/4942307

It is best to avoid having whitespace and special characters for the file names as they will be used to form the urls for the hotlink. Use `-` (hyphen) or `_` (underscore) for delimiter instead.

See example: https://zenodo.org/record/4942307/files/st10_ikmt_a1.jpg



## Communities

- SCAR Scientific Committee on Antarctic Research
- SCAR Antarctic Biodiversity Portal

## Upload type

For specimen/still images:

```yaml
Upload type: Image
Image type: Photo
```

For video/audio, moving images:

```
Video/Audio
```

## DOI

Let Zenodo registers a new DOI for you.

## Publication date

ISO 8601 format (YYYY-MM-DD) date of the first publication. e.g.

```
2021-06-14
```

## Title

Follow the format of:

```
[Title of dataset] - images
```

## Authors 

[Resource creators](https://github.com/biodiversity-aq/data-publication/wiki/Contacts#resource-creators) of dataset on EML.

Field | Recommendation
:--|:--
Name | Use the format recommended by Zenodo: `[family name], [given name]`
Affiliation | Use the full name
ORCID | Provide whenever possible

## Description

3 paragraphs of description.

Paragraph 1 contains brief description of the content of upload.

> This upload contains photographs of [main taxonomic groups] taken by [photographers name] at [place/expedition code] from [start date] to [end date].

Paragraph 2 indicates the dataset associated with this upload.

> The full dataset is available at [IPT url]. 

Paragraph 3 is a standard paragraph across all datasets about data policy.

> The photographs of this upload are published under the license CC BY 4.0. We would appreciate it if you follow the SCAR data policy (https://www.scar.org/excom-meetings/xxxi-scar-delegates-2010-buenos-aires-argentina/4563-scar-xxxi-ip04b-scar-data-policy/file/) when using the data. If you have any questions regarding this dataset, don't hesitate to contact us via the contact information provided in the metadata or via data-biodiversity-aq@naturalsciences.be.

## Version 

1.0 for first version. Minor changes - version number incremental with 0.1. Major changes - incremental by 1.0.

```
1.0
```

## Language

```
English
```

## Keywords

Use same keywords as dataset in IPT.

## Additional notes

Include funding source/funding agency requirement.

## License

```yaml
Access right: Open Access
License: Creative Commons Attribution 4.0 International
```

## Related/alternate identifiers

```yaml
IPT dataset url
is supplemented by this upload
Dataset
```

## Contributors

We recommend to include data collectors and data managers.

## References

Include references in Chicago Manual of style 17th edition (author-date) citation format.

Same as bibliographic citations in IPT.


