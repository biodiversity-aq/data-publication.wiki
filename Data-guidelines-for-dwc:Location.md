| Term                                          | Status                  
|-----------------------------------------------|-------------------------
| [decimalLongitude](http://rs.tdwg.org/dwc/terms/decimalLongitude) | Required 
| [decimalLatitude](http://rs.tdwg.org/dwc/terms/decimalLatitude)   | Required 
| [coordinateUncertaintyInMeters](http://rs.tdwg.org/dwc/terms/coordinateUncertaintyInMeters) | Required 
| [geodeticDatum](http://rs.tdwg.org/dwc/terms/geodeticDatum)       | Required 
| [locality](http://rs.tdwg.org/dwc/terms/locality)                 | Strongly recommended
| [minimumDepthInMeters](http://rs.tdwg.org/dwc/terms/minimumDepthInMeters) | Strongly recommended 
| [maximumDepthInMeters](http://rs.tdwg.org/dwc/terms/maximumDepthInMeters) | Strongly recommended 
| [countryCode](http://rs.tdwg.org/dwc/terms/countryCode)           | Strongly recommended 
| [country](http://rs.tdwg.org/dwc/terms/country)                   | Share if applicable 
| [footprintWKT](http://rs.tdwg.org/dwc/terms/footprintWKT)         | Share if applicable 
| [footprintSRS](http://rs.tdwg.org/dwc/terms/footprintSRS)         | Share if applicable 
| [verbatimLongitude](http://rs.tdwg.org/dwc/terms/verbatimLongitude) | Share if available 
| [verbatimLatitude](http://rs.tdwg.org/dwc/terms/verbatimLatitude) | Share if available 
| [verbatimCoordinates](http://rs.tdwg.org/dwc/terms/verbatimCoordinates) | Share if available 
| [verbatimSRS](http://rs.tdwg.org/dwc/terms/verbatimSRS)           | Share if available 
| [verbatimLocality](http://rs.tdwg.org/dwc/terms/verbatimLocality) | Share if available 
| [verbatimDepth](http://rs.tdwg.org/dwc/terms/verbatimDepth)       | Share if available 


## Details

### If recorded coordinates are not in decimal degrees.

If the original recorded value is not in decimal degrees, please keep the original recorded value in verbatimLongitude, verbatimLatitude or verbatimCoordinates with corresponding SRS in verbatimSRS. Please convert the coordinates into decimal degrees and fill in the value for decimalLongitude and decimalLatitude. 

Useful tools for coordinate conversion:

- [Canadensys coordinate converter](https://data.canadensys.net/tools/coordinates)
- [OBIS coordinate converter](https://obis.shinyapps.io/coordinates/)

### If dwc:Location is not a point

If the geometry is a polygon or a line, decimalLongitude and decimalLatitude should be the centroid. If the geometry is a polygon, the well-known text needs to be closed with the first coordinate in clockwise order. You can visualise the WKT at [wktmap.com](https://wktmap.com/). Please consult [OBIS manual](https://manual.obis.org/darwin_core.html#location) and [Georeferencing Best Practices](https://docs.gbif.org/georeferencing-best-practices/1.0/en/#extent-of-a-location). 

Useful tools:
- [Georeferencing calculator](https://georeferencing.org/georefcalculator/gc.html)
- [OBIS maptool](https://obis.org/maptool/)
- [obistools](https://github.com/iobis/obistools) can be used to calculate centroid and `coordinateUncertaintyInMeters`.

### [locality](http://rs.tdwg.org/dwc/terms/locality)

We recommend to use SCAR Gazetteer to obtain the locality whenever possible: [SCAR Gazetteer](https://data.aad.gov.au/aadc/gaz/scar/) Please keep the original provided locality in `verbatimLocality`. 

### Recording depth

When entering `minimumDepthInMeters` and `maximumDepthInMeters`, ensure these represent the depth where the sample was collected, not the overall depth of the water column. Input values should be in meters. For values not originally in meters, record the initial measurement in `verbatimDepth`. If the depth does not vary, input identical values for both `minimumDepthInMeters` and `maximumDepthInMeters`.