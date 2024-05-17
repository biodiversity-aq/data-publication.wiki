## Principles

There are various dimensions when comes to data quality. Specifically for biodiversity standard Darwin Core, the relevant data quality dimensions are documented in the [TDWG BDQ repository wiki](https://github.com/tdwg/bdq/wiki/TG2-Data-Quality-Dimension). Please also have a look at [Principles of Data Quality](https://doi.org/10.15468/doc.jrgg-a190).


## Quality Assurance

We believe that preventing errors is better than detecting and fixing them. From our experience, many [problems are introduced by spreadsheet program such as Microsoft Excel](https://discourse.gbif.org/t/how-to-avoid-using-a-spreadsheet-when-preparing-gbif-data/3479). 


### Alternative tool for Excel

We recommend to have a look at alternative tool such as [Modern CSV](https://www.moderncsv.com/) for managing your data.

If you really have to use Microsoft Excel, please have a look at [Data Organization in Spreadsheets for Ecologists](https://datacarpentry.org/spreadsheet-ecology-lesson/00-intro.html) for some good practice.


### Empty values

Please distinguish zeros and null in your data as they mean different things. A good null value, is to leave the cell blank. Please see good examples and explanation in [data carpentry](https://datacarpentry.org/spreadsheet-ecology-lesson/02-common-mistakes.html#null).


### Required fields

Both GBIF and OBIS have required fields when come to Darwin Core. Their requirements are listed below:

- marine biodiversity data (OBIS): https://manual.obis.org/darwin_core.html#darwin-core-dwc-terms
- any biodiversity data (GBIF): https://www.gbif.org/data-quality-requirements


## Quality Control

There are various ways to detects errors and amend data. OBIS listed some tools in the [manual](https://manual.obis.org/data_qc.html#data-quality-control) for this purpose. We also recommend the use of [GBIF data validator](https://www.gbif.org/tool/81281/gbif-data-validator) and [OpenRefine](https://openrefine.org/) for data cleaning. [Data Cleaning with OpenRefine for Ecologists](https://datacarpentry.org/OpenRefine-ecology-lesson/) may interest you.


## References

1. Chapman AD (2005) Principles of Data Quality. Global Biodiversity Information Facility. https://doi.org/10.15468/doc.jrgg-a190
2. Peter R. Hoyt, Christie Bahlai, Tracy K. Teal (Eds.), Erin Alison Becker, Aleksandra Pawlik, Peter Hoyt, Francois Michonneau, Christie Bahlai, Toby Reiter, et al. (2019, July 5). datacarpentry/spreadsheet-ecology-lesson: Data Carpentry: Data Organization in Spreadsheets for Ecologists, June 2019 (Version v2019.06.2). Zenodo. http://doi.org/10.5281/zenodo.3269869
3. Deborah Paul and Cam Macdonell (eds): "Data Carpentry: Data Cleaning with OpenRefine Ecology lesson." Version 2017.04.0, April 2017, http://www.datacarpentry.org/OpenRefine-ecology-lesson/
4. The OBIS manual. (n.d.). [online] manual.obis.org. Available at: https://manual.obis.org/ [Accessed 17 May 2024].