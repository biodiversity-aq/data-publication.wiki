## Principles

There are various dimensions when comes to data quality. Specifically for biodiversity standard Darwin Core, the relevant data quality dimensions are documented in the [TDWG BDQ repository wiki](https://github.com/tdwg/bdq/wiki/TG2-Data-Quality-Dimension). Please also have a look at [Principles of Data Quality](https://doi.org/10.15468/doc.jrgg-a190).


## Quality Assurance

We believe that preventing errors is better than detecting and fixing them. From our experience, many [problems are introduced by spreadsheet program such as Microsoft Excel](https://discourse.gbif.org/t/how-to-avoid-using-a-spreadsheet-when-preparing-gbif-data/3479). 


### Alternative tool for Excel

We recommend to have a look at alternative tool such as [Modern CSV](https://www.moderncsv.com/) for managing your data.

If you really have to use Microsoft Excel, please have a look at [Data Organization in Spreadsheets for Ecologists](https://datacarpentry.org/spreadsheet-ecology-lesson/00-intro.html) for some good practice.


### Empty values

Please distinguish zeros and null in your data as they mean different things. A good null value, is to leave the cell blank. Please see good examples and explanation in [data carpentry](https://datacarpentry.org/spreadsheet-ecology-lesson/02-common-mistakes.html#null). Please note that if you are writing the tibble into text file with [tidyverse](https://readr.tidyverse.org/reference/write_delim.html), you may need to indicate the parameter `na = ""` to ensure that NA will not be written as string "NA" in the text file.


### Required fields

Both GBIF and OBIS have required fields when come to Darwin Core. Their requirements are listed below:

- marine biodiversity data (OBIS): https://manual.obis.org/darwin_core.html#darwin-core-dwc-terms
- any biodiversity data (GBIF): https://www.gbif.org/data-quality-requirements


## Quality Control

There are various ways to detects errors and amend data. 

### What to look for?

This [blog post](https://discourse.gbif.org/t/how-i-check-darwin-core-datasets/3833) contains very concise information on what to look for when you check for your own data.

#### Expected fields

Does the dataset have values for required fields?

- occurrenceID
- basisOfRecord
- occurrenceStatus
- eventDate
- scientificName
- scientificNameID
- decimalLatitude
- decimalLongitude

Do the fields populated correctly with:

- controlled vocabularies: e.g. [basisOfRecord](http://rs.tdwg.org/dwc/terms/basisOfRecord) should only be populated with controlled vocabulary.
- correct format: ISO8601 should be used for [eventDate](http://rs.tdwg.org/dwc/terms/eventDate).

#### Characters

- Unusual characters like "?" or [invisible control characters](https://www.datafix.com.au/cookbook/characters3.html)
- Formatting errors like no-break spaces or soft hyphens
- [Multiple versions of the same character](https://www.datafix.com.au/cookbook/characters4.html#)
- [mojibake](https://en.wikipedia.org/wiki/Mojibake)

#### Within-field problems

- [Incrementing fill-down error](https://www.datafix.com.au/BASHing/2021-05-26.html)
- [Missing data](https://discourse.gbif.org/t/the-vexed-question-of-missing-data-in-darwin-core/3374)
- Invalid entries or incorrect formatting
- Missing data where it's expected
- Pseudo-duplicates
- Truncated data or unnecessary spaces or quotes
- Is the value within range? e.g. decimalLatitude should be between -90 and 90

#### Between-field problems

- Consistency between fields: e.g. eventDate is consistent with year, month, day

#### Duplicates

Different types of duplicates are well-explained in this [blog post](https://discourse.gbif.org/t/duplicate-occurrence-records/3735).

#### Correctness of data

Is there any missing negative sign? Did you add negative sign to decimalLatitude, decimalLongitude correctly? Is your data recorded in correct unit? 

We recommend a simple visual check by plotting the coordinates of your data with [Quantarctica](https://www.npolar.no/quantarctica/) to check if the location of your data are accurately recorded. Please bear in mind that [coordinateUncertaintyInMeters](http://rs.tdwg.org/dwc/terms/coordinateUncertaintyInMeters) should be taken into account when interpreting the data.

### Integrity problems

Are your tables correctly linked with the IDs? Do you have extension record with missing core record?

### Tools 

OBIS listed some tools in the [manual](https://manual.obis.org/data_qc.html#data-quality-control) for this purpose. We also recommend the use of [GBIF data validator](https://www.gbif.org/tool/81281/gbif-data-validator) and [OpenRefine](https://openrefine.org/) for data cleaning. [Data Cleaning with OpenRefine for Ecologists](https://datacarpentry.org/OpenRefine-ecology-lesson/) may interest you. 



## References

1. Chapman AD (2005) Principles of Data Quality. Global Biodiversity Information Facility. https://doi.org/10.15468/doc.jrgg-a190
2. Peter R. Hoyt, Christie Bahlai, Tracy K. Teal (Eds.), Erin Alison Becker, Aleksandra Pawlik, Peter Hoyt, Francois Michonneau, Christie Bahlai, Toby Reiter, et al. (2019, July 5). datacarpentry/spreadsheet-ecology-lesson: Data Carpentry: Data Organization in Spreadsheets for Ecologists, June 2019 (Version v2019.06.2). Zenodo. http://doi.org/10.5281/zenodo.3269869
3. Deborah Paul and Cam Macdonell (eds): "Data Carpentry: Data Cleaning with OpenRefine Ecology lesson." Version 2017.04.0, April 2017, http://www.datacarpentry.org/OpenRefine-ecology-lesson/
4. The OBIS manual. (n.d.). [online] manual.obis.org. Available at: https://manual.obis.org/ [Accessed 17 May 2024].
5. Mesibov, R. (n.d.). A Data Cleaner’s Cookbook. https://www.datafix.com.au/cookbook/ 