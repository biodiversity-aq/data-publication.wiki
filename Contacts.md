# Terms

Term | Status
:--- | :---
[Resource contacts](#resource-contacts) | Required
[Resource creators](#resource-creators) | Required
[Metadata providers](#metadata-providers) | Required
[Associated parties](#associated-parties) | Do not use
[First name](#first-name) | Required
Last name | Required
[Position](#position) | Do not use
[Organization](#organization) | Required
Address | Do not use
City | Do not use
State/Province | Do not use
Country | Required
Postal code | Do not use
Phone | Do not use
Email | Strongly recommended
Home page | Do not use
[Personnel identifier](#personnel-identifier) | Strongly recommended

# Details

### Resource contacts

> The list of contacts represents the people and organizations that should be contacted to get more information about the resource, that curate the resource or to whom putative problems with the resource or its data should be addressed. 

Resource contacts are the equivalent of corresponding author(s). Keep the number of contacts to a minimum: one or two.

Person overseeing the data publication should be included in the list of resource contacts.


### [Resource creators](https://github.com/biodiversity-aq/data-publication/wiki/Basic-metadata#paragraph-3)

> The list of creators represents the people and organizations who created the resource, in priority order. The list will be used to auto-generate the resource citation (if auto-generation is turned on). 

Resource creators are all the people who contributed significantly to the dataset. This includes the main researcher, collaborators, significant data collectors and the people publishing the dataset. The **order of resource creators matters**, since it translates in the order of the authors in the dataset citation. We generally use:

```
Main researcher (resulting in Main author et al.)
Collaborators in alphabetical order
...
Person overseeing the data publication
```

We recommend that the person overseeing the data publication to be included here.

### [Metadata providers](https://sbclter.msi.ucsb.edu/external/InformationManagement/EML_211_schema/docs/eml-2.1.1/eml-resource.html#metadataProvider)

>  The list of metadata providers represents the people and organizations responsible for producing the resource metadata.

Metadata providers include those who wrote the dataset metadata. In most cases this includes the main researcher and the people who took care of publishing the dataset.

Person overseeing the data publication should be included in this section.

## Associated parties

Leave empty and add involved people as resource creators instead. We recommend to leave this field empty because we want to encourage the data provider/publisher to include people involved including the data manager in the resource creators, hence in the citation.

Important: the person who created the resource in the IPT is automatically added as associated party and **should be removed** manually so this section remains empty.

## First name

The form requires a first name and last name, so do not add non-person contributors (e.g. `all butterfly recorders`). Rather, add a person representing the organization as resource creator and/or mention the organizations in the dataset description.

## Position

Do not use. It is sometimes hard to assign and can change throughout time.

## [Organization](https://sbclter.msi.ucsb.edu/external/InformationManagement/EML_211_schema/docs/eml-2.1.1/eml-party.html#organizationName)

Use the full name of the organization.

## Personnel identifier

Only use [ORCIDs](https://orcid.org/) as personnel identifiers:

```yaml
Personnel directory: http://orcid.org/
Personnel identifier: 0000-0002-8442-8025 # ORCID itself
```