# Spotify Streaming Analytics — Project Review Report

## 1. Project overview

This project is an Excel-based Spotify streaming analytics dashboard built from a cleaned Spotify dataset. The workbook contains a raw-data sheet, supporting analysis sheets, and an interactive dashboard intended to summarize streaming activity, track popularity, artist performance, album-related listening duration, and year-based exploration.

**Reviewed artifacts**
- Dashboard screenshot supplied with the project.
- `spotify_messy_dataset_.xlsx`, including its raw data and analysis worksheets.

## 2. Workbook structure

The workbook contains seven worksheets:

| Worksheet | Purpose indicated by its contents |
|---|---|
| `Spotify_Raw_Data` | Source table with track, artist, album, release date, genre, popularity, duration, streams, playlist adds, year, and minutes. |
| `Total Album By Singer` | Count of album-name records grouped by singer/artist. |
| `AVG Of PS` | Average popularity score grouped by track name. |
| `Singer And Their PS` | Average popularity score grouped by artist name. |
| `Count OF Minutes By Artist` | Count of populated minutes values grouped by album name (despite the worksheet name). |
| `Total Strams By Track Name` | Sum of streams grouped by track name, as represented in the pivot output. |
| `Dashboard` | Visual summary and interactive filters. |

## 3. Dashboard review

The supplied screenshot shows a dark-themed dashboard with a Spotify-inspired header and four KPI cards:
- Total Streams: **422.80b**
- Total Tracks: **49,752**
- Average Popularity: **56.17**
- Unique Artist: **52**

The dashboard also includes:
- Average popularity by track name (column chart).
- Average popularity by artist (horizontal bar chart).
- Artist and year slicers/filters.
- Album-related minutes/count comparison (horizontal bar chart).
- Number of albums by artist (pie chart).
- Total streams by track name (column chart).

### What works well

- The KPI row gives viewers a quick overview before they explore the charts.
- The chart mix covers track, artist, album, and stream dimensions.
- Artist and year filters make the dashboard more exploratory than a static report.
- The consistent dark background and green accent color create a recognizable Spotify-inspired visual identity.
- The workbook separates the raw data, supporting summaries, and dashboard presentation.

### Presentation improvements

1. Add a short subtitle describing the dataset scope and the meaning of the metrics.
2. Standardize chart titles and terminology (for example, use “Average Track Popularity” and “Streams by Track” consistently).
3. Review axis labels and chart units so viewers can distinguish counts, minutes, popularity scores, and streams.
4. Consider replacing the pie chart if precise comparison among artists is important; a sorted bar chart is often easier to compare.
5. Make sure chart labels remain readable at normal screen size and avoid truncating long artist or album names.
6. Add a visible note showing whether KPI values respond to the artist/year slicers.

## 4. Dataset profile and independently checked figures

The raw worksheet has 12 named columns and **49,751 populated data rows**. The worksheet range extends to row 49,753, but the final row in the stored range is blank.

| Measure | Result from the supplied raw worksheet |
|---|---:|
| Populated records | 49,751 |
| Distinct Track Id values | 48,379 |
| Distinct track-name values | 1,081 |
| Distinct artist-name values (exact text) | 114 |
| Distinct album-name values | 16 |
| Distinct genre values | 19 |
| Sum of `total_streams` | 433,012,932,983 (about 433.01 billion) |
| Mean `popularity_score` | 56.17 |
| Median `popularity_score` | 54 |
| Mean duration using `Mintues` | About 4.15 minutes |
| Missing `Year` values | 10,970 (about 22.05%) |
| Repeated Track Id occurrences beyond the first | 1,372 |

These figures were calculated from the uploaded raw worksheet, not copied from the dashboard KPI cards. They may differ from the dashboard if pivot tables, slicers, filters, or cleaning steps use a different subset or definition.

## 5. Findings and data-quality checks

### 5.1 Dashboard KPI reconciliation

The screenshot shows 422.80 billion streams, 49,752 tracks, average popularity 56.17, and 52 unique artists. The raw worksheet independently yields about 433.01 billion streams, 49,751 populated records, average popularity 56.17, and 114 distinct artist-name strings.

