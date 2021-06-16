[Simple Multimedia extension](https://rs.gbif.org/extension/gbif/1.0/multimedia.xml) will be used to link images to the core (Occurrence, Sampling Event or Checklist).

# Terms

Term | Status
:--|:--
[type](#type) | Required
[format](#format) | Required
[identifier](#identifier) | Required
[references](#references) | 
[title](#title) | 
[description](#description) | 
[created](#created) | Do not use
[creator](#creator) | Required
[contributor](#contributor) | 
[publisher](#publisher) | 
[audience](#audience) | 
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

## title 

http://purl.org/dc/terms/title


## description 

http://purl.org/dc/terms/description



## created 

http://purl.org/dc/terms/created

## creator

http://purl.org/dc/terms/creator


## contributor 

http://purl.org/dc/terms/contributor


## publisher

http://purl.org/dc/terms/publisher

## audience

http://purl.org/dc/terms/audience

## source

http://purl.org/dc/terms/source

## license

http://purl.org/dc/terms/license

```
https://creativecommons.org/licenses/by/4.0/
```

## rightsHolder

http://purl.org/dc/terms/rightsHolder

## datasetID

http://rs.tdwg.org/dwc/terms/datasetID

