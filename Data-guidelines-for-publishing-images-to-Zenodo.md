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
[Version](#version) | 
[Language](#language) | Required
[Keywords](#keywords) | 
[Additional notes](#additional-notes) | 
[License](#license) | Required
[Contributors](#contributors) | Required
[References](#references) | Share if available


## Upload

All images need to be uploaded to root, otherwise it cannot be hot-linked. See example: https://zenodo.org/record/4288311/

## Communities

- SCAR Scientific Committee on Antarctic Research
- SCAR Antarctic Biodiversity Portal

## Upload type

For specimen images:

```yaml
Upload type: Image
Image type: Photo
```

## DOI

Let Zenodo registers a new DOI for you.

## Publication date

ISO 8601 date of the first publication. e.g.

```
2021-06-14
```

## Title

Follow the format of:

```
[Title of dataset on EML] - images
```

## Authors 

[Resource creators](https://github.com/biodiversity-aq/data-publication/wiki/Contacts#resource-creators) of dataset on EML.

Field | Recommendation
:--|:--
Name | Use the format recommended by Zenodo: `[family name], [given name]`
Affiliation | Use the full name
ORCID | Provide whenever possible

## Description

> This upload contains photographs of [main taxonomic groups] taken by [photographers name] at [place/expedition code] from [start date] to [end date].

> The full dataset is available at [IPT url]. 

> The photographs of this upload are published under the license CC BY 4.0. We would appreciate it if you follow the SCAR data policy (https://www.scar.org/excom-meetings/xxxi-scar-delegates-2010-buenos-aires-argentina/4563-scar-xxxi-ip04b-scar-data-policy/file/) when using the data. If you have any questions regarding this dataset, don't hesitate to contact us via the contact information provided in the metadata or via data-biodiversity-aq@naturalsciences.be.

## Version 


## Language

```
English
```

## Keywords

## Additional notes

## License

```yaml
Access right: Open Access
License: Creative Commons Attribution 4.0 International
```

## Contributors

Include data collector and data manager.

## References

Include references in Chicago Manual of style 17th edition (author-date) citation format.