| Term                                                                | Status                             | 
|---------------------------------------------------------------------|------------------------------------|
| [occurrenceID](http://rs.tdwg.org/dwc/terms/occurrenceID)           | Required                           |
| [occurrenceStatus](http://rs.tdwg.org/dwc/terms/occurrenceStatus)   | Required                           |
| [recordedBy](http://rs.tdwg.org/dwc/terms/recordedBy)               | Strongly recommended               |
| [recordedByID](http://rs.tdwg.org/dwc/terms/recordedByID)           | Strongly recommended               |
| [individualCount](http://rs.tdwg.org/dwc/terms/individualCount)     | Share if available, add to eMoF whenever possible |
| [associatedReferences](http://rs.tdwg.org/dwc/terms/associatedReferences) | Share if available               |
| [organismQuantity](http://rs.tdwg.org/dwc/terms/organismQuantity)   | Share if applicable, add to eMoF whenever possible |
| [organismQuantityType](http://rs.tdwg.org/dwc/terms/organismQuantityType) | Share if applicable, add to eMoF whenever possible |
| [sex](http://rs.tdwg.org/dwc/terms/sex)                             | Share if applicable, add to eMoF whenever possible |
| [lifeStage](http://rs.tdwg.org/dwc/terms/lifeStage)                 | Share if applicable, add to eMoF whenever possible |
| [occurrenceRemarks](http://rs.tdwg.org/dwc/terms/occurrenceRemarks) | Share if applicable                |


## Details

### occurrenceID

Should be globally unique and ideally **stable**. You can use an [online UUID generator](https://www.uuidgenerator.net/version4) for this. 

### occurrenceStatus

Please only use the controlled vocabulary: http://rs.gbif.org/vocabulary/gbif/occurrence_status/

### associatedReferences

If the record is based on literature or online search for occurrences, the references should be placed here.

### organismQuantity

We recommend to also add the measurements to [extended Measurement or Fact (eMoF)](https://rs.gbif.org/extension/obis/extended_measurement_or_fact_2023-08-28.xml) extension. Guidelines to do this is available in [OBIS manual](https://manual.obis.org/vocabulary.html#map-emof-measurement-identifiers-to-preferred-bodc-vocabulary).

Please ensure that the value here is consistent with `occurrenceStatus`. The value for `organismQuantity` should not be >0 is `occurrenceStatus` has the value "absent".

occurrenceStatus | organismQuantity
---|---
absent | 0
present | 1


### organismQuantityType

We recommend to also add the measurements to [extended Measurement or Fact (eMoF)](https://rs.gbif.org/extension/obis/extended_measurement_or_fact_2023-08-28.xml) extension. Guidelines to do this is available in [OBIS manual](https://manual.obis.org/vocabulary.html#map-emof-measurement-identifiers-to-preferred-bodc-vocabulary).

### recordedBy

Populating this field and `recordedByID` allows people to be recognised for their work. This field is used by [Bionomia](https://bionomia.net/) We recommended to use it in the following format, separate the values in a list with space vertical bar space (` | `).

```
[first name] [last name] | [first name] [last name]
```

e.g.

```
Anton Van de Putte | Yi-Ming Gan
```

### recordedByID

Populating this field and recordedBy allows people to be recognised for their work. This field is used by [Bionomia](https://bionomia.net/). We recommend to use only ORCID or Wikidata QID for this.

e.g.

```
https://orcid.org/0000-0001-6215-3617 | https://orcid.org/0000-0001-7087-2646
```

### individualCount

Please ensure that the value here is consistent with `occurrenceStatus`. The value for `individualCount` should not be >0 is `occurrenceStatus` has the value "absent".

occurrenceStatus | individualCount
---|---
absent | 0
present | 1

### sex

Recommend to use controlled vocabulary: [BODC S10](https://www.bodc.ac.uk/resources/vocabularies/vocabulary_search/S10/)

We recommend to also add the measurements to [extended Measurement or Fact (eMoF)](https://rs.gbif.org/extension/obis/extended_measurement_or_fact_2023-08-28.xml) extension whenever possible. Guidelines to do this is available in [OBIS manual](https://manual.obis.org/vocabulary.html#guidelines-to-populate-measurementvalueid).

### lifeStage

Recommend to use controlled vocabulary: [GBIF LifeStage](https://registry.gbif.org/vocabulary/LifeStage/concepts) or [BODC S11](https://www.bodc.ac.uk/resources/vocabularies/vocabulary_search/S11/)

We recommend to also add the measurements to [extended Measurement or Fact (eMoF)](https://rs.gbif.org/extension/obis/extended_measurement_or_fact_2023-08-28.xml) extension whenever possible. Guidelines to do this is available in [OBIS manual](https://manual.obis.org/vocabulary.html#guidelines-to-populate-measurementvalueid).


