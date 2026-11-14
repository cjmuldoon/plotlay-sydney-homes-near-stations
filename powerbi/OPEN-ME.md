# Opening the Power BI report

`SydneyHomesNearStations.pbip` is a Power BI Project: the report (`SydneyHomesNearStations.Report`, PBIR format) and the semantic model (`SydneyHomesNearStations.SemanticModel`, TMDL) saved as text, so the repo can show every change. Power BI Desktop opens it like a `.pbix`.

## What you need

- Power BI Desktop for Windows, a recent version (2026). Projects and the PBIR report format are standard in current versions. If Desktop is older than about mid 2025, turn on **File, Options and settings, Options, Preview features, Power BI Project (.pbip) save option** and **Store reports using enhanced metadata format (PBIR)**, then restart Desktop.
- The repo folder on the Windows machine. In Parallels the Mac home folder is usually shared as `\\Mac\Home`.

## Open it

1. In Windows, go to the repo's `powerbi` folder and double-click `SydneyHomesNearStations.pbip`, or in Desktop use **File, Open report, Browse reports** with the file type set to *Power BI project files (\*.pbip)*.
2. The visuals are empty the first time. Select **Refresh** on the Home ribbon.
   - By default the data is read from the repo's public copy on GitHub (`DataFolder` is `https://raw.githubusercontent.com/cjmuldoon/plotlay-sydney-homes-near-stations/main/data/`). If Desktop asks how to connect, choose **Anonymous** and then **Connect**.
   - To read the files from disk instead, go to **Home, Transform data, Edit parameters** and set `DataFolder` to the full path of the repo's `data` folder, **ending with a backslash** (for example `\\Mac\Home\plotlay-sydney-homes-near-stations\data`). Then select **OK** and **Apply changes**.
   - If Desktop warns about privacy levels, choose **Ignore privacy levels** (all the sources are public open data).
3. Check the numbers (below).

If the report was updated while open, close Power BI and reopen the .pbip rather than using Apply external changes.

## Check the numbers after Refresh

After **Refresh**, on **Each year** (as the report opens, all ten years in view):

| Card | Should read |
|---|---|
| Approved, years in view | 399,301 |
| Near a station | 67,834 |
| Share near | 17.0% |
| Share, by homes added | 22.2% (the average of the ten years) |

On **By SA2**, with every year in view, the bar chart starts with Parramatta - North.

## The model

- **Years**: one row per financial year (`data/tables/fy.csv`): approved dwellings, those estimated near a station (shared by existing homes), the share, the share by homes added 2016 to 2021, the lowest and highest of four weightings, and the share of approvals in SA2s the walk splits. Measures: `Approved`, `Near a station`, `Share near`, `Share near, by homes added`.
- **SA2Years**: one row per SA2 and year (`sa2_fy.csv`), related to **SA2** (one row per SA2) by `sa2_code`. Measures: `Approved, SA2`, `Near, SA2`.

## The map

- **Shape Map** (page 2): the SA2s (`data/geometry/sa2s.topojson`) with the council boundaries round them. If it shows the world instead: select it, then **Format visual**, **Visual**, **Map settings**, **Map type: Custom map**, **Add map type**, and choose the file from `..\data\geometry`.

## Save a .pbix too

After the refresh, use **File, Save as** with the type **Power BI file (\*.pbix)** to save `powerbi\SydneyHomesNearStations.pbix`. It includes the data, so it opens without a refresh.

## Publish (only if you choose to)

Use **Home, Publish**. In the Power BI service, set the semantic model's **Data source credentials** for the GitHub address to **Anonymous**. Scheduled refresh then works with no gateway. **Publish to web** makes a public link, so only use it if you mean the report to be public.

## Shot list for the website and the video

| # | Shot | How | Length |
|---|---|---|---|
| 1 | Each year | As it opens | still |
| 2 | By SA2 | As it opens; hover Parramatta | still |

Save page images into `powerbi/Screenshots/`.
