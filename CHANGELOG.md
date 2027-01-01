# Changelog: Past Customs Open Data

## [v2027.4.2] - 2027-01-01

Patch release v2027.4.2 of Past Customs Open Data (January 1, 2027), with 70 CC BY 4.0 datasets across 113 countries.

- State Department advisory levels are joined by the ISO 3166-1 alpha-3 code in the official advisory link, not the FIPS destination code. Wrong advisory URLs and missing advisory URLs were corrected from the official feed. Monaco has no State Department travel advisory in that feed, so its advisory level and URL stay null.
- Advisory levels now match the official feed in [Safety, Crime and Advisory](https://pastcustoms.com/research/safety-crime-and-advisory-2027), [US Consular Footprint](https://pastcustoms.com/research/us-consular-footprint-2027), [Safety and Stability](https://pastcustoms.com/research/safety-and-stability-for-us-expats-2027), and [Civic and Internet Freedom](https://pastcustoms.com/research/civic-and-internet-freedom-2027). Dependent scores and ranks were recomputed. The safety page Level 1 count is 49 / 113, and the live State Department API match is 112 / 113.
- FATCA IGA dates for Antigua and Barbuda, Bahrain, Cambodia, Cape Verde, Dominica, Grenada, Jamaica, Montenegro, Saint Kitts and Nevis, Saint Lucia, Saudi Arabia, Trinidad and Tobago, and Turks and Caicos match the US Treasury in-force dates. Nicaragua is Model 2, agreement in substance, treated as in effect since June 30, 2014.
- The EU basic payment account right is limited to the EU-27 (27/113).
- Standard UTC offsets follow the IANA time zone database, including Canada and Indonesia, and daylight overlap scores and ranks were recomputed.
- SSA international direct deposit is No for Armenia, Namibia, and Oman (110/113).
- OpenFlights joins now include Türkiye and Curaçao. The route source is the June 2014 OpenFlights snapshot.
- Treaty age is counted from the entry-into-force year and is null when the treaty is not active, including Hungary after termination on January 1, 2024.
- Hague Apostille dates stored as booleans are now HCCH entry-into-force dates. Thailand is not counted as a member until entry into force on February 28, 2027 (99/113).
- Research hub counts: 51 US tax treaties (54 jurisdictions), 31 totalization agreements (34 jurisdictions), 28 with both (31 jurisdictions), and 27/113 require a rabies titer from the US.
- France visitor and retirement visa floor is EUR 1,501.94 net per month (EUR 18,023.34 net per year), in force since December 1, 2026 (CESEDA L426-20; Service Public F302 and F2300; Décret 2026-1082), about $1,605 at the dataset exchange rate. The previous EUR 1,426.30 figure was the November 2024 net SMIC. The note that labeled it the 2026 figure is corrected. Mexico stays MXN 79,771 / $3,973. France lowest-cost legal residency score is 66.82 and rank is 45; later ranks shift by one.
- The cost calculator still rates 111 of 113 destinations. Monaco and Taiwan remain unrated because the World Bank publishes no household price level for them.
- SHA-256 checksums in [/data/catalog.json](https://pastcustoms.com/data/catalog.json) and [/data/CITATION.cff](https://pastcustoms.com/data/CITATION.cff) are updated to v2027.4.2. The Zenodo version DOI for v2027.4.2 is [10.5281/zenodo.25868600](https://doi.org/10.5281/zenodo.25868600). Concept DOI [10.5281/zenodo.25455775](https://doi.org/10.5281/zenodo.25455775). Previous version DOI [10.5281/zenodo.25616950](https://doi.org/10.5281/zenodo.25616950).

Full changelog: https://pastcustoms.com/research/changelog
