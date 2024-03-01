| Darwin Core class | Term | Status |
|-------------------|------|--------|
| Taxon | [scientificName](http://rs.tdwg.org/dwc/terms/scientificName) | Required |
| Taxon | [scientificNameID](http://rs.tdwg.org/dwc/terms/scientificNameID) | Required |
| Taxon | [scientificNameAuthorship](http://rs.tdwg.org/dwc/terms/scientificNameAuthorship) | Strongly recommended |
| Taxon | [taxonRank](http://rs.tdwg.org/dwc/terms/taxonRank) | Strongly recommended |
| Taxon | [kingdom](http://rs.tdwg.org/dwc/terms/kingdom) | Strongly recommended |
| Identification | [dateIdentified](http://rs.tdwg.org/dwc/terms/dateIdentified) | Strongly recommended |
| Identification | [identifiedBy](http://rs.tdwg.org/dwc/terms/identifiedBy) | Strongly recommended |
| Identification | [identifiedByID](http://rs.tdwg.org/dwc/terms/identifiedByID) | Strongly recommended |
| Identification | [identificationReferences](http://rs.tdwg.org/dwc/terms/identificationReferences) | Strongly recommended |
| Identification | [verbatimIdentification](http://rs.tdwg.org/dwc/terms/verbatimIdentification) | Share if applicable |
| Identification | [identificationQualifier](http://rs.tdwg.org/dwc/terms/identificationQualifier) | Share if applicable |

### Expressing determiner's doubts in taxonomic identification

We recommend to follow the practices in OBIS manual in documenting determiner's doubts about the taxonomic identification: https://manual.obis.org/common_qc.html#low-confidence-taxonomic-identification

### Identifiers for `scientificNameID`

We advise utilizing the [World Register of Marine Species (WoRMS)](https://www.marinespecies.org/) Life Science Identifier (LSID) for the `scientificNameID`. For a detailed guide on matching the `scientificName` with WoRMS and other registers, refer to the OBIS manual's taxon matching workflow: [https://manual.obis.org/name_matching.html#taxon-matching-workflow](https://manual.obis.org/name_matching.html#taxon-matching-workflow).

### `identifiedBy` and `identifiedByID` are used by Bionomia

The fields `identifiedBy` and `identifiedByID` enable [Bionomia](https://bionomia.net/) to associate natural history specimens with the taxonomists who identified them. Additionally, it is considered best practice to recognize the contributions of taxonomists responsible for these identifications.