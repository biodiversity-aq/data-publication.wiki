| Term                                                              | Status                         | Remarks |
|-------------------------------------------------------------------|--------------------------------|---------|
| [eventID](#eventID)                   | Required/Strongly recommended  | Required if use Sampling Event core. |
| [eventDate](#eventDate)               | Required                       |         |
| [year](#year)                         | Required                       |         |
| [eventTime](#eventTime)               | Share if available             |         |
| [samplingProtocol](#samplingProtocol) | Recommended                    | Refer to a section in cruise report with a DOI whenever possible. |
| [fieldNumber](#fieldNumber)           | Share if available             | Please use this field for station number. |

### [eventID](http://rs.tdwg.org/dwc/terms/eventID) 

Should be globally unique and ideally stable. You can use an [online UUID generator](https://www.uuidgenerator.net/version4) for this.

We recommend using the wikidata ID as `eventID` for the highest hierarchy if it is an expedition.

Example:

> https://www.wikidata.org/entity/Q119843670

### [eventDate](http://rs.tdwg.org/dwc/terms/eventDate)

[ISO 8601 durations](https://en.wikipedia.org/wiki/ISO_8601#Durations) should not be used.

### [year](http://rs.tdwg.org/dwc/terms/year)  

Please make sure that the value for this field is consistent with the year from `eventDate`.

### [eventTime](http://rs.tdwg.org/dwc/terms/eventTime)

If the `eventTime` crosses midnight, please use `eventDate` instead. Example:

> 2024-02-01T23:58:00Z/2024-02-02T00:05:00Z

### [samplingProtocol](http://rs.tdwg.org/dwc/terms/samplingProtocol)

### [fieldNumber](http://rs.tdwg.org/dwc/terms/fieldNumber)

We recommend to use this field for station number. Please consider using the [DEIMS](https://deims.org/) ID whenever possible. Example:

> https://deims.org/a0df48f6-bd2b-42b2-919a-77cb41220440