---
title: GeoSight-OS Time Series and Boundary Versions
summary: GeoSight is UNICEF's geospatial web-based business intelligence platform.
date: 2026-12-02
some_url: https://github.com/unicef-drp/GeoSight-OS
copyright: Copyright 2026, Unicef
contact: geosight-no-reply@unicef.org
license: This program is free software; you can redistribute it and/or modify it under the terms of the GNU Affero General Public License as published by the Free Software Foundation; either version 3 of the License, or (at your option) any later version.
#context_id: 1234
---
# Time Series and Boundary Versions

This page explains which value a project shows for an area when an indicator has values for several dates, and
when the area's boundaries have changed in GeoRepo. Read it when you:

- import data over time (time series),
- choose the time settings of a project,
- use admin boundaries that GeoRepo has updated to a new version, while your data still refers to the old one.

## How GeoSight stores values

Every indicator value has three parts:

| Part | Example |
|---|---|
| **Area** | Kenya, stored with the Ucode of the boundary version used at import, e.g. `KEN_V1` |
| **Date** | 2024-01-01 |
| **Value** | 100 |

GeoSight keeps every value you import. A new import with the same area, date and Ucode replaces that value; any
other combination is added. You can always see all stored values in the
[Data Browser](data/data-browser.md) and download them with **All history** in **Download Data**.

## Which value a project shows: the time window

A project never adds up the values of different dates for an area. For each area it shows **one value: the latest
value inside the time window**. The time window depends on the time settings of the project (see
[Date and Time](../manual/date-and-time.md) for the controls):

| Time setting | Time window | Result |
|---|---|---|
| **Use last know value for all indicators** (time slider off) | All dates | The latest value of each area |
| Time slider, **Show last known value in range** on (default) | From the start of the range to the end of the selected period | The latest value up to the selected date, even if it is from an earlier period |
| Time slider, **Show last known value in range** off | Only the selected period (day, month or year) | Only values dated in that period; other areas show **No data** |

**Example.** Kenya has 100 dated 2024-01-01 and 120 dated 2025-01-01. With a yearly interval:

| Selected year | Show last known value in range: on | Show last known value in range: off |
|---|---|---|
| 2024 | 100 | 100 |
| 2025 | 120 | 120 |
| 2026 | 120 | No data |

The map colours, the labels, the pop-up and the widgets set to **Sync with dashboard** all use the same value.
Widgets with a **Predefined start/end date** use their own dates instead of the time slider. Summary widgets
first take this one value per area and then calculate the sum, average, minimum, maximum or count over the areas.

!!! note "Dates offered by the time slider"
    The time slider offers the dates of all indicators in the project, unless **Fit to current indicator range** is
    checked. If an indicator has no values that the project can show, the time slider adds today's date for it, so
    you may see a year without data.

## Boundary versions in GeoRepo

GeoRepo keeps track of changes to admin boundaries. Each upload of a country's boundaries creates a new
**version** of every area, even when the shape did not change:

| Identifier | Changes with each version? | Example for Kenya |
|---|---|---|
| **Ucode** | Yes: one per version | `KEN_V1`, then `KEN_V2` |
| **Concept UUID** | No: the same for all versions of the area | `6e8d3c49-…` |

A dataset in GeoRepo has two kinds of views:

- a **Latest** view with only the current version of each area (e.g. "Kenya (Latest)"),
- an **All Versions** view with every version, drawn on top of each other.

Use a **Latest** view for projects.

### What happens to your data when the boundaries change

Nothing changes in the stored values. Values imported before the update keep the old Ucode (`KEN_V1`). New values
are stored with the Ucode of the view used by the importer, usually the new one (`KEN_V2`). If you import a date
again after the update, GeoSight stores it as a new value under `KEN_V2` and keeps the `KEN_V1` value of that date:
both stay in the Data Browser.

## Mapping indicators: Ucode or Concept UUID

In the **General** tab of a project, **Mapping indicators using** decides how values are matched to the areas on
the map:

| Option | Values matched by | Values stored under an older version (`KEN_V1`) on a "Kenya (Latest)" map |
|---|---|---|
| **Latest ucode** | Ucode | Not shown: the map only knows `KEN_V2` |
| **Concept uuid** | Concept UUID | Shown on the current boundary, because both versions are the same area |

With **Concept uuid**, all versions of an area count as one area. For each area the project shows the latest value
in the time window, whichever version it was stored under. If two versions have a value on the same date, the value
of the newer version is used. Values are never added up across versions.

**Example.** A "Kenya (Latest)" project shows the boundary `KEN_V2`. Selected year 2025, **Show last known value in
range** on:

| Stored values | Latest ucode | Concept uuid |
|---|---|---|
| Only `KEN_V1` = 100 (2024) | No data | 100 |
| `KEN_V1` = 100 (2024) and `KEN_V2` = 120 (2025) | 120 | 120 |
| `KEN_V1` = 1 and `KEN_V2` = 10, both 2025-01-01 | 10 | 10 |

With 2024 selected, the second row shows **No data** with Latest ucode (the 2024 value is stored under `KEN_V1`)
and **100** with Concept uuid.


### Which option to choose

- **Concept uuid**: recommended when your data was imported before a boundary update, or comes from several
  imports over time. Older values stay visible on the current boundaries.
- **Latest ucode**: when the project must only show values that were imported for exactly the boundary version on
  the map.

### Downloading data

**Download Data** with the current dates gives the values that the map shows (one per area). **All history** gives
every stored value, with the Ucode it was stored under.
