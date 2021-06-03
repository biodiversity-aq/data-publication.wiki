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

The shortname is used to reference the dataset on the IPT or GitHub (it is part of the URL). It should be lowercase, hyphenated and stable. It cannot be changed once the dataset is created. For occurrence datasets the shortname generally starts with the name of the originating database, so datasets of the same origin appear together (`meetnetten-`, `vis-`). The shortname always ends with the dataset type (`-occurrences` or `-checklist`). The use of `-events` has been discontinued, because datasets might change format (Occurrence Core vs Event Core).

```yaml
examples
```

## Title

The title is a human readable name for the dataset, succinctly describing its scope and with capitalization where necessary. 

```yaml
some examples
```

## Publishing organization

Is set by the IPT when registering the dataset and cannot be changed later.

## Type

Is set by the IPT when creating a dataset and cannot be changed later.

```
Occurrence
Sampling event
Checklist
```

## Subtype

A dropdown menu:

```yaml
```

## Metadata language

```
English
```

## Data language

```
English
```

## Update frequency

A dropdown menu:

```
Not planned # For datasets that are no longer updated
As needed   # For datasets with irregular updates
Annually    # Or similar, for ongoing monitoring
```

## Data license

For other publishing organizations, this should be discussed, but note that GBIF only allows [three licenses](https://www.gbif.org/terms) and that `CC BY-NC` does technically not meet the requirements of open data (as it excludes certain use).

```
Creative Commons — Attribution 4.0 International — CC BY 4.0
```

## Description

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

    > ... Forest (INBO) and described (v5.5) in Stienen et al. 2016 (http://doi.org/10.3897/zookeys.555.6173).

- More loose description of context, including geographic, temporal and taxonomic scope.
- Indicate standardization to Darwin Core Archive and describe most relevant fields: `Here it is published as a standardized Darwin Core Archive and includes ...`
- Last sentence with GitHub link: `Issues with the dataset can be reported at z` 

Occurrence dataset [example](occurrence-dataset-link):

> some occurrence dataset example

Checklist dataset [example](checklist-dataset-link):

> some checklist dataset example

### Paragraph 2

Paragraph 2 generally only applies to occurrence datasets, and describes how data are generalized and/or withheld, so users are informed of any significant information loss. [Example]():

> Generalized and/or withheld information: as these are sensitive priority species, location information is generalized to 1, 5 or 10 km Universal Transverse Mercator (UTM) grid cells. Original locations are available upon request.

### Paragraph 3

This paragraph contains a standard phrasing regarding INBO usage norms and how to contact the people involved. It can be copy/pasted verbatim for INBO datasets, but can deviate a bit for other publishing organizations.

> We have released this dataset to the public domain under a Creative Commons Zero waiver. We would appreciate it if you follow the INBO norms for data use (https://www.inbo.be/en/norms-data-use) when using the data. If you have any questions regarding this dataset, don't hesitate to contact us via the contact information provided in the metadata or via opendata@inbo.be.

### Paragraph 4

Paragraph 4 acknowledges the project and/or funding. Examples:

[Example dataset with project](example-dataset-with-project) occurrence dataset:

> For all published xxxx datasets, see https://www.gbif.org/dataset/search?project_id=xxxx

[LifeWatch](https://ipt.inbo.be/resource?r=dieren-exoten-natuurpunt-occurrences) occurrence dataset:
