# Mexico broker-network listing records, network A (January–February 2026): sample and aggregates

29,719 sale and rental listing records from the website of a real-estate broker network operating in Mexico, collected January 21 to February 14, 2026, none with a do-not-show signal in the source, in one table with unified columns, INEGI municipality codes and quality flags. This dataset is a free trailer of that table: a 450-row sample, listing counts by state, operation and property type, a coverage map in 0.1° cells, and the data dictionary.

These are listing records of the network, not a list of current offers; closed records are among them.

**Full dataset:** the complete file has 32,440 listing records, including closed ones and the ones that carry a do-not-show signal in the source (those are flagged); CSV and Parquet, with README and data dictionary. Full file: see [noctivel.com/en/datos/](https://noctivel.com/en/datos/?utm_source=github&utm_medium=dataset&utm_campaign=mexico-broker-network-a-listings-sample) or write to contacto@noctivel.com

## What is in this dataset

| File | What it is |
|---|---|
| `sample.csv` | 450 listing records drawn for this copy from a 500-row selection of the 29,719, spread across states. It is not representative of them |
| `aggregates/listings_by_state_and_operation.csv` | Listings per state and operation, counted on the 29,719 records (with INEGI state keys) |
| `aggregates/listings_by_state_and_type.csv` | Listings per state and property type, counted on the 29,719 records (with INEGI state keys) |
| `aggregates/coverage_cells_0_1_degree.csv` | One row per 0.1° cell with 25 listings or more, named by its centre: a size class for all listings, for sale and for rent (classes 1 to 9 start at 25, 50, 100, 250, 500, 1,000, 2,500, 5,000, 10,000 listings; 0 means fewer than 25). Listings offered for both count only in the total. No counts, prices or exact coordinates; listings without usable coordinates are left out |
| `data_dictionary.csv` | Each column: type, meaning and share of the 29,719 records with a value |
| `LICENSE.txt`, `CHANGELOG.md`, `manifest.sha256` | Sample license, version history and file checksums |

## Coverage of the 29,719 records

- 29,719 sale and rental listing records, collected January 21 to February 14, 2026.
- Each row is the record of one listing: operation (sale, rent or both), the status the source gave it, property type and sector as published, asking price and currency, state, city, neighborhood, postal code and coordinates as published, the municipality where Noctivel could assign it from the city name, bedrooms, bathrooms, parking spaces, built and land area, age, and the publication, last-modification and expiry dates the source holds.

## What Noctivel adds

- A short common vocabulary for property type.
- State names written as the 32 federal entities and, where the municipality is known, its official (INEGI) code.
- Municipality names and codes: Consejo Nacional de Población (CONAPO), 2020 municipal marginalization index, published on datos.gob.mx under the Creative Commons Attribution 4.0 licence (CC BY 4.0, https://creativecommons.org/licenses/by/4.0/). Only the names and codes were used, unchanged. Matching each record to a municipality is Noctivel's work, not CONAPO's, and CONAPO does not endorse this product.
- Quality flags on prices, areas and rooms that look implausible, kept and flagged rather than corrected.
- Its own row identifier; no contact columns and no free text in this edition.

## Provenance

Listing facts collected January 21, 2026 to February 14, 2026 by Noctivel's own software from the website of a real-estate broker network operating in Mexico. The source took no part in the collection and does not endorse this dataset. The data was collected without an account or login, and without a license or agreement with the source. This edition carries no title, description or contact columns.

Full provenance, including the source's name and how the data was collected, is in the data sheet, available on request at contacto@noctivel.com

## Limits

- Asking prices held in the network's records, not the prices at which properties sold or rented; not a property valuation. On a closed record it is the price that was asked. They are in the listing's currency (MXN or USD) and are not converted.
- It is what the website returned to our software, not the market or the network's list of current offers, with no guarantee of completeness. Coverage by state is very uneven.
- It is not a snapshot of the market on the collection dates: publication dates go back years, and in most rows the expiry date the source holds is earlier than the collection date. The listing_status column says what the source marked at that time; it does not confirm that a listing was still available.
- The source publishes no municipality: it is assigned only where the city name is that of a single municipality, or of a locality that lies within one, and never in Mexico City, where the source gives no borough.
- Values are as published: implausible prices, areas and rooms occur. They are flagged, not corrected; filter on the flag columns before computing averages.
- The exception: in 2 of the 29,719 records the price field held 10 or more digits, which is not a credible price; it was left empty and marked in flag_price_removed.
- One source: listings also published on other sites are not matched or removed.
- A fixed-date file, collected January 21 to February 14, 2026: there are no later deliveries and no price history.
- The sample is not representative: do not use it to estimate proportions or prices.

## License

Noctivel grants you a free, non-exclusive license to download this sample and use it to evaluate the data, including in internal analyses and tests. You may not resell or redistribute these rows, in whole or in part. If you publish results computed from them, cite Noctivel. Noctivel licenses its compilation and the layers it adds, and does not claim any license or agreement with the source. The full file is sold under Noctivel's standard license: https://noctivel.com/en/terminos/ This copy is marked: its rows were drawn for this channel and carry identifiers that differ from those of any other copy. No row was invented or altered.

## Citation

Noctivel (2026). Mexico broker-network listing records, network A: sample and aggregates. Version v2026.12.
