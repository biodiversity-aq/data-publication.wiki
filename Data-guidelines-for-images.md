[Simple Multimedia extension](https://rs.gbif.org/extension/gbif/1.0/multimedia.xml) will be used to link images to the core (Occurrence, Sampling Event or Checklist).

# Terms

Term | Status
:--|:--
[type](#type) | Required
[format](#format) | Required
[identifier](#identifier) | Required
[references](#references) | Required
[title](#title) | 
[description](#description) | 
[created](#created) | Do not use
[creator](#creator) | Required
[contributor](#contributor) | 
[publisher](#publisher) | 
[audience](#audience) | Do not use
[source](#source) | 
[license](#license) | Required 
[rightsHolder](#rightsHolder) | Required
[datasetID](#datasetID) | 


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

> The public URL that identifies and locates the media file directly, not the html page it might be shown on. 

```
https://zenodo.org/record/4288311/files/18N0614_d.JPG
```

## references 

http://purl.org/dc/terms/references

> An html webpage that shows the image or its metadata. This link should be used for html based image viewers like FSI and should be used as a source link wherever the media item is shown. It is recommended to provide this url even if a media file exists as it will be used for linking out. see also http://rs.tdwg.org/dwc/terms/index.htm#dcterms:references

```
```

## title 

http://purl.org/dc/terms/title

> The media items title. Strongly recommended as in many cases this will be used as the hyperlink text, and should be used accordingly.


## description 

http://purl.org/dc/terms/description

> A textual description of the content of the media item


## created 

http://purl.org/dc/terms/created

> The date and time this media item was taken

## creator

http://purl.org/dc/terms/creator

> The person that took the image, recorded the video or sound


## contributor 

http://purl.org/dc/terms/contributor

> Any contributor in addition to the creator that helped in recording the media item

## publisher

http://purl.org/dc/terms/publisher

> An entity responsible for making the image available.

```
Zenodo
```

## audience

http://purl.org/dc/terms/audience

> A class or description for whom the image is intended or useful

Do not use

## source

http://purl.org/dc/terms/source

> If the media item was derived or taken from another source this is the reference to that resource. For example a book from which an image was scanned or the original provider of a photo/graphic, such as photography agencies.


## license

http://purl.org/dc/terms/license

> License for this media object.

```
https://creativecommons.org/licenses/by/4.0/
```

## rightsHolder

http://purl.org/dc/terms/rightsHolder

> A person or organization owning or managing rights over the media item.

```
Royal Belgian Institute of Natural Sciences
```

## datasetID

http://rs.tdwg.org/dwc/terms/datasetID

> An identifier for a subset of data. see also http://rs.tdwg.org/dwc/terms/index.htm#datasetID

