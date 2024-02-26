| Term                                          | Status                  | Remarks |
|-----------------------------------------------|-------------------------|---------|
| [decimalLongitude](http://rs.tdwg.org/dwc/terms/decimalLongitude) | Required |  |
| [decimalLatitude](http://rs.tdwg.org/dwc/terms/decimalLatitude)   | Required | If the original recorded value is not in decimal degrees, please keep the original recorded value in verbatimLatitude or verbatimCoordinates with corresponding SRS in verbatimSRS. If the geometry is a polygon or a line, decimalLongitude and decimalLatitude should be the centroid. Please consult [OBIS manual](https://manual.obis.org/darwin_core.html#location). |
| [footprintWKT](http://rs.tdwg.org/dwc/terms/footprintWKT)         | Share if applicable | If the geometry is a polygon, the well-known text needs to be closed with the first coordinate in clockwise order. You can visualise the WKT at [wktmap.com](https://wktmap.com/). |
| [footprintSRS](http://rs.tdwg.org/dwc/terms/footprintSRS)         | Share if applicable |         |
| [coordinateUncertaintyInMeters](http://rs.tdwg.org/dwc/terms/coordinateUncertaintyInMeters) | Required |         |
| [geodeticDatum](http://rs.tdwg.org/dwc/terms/geodeticDatum)       | Required |         |
| [locality](http://rs.tdwg.org/dwc/terms/locality)                 | Share if available | We recommend to use SCAR Gazetteer to obtain the locality whenever possible: [SCAR Gazetteer](https://data.aad.gov.au/aadc/gaz/scar/) Please keep the original provided locality in verbatimLocality. |
| [country](http://rs.tdwg.org/dwc/terms/country)                   | Recommended |         |
| [countryCode](http://rs.tdwg.org/dwc/terms/countryCode)           | Strongly recommended |         |
| [minimumDepthInMeters](http://rs.tdwg.org/dwc/terms/minimumDepthInMeters) | Recommended | Please provide the measured value in meters. If original recorded value is not in meters, please keep the original value in verbatimDepth. |
| [maximumDepthInMeters](http://rs.tdwg.org/dwc/terms/maximumDepthInMeters) | Recommended | Please provide the measured value in meters. If original recorded value is not in meters, please keep the original value in verbatimDepth. |
| [verbatimLongitude](http://rs.tdwg.org/dwc/terms/verbatimLongitude) | Share if available |         |
| [verbatimLatitude](http://rs.tdwg.org/dwc/terms/verbatimLatitude) | Share if available |         |
| [verbatimCoordinates](http://rs.tdwg.org/dwc/terms/verbatimCoordinates) | Share if available |         |
| [verbatimSRS](http://rs.tdwg.org/dwc/terms/verbatimSRS)           | Share if available |         |
| [verbatimLocality](http://rs.tdwg.org/dwc/terms/verbatimLocality) | Share if available |         |
| [verbatimDepth](http://rs.tdwg.org/dwc/terms/verbatimDepth)       | Share if available |         |


### Recorded coordinates are not in decimal degrees.

If the original recorded value is not in decimal degrees, please keep the original recorded value in verbatimLongitude, verbatimLatitude or verbatimCoordinates with corresponding SRS in verbatimSRS. Please convert the coordinates into decimal degrees and fill in the value for decimalLongitude and decimalLatitude. 

### dwc:Location is not a point

If the geometry is a polygon or a line, decimalLongitude and decimalLatitude should be the centroid. Please consult [OBIS manual](https://manual.obis.org/darwin_core.html#location) and [Georeferencing Best Practices](https://docs.gbif.org/georeferencing-best-practices/1.0/en/#extent-of-a-location)

