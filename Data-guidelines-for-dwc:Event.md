| Term                                                              | Status                         
|-------------------------------------------------------------------|--------------------------------
| [eventID](#eventID)                   | Required if using Event Core
| [eventDate](#eventDate)               | Required                       
| [year](#year)                         | Strongly recommended           
| [samplingProtocol](#samplingProtocol) | Strongly recommended
| [samplingEffort](#samplingEffort)     | Strongly recommended             
| [eventType](#eventType)               | Strongly recommended    
| [eventTime](#eventTime)               | Share if available   
| [fieldNumber](#fieldNumber)           | Share if available             

### [eventID](http://rs.tdwg.org/dwc/terms/eventID) 

Should be globally unique and ideally stable. You can use an [online UUID generator](https://www.uuidgenerator.net/version4) for this.

We recommend using the wikidata ID as `eventID` for the highest hierarchy if it is an expedition.

Example:

> http://www.wikidata.org/entity/Q113302355

An example of how you can use the Wikidata QID as eventID in the highest hierarchy of event: https://www.gbif.org/dataset/7a184e2e-1307-4473-afeb-6355a01b89d6/parentevent/http:~2F~2Fwww.wikidata.org~2Fentity~2FQ113302355

### [eventDate](http://rs.tdwg.org/dwc/terms/eventDate)

[ISO 8601 durations](https://en.wikipedia.org/wiki/ISO_8601#Durations) should not be used. How [GBIF](https://www.gbif.org/) interprets temporal information is documented in the [technical documentation](https://techdocs.gbif.org/en/data-processing/temporal-interpretation). Guidance from OBIS is specified in the [manual](https://manual.obis.org/common_formatissues.html#temporal-dates-and-times).

### [year](http://rs.tdwg.org/dwc/terms/year)  

Please make sure that the value for this field is consistent with the year from `eventDate`.

### [eventTime](http://rs.tdwg.org/dwc/terms/eventTime)

Should `eventTime` extend past midnight, opt for `eventDate` and keep `eventTime` empty. Example:

> 2024-02-01T23:58:00Z/2024-02-02T00:05:00Z

### [samplingProtocol](http://rs.tdwg.org/dwc/terms/samplingProtocol)

We encourage you to specify the sampling protocol used together with the DOI of your protocol/cruise report. For example:

> Beam trawl  | Nansen Legacy Sampling Protocols Version 10 (https://doi.org/10.7557/nlrs.6684) 

Please note that OBIS encourages the [use of eMoF to also document sampling instruments and sensors](https://manual.obis.org/vocabulary.html#map-emof-measurement-identifiers-to-preferred-bodc-vocabulary). 

### [samplingEffort](http://rs.tdwg.org/dwc/terms/samplingEffort)

Currently there is no controlled vocabulary exists for this term yet, but this term gives data user an idea of effort expanded during the sampling event.

### [eventType](http://rs.tdwg.org/dwc/terms/eventType)

Currently there is no controlled vocabulary exists for this term yet. We recommend to use these concepts for now: https://registry.gbif-uat.org/vocabulary/EventType/concepts

### [fieldNumber](http://rs.tdwg.org/dwc/terms/fieldNumber)

We encourage to specify station number using this field.
