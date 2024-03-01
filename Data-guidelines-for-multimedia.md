You can follow the recommendations of OBIS [here](https://manual.obis.org/other_data_types.html#other-data-types).

[Simple Multimedia extension](https://rs.gbif.org/extension/gbif/1.0/multimedia.xml) is useful to link multimedia to the core (Occurrence, Sampling Event or Checklist).

# Terms

Term | Status
:--|:--
[type](#type) | Required
[identifier](#identifier) | Required
[creator](#creator) | Required
[license](#license) | Required 
[rightsHolder](#rightsHolder) | Required
[description](#description) | Strongly recommended
[format](#format) | Share if available
[title](#title) | Share if available
[references](#references) | Share if available
[created](#created) | Share if available
[contributor](#contributor) | Share if available
[source](#source) | Share if applicable
[publisher](#publisher) | Do not use
[audience](#audience) | Do not use
[datasetID](#datasetID) | Do not use

# Details

## type

http://purl.org/dc/terms/type

Please use DCMI Type Vocabulary:

```
StillImage
Sound
MovingImage
```

## format 

http://purl.org/dc/terms/format

Please use [IANA registered media types](https://www.iana.org/assignments/media-types/media-types.xhtml).

e.g.

```
image/jpeg
```

## identifier 

http://purl.org/dc/terms/identifier

> The public URL that identifies and locates the media file directly, not the html page it might be shown on. For this reason, we recommend to avoid white spaces when naming the media file on Zenodo, using "_" and "-" could improve the readability of the file name.

```
https://zenodo.org/record/4288311/files/18N0614_d.JPG
```

## references 

http://purl.org/dc/terms/references

> An html webpage that shows the image or its metadata. This link should be used for html based image viewers like FSI and should be used as a source link wherever the media item is shown. It is recommended to provide this url even if a media file exists as it will be used for linking out. see also http://rs.tdwg.org/dwc/terms/index.htm#dcterms:references

## title 

http://purl.org/dc/terms/title

> The media item's title. Strongly recommended as in many cases this will be used as the hyperlink text, and should be used accordingly.

Can be scientific name of a taxon. Recommended to follow the format:

```
[scientific name of the taxon] photographed in station [station number] during [expedition code] expedition.
```

Example:

```
Charcotia obesa photographed in station [station number] during ANTARXXVII Leg 1 expedition.
```

## description 

http://purl.org/dc/terms/description

> A textual description of the content of the media item

Recommend to follow [recommendation for alt text description for images](https://www.deque.com/blog/great-alt-text-introduction/) so that visually impaired user can understand.

```
A Charcotia obesa in a petri dish with a ruler.
```

## created 

http://purl.org/dc/terms/created

> [ISO 8601 format](https://www.iso.org/iso-8601-date-and-time-format.html) of date (YYYY-MM-DD) or date/time this media item was taken

```
2021-06-10
```

## creator

http://purl.org/dc/terms/creator

> The person that took the image, recorded the video or sound

```
Anton P. Van de Putte, https://orcid.org/0000-0003-1336-5554 | Yi Ming Gan, https://orcid.org/0000-0001-7087-2646
```

## contributor 

http://purl.org/dc/terms/contributor

> Any contributor in addition to the creator that helped in recording the media item. We recommend to also include ORCID to identify the person. Please separate the persons by pipe " | " if there are more than one contributors.

```
Anton P. Van de Putte, https://orcid.org/0000-0003-1336-5554 | Yi Ming Gan, https://orcid.org/0000-0001-7087-2646
```

## publisher

http://purl.org/dc/terms/publisher

> An entity responsible for making the image available.

Do not use. The information is available in the metadata.

## audience

http://purl.org/dc/terms/audience

> A class or description for whom the image is intended or useful

Do not use. 

## source

http://purl.org/dc/terms/source

> If the media item was derived or taken from another source this is the reference to that resource. For example a book from which an image was scanned or the original provider of a photo/graphic, such as photography agencies.


## license

http://purl.org/dc/terms/license

> License for this media object. 

We recommend to apply either CC0 or CC BY 4.0 license for media objects. Please use the url of the license.

```
https://creativecommons.org/publicdomain/zero/1.0/
https://creativecommons.org/licenses/by/4.0/
```

## rightsHolder

http://purl.org/dc/terms/rightsHolder

> A person or organization owning or managing rights over the media item.

Please use an URI whenever possible. We recommend using [ORCID](https://orcid.org/) to identify a person and [ROR](https://ror.org) to identify an organization.

```
https://ror.org/02y22ws83
```

## datasetID

http://rs.tdwg.org/dwc/terms/datasetID

> An identifier for a subset of data. see also http://rs.tdwg.org/dwc/terms/index.htm#datasetID

Do not use