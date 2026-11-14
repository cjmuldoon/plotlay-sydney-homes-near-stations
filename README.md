# Is new housing in Sydney landing within a 10-minute walk of a station?

Greater Sydney, July 2016 to June 2026: dwellings approved each financial year, and how many were within a 10-minute walk of a train, metro or light rail station that was open that year. Made with [Plotlay](https://www.getplotlay.com): the showcase page is [getplotlay.com/showcase/sydney-homes-near-stations](https://www.getplotlay.com/showcase/sydney-homes-near-stations/) and the project opens in the app at [app.plotlay.io/?example=sydney-homes-near-stations](https://app.plotlay.io/?example=sydney-homes-near-stations).

![Approved dwellings near a station by SA2, July 2025 to June 2026](visuals/m2026_16x9.png)

## What it shows

- **399,301 dwellings** were approved in Greater Sydney over the ten financial years.
- An estimated **17.0% to 22.5%** of them were within a 10-minute walk of a station: about one in six to one in four, depending on how each SA2's approvals are shared out (below).
- **20.1%** of the homes counted in the 2021 Census are within a 10-minute walk of a station open in 2025-26 (17.9% of a station open before 2016).
- The share did not climb over the decade: 18.5% in the three years to June 2019 and 17.4% in the three to June 2026 (shared by existing homes). Approvals fell from 57,215 in 2016-17 to 27,327 in 2023-24.

| Financial year | Approved | Near a station (est.) | Share, by existing homes | Share, by homes added 2016 to 2021 | Approvals in SA2s the walk splits |
|---|---|---|---|---|---|
| FY2016-17 | 57,215 | 12,037 | 21.0% | 27.7% | 61.8% |
| FY2017-18 | 55,483 | 10,396 | 18.7% | 24.3% | 60.3% |
| FY2018-19 | 41,525 | 6,094 | 14.7% | 19.9% | 54.9% |
| FY2019-20 | 33,913 | 6,042 | 17.8% | 23.1% | 64.7% |
| FY2020-21 | 41,972 | 6,862 | 16.3% | 23.1% | 62.9% |
| FY2021-22 | 37,189 | 4,201 | 11.3% | 15.1% | 57.0% |
| FY2022-23 | 35,717 | 5,400 | 15.1% | 20.8% | 61.9% |
| FY2023-24 | 27,327 | 4,555 | 16.7% | 22.3% | 58.3% |
| FY2024-25 | 33,560 | 6,773 | 20.2% | 25.6% | 67.1% |
| FY2025-26 | 35,400 | 5,474 | 15.5% | 20.1% | 61.6% |

## Method

1. **Approvals**: dwelling units approved, all new and conversion work, total residential, all sectors, by SA2 and month, from the ABS Data API (Building Approvals by SA2, two series: July 2016 to June 2021 and July 2021 on; both keyed by ASGS 2021 SA2 codes), added up by financial year, for the 373 SA2s of Greater Sydney (the ABS Greater Capital City area, which takes in the Central Coast and the Blue Mountains).
2. **Stations**: the 279 train (203), metro (25) and light rail (51) stations of Transport for NSW's Location Facilities file within Greater Sydney. A station counts from the financial year it was open by 1 January: Metro North West stations from 2019-20, the CBD and South East light rail from 2019-20, Metro City and Southwest's new stations and the Parramatta light rail from 2024-25. The opening dates are public record; the file has none.
3. **The walk**: 10 minutes at 4.8 km/h, 800 m, along OpenStreetMap's walkable ways (Geofabrik's Australia extract of 14 November 2026), from each station's position, with Plotlay's own walking catchment engine. A mesh block is within the walk when the point inside it joins the network within 120 m and the walk to it, the join included, is 800 m or less.
4. **Sharing approvals out**: approvals are published by SA2, not by address. Each SA2's approvals in a year count as near a station in proportion to the share of its 2021 Census dwellings in mesh blocks within the walk of a station open that year. Three other weightings give the range: residents (2021), residential mesh blocks, and the homes added in each mesh block between the 2016 and 2021 Censuses. The lowest and highest of the four are in `data/tables/fy.csv`.

## Read it carefully

- **An estimate.** In a typical year about 61% of approvals are in SA2s the walk cuts through, where the share is a guess from where homes already are. New apartments cluster near stations more than existing homes do, so sharing by existing homes probably undercounts them; sharing by homes added 2016 to 2021 gives the higher figure. Approvals by address are not published, so this analysis cannot say which is closer.
- **Approved is not built.** Some approved dwellings are never built, and others take years.
- **The walk is modelled** on OpenStreetMap's paths as mapped in November 2026, from the station's position (not each entrance), with no allowance for steps, crossings or waits.
- **Stations only.** Buses, including frequent ones, are not counted.
- **Census dwellings** are counted at the 2021 Census; places that grew a lot after it are weighted by what was there then.

## In this repository

- `data/tables/`: `approvals_sa2_fy.csv` (approvals by SA2 and year), `stations.csv`, `mb_reach.csv` (which mesh blocks each station's walk reaches, and how far), `sa2_fy.csv` (each SA2 and year: approvals, the share in the walk two ways, approvals near), `fy.csv` (each year with the range).
- `data/geometry/`: the SA2s as exported from Plotlay (GeoJSON, TopoJSON, CSV with WKT), the stations, and each station's 10-minute walk (`walks.geojson`, derived from OpenStreetMap: ODbL).
- `python/sydney_homes_near_stations.ipynb`: a narrated notebook that recomputes every number here from `data/`.
- `powerbi/`: a Power BI Project (`.pbip`); see `powerbi/OPEN-ME.md`.
- `visuals/`: the charts and map pictures, made in Plotlay.

## Sources and licences

- Australian Bureau of Statistics, [Building Approvals by SA2](https://www.abs.gov.au/statistics/industry/building-and-construction/building-approvals-australia) (Data API dataflows BA_SA2 and BA_SA2_2016-21), CC BY 4.0. Source: ABS.
- Australian Bureau of Statistics, 2021 and 2016 Census Mesh Block Counts, the ASGS Edition 3 mesh blocks and SA2s, and the mesh block correspondence 2016 to 2021, CC BY 4.0.
- Transport for NSW, [Public Transport: Location Facilities and Operators](https://opendata.transport.nsw.gov.au/dataset/public-transport-location-facilities-and-operators), CC BY 4.0.
- © OpenStreetMap contributors, [ODbL 1.0](https://opendatacommons.org/licenses/odbl/), via Geofabrik. The walks (`walks.geojson`) and `mb_reach.csv` are derived from OpenStreetMap and are shared under the ODbL.

Our other tables, the SA2 and station shapes and the visuals are CC BY 4.0 ([LICENSE-DATA](LICENSE-DATA)); the code is MIT ([LICENSE](LICENSE)). Details in [NOTICE](NOTICE). Independent work using open data, not endorsed by the ABS or Transport for NSW.