The average popularity KPI agrees after rounding. The other figures do not directly reconcile. Before publishing the dashboard, document the filter state and definitions used by each KPI. In particular:
- Clarify whether “Total Tracks” means rows, unique Track Ids, or unique track names.
- Clarify whether “Unique Artist” is calculated after filtering or after artist-name normalization.
- Check whether the stream KPI is affected by slicers, excluded records, or a different aggregation range.

### 5.2 Duplicate identifiers

There are 48,379 distinct Track Id values across 49,751 populated rows, with 1,372 repeated occurrences beyond the first. Repeated IDs are not automatically errors: they could represent repeated observations or duplicate records. Inspect them and decide whether the analysis should count rows, unique IDs, or aggregate repeated observations.

### 5.3 Missing year values

The `Year` column is blank for 10,970 records (about 22.05%). This can affect year slicers and year-based comparisons. The raw `release_date` field also contains mixed-looking representations (numeric Excel date serials and date text in the inspected sample). Standardize the release-date field, derive year consistently, and explicitly label records whose year cannot be determined.

### 5.4 Artist-name consistency

The supporting artist-popularity summary contains visually similar variants such as `A.R. RAHMAN` and `A.R. Rahman`, and artist labels with trailing spaces. Since the raw count of 114 is based on exact text, whitespace and capitalization differences can inflate the apparent artist count. Apply a trim-and-case normalization step and, where necessary, a reviewed artist mapping table before calculating unique artists.

### 5.5 Metric naming and aggregation

The worksheet `Count OF Minutes By Artist` groups by album name and counts `Mintues` values. A count is not a total duration. If the intended question is listening time by album, use **Sum of Minutes**; if it is average track duration by album, use **Average of Minutes**. Rename the worksheet and chart to match the actual aggregation.

The `AVG Of PS` worksheet reports an overall average of about 78.97 for the displayed track-name pivot output, while the artist popularity summary reports about 58.08 for its displayed output. These are pivot summaries with their own grouping/filter context and should not be confused with the raw-data overall mean of 56.17.

### 5.6 Spelling and field naming

Consider correcting presentation labels and field names in a cleaned reporting layer:
- `Mintues` → `Minutes`
- `Total Strams By Track Name` → `Total Streams by Track Name`
- `Count OF Minutes By Artist` → a name that reflects the actual grouping by album and count aggregation.

Keep the original source column names if changing them would break existing pivot tables; a separate clean reporting table can provide corrected names.

## 6. Recommendations and next steps

**Priority 1 — Reconcile definitions**
- Define each KPI precisely and record whether slicers affect it.
- Reconcile the dashboard stream total and artist count against the raw-data calculation.
- Decide whether track counts use rows, IDs, or distinct track names.

**Priority 2 — Improve data preparation**
- Standardize date formats and derive year from a validated date field.
- Handle missing years explicitly.
- Trim artist names and standardize casing; use a manual mapping for known aliases.
- Investigate repeated Track Id values before deduplication.
- Validate numeric fields and confirm that duration is consistently represented in milliseconds before converting to minutes.

**Priority 3 — Improve analytical clarity**
- Change album-duration analysis from count to sum or average if the business question concerns listening time.
- Use consistent chart titles, units, and number formats.
- Add a note explaining the data period, row count, and current filter context.
- Consider a sorted bar chart for artist comparisons where exact ranking matters.

**Priority 4 — Make the project easier to present**
- Add a README with project objective, workbook contents, key findings, and instructions for interacting with slicers.
- Include a dashboard screenshot in the repository if desired.
- Document the data source and any cleaning steps so the analysis can be reproduced.

## 7. Conclusion

The workbook demonstrates a useful end-to-end Excel dashboard workflow: raw streaming data is organized into supporting summaries and presented through KPIs, charts, and interactive filters. The visual design is cohesive and the selected views cover several useful dimensions of Spotify-style streaming performance.

The main opportunity is to strengthen metric definitions and data quality before treating the dashboard figures as final. Reconciling the KPI differences, handling missing years, normalizing artist names, reviewing repeated IDs, and correcting the minutes aggregation will make the project more reliable and easier to explain in a portfolio or interview.

---

*Review scope: the uploaded workbook and dashboard screenshot. This report does not claim to validate the original source of the dataset or the correctness of any external Spotify data. Values are derived from the workbook as supplied.*
