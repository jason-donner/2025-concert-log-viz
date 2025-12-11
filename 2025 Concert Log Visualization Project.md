# 2025 Concert Log Visualization Project

## 1. Data Source
* **Source File:** `2025 Concert Log - Concert Log (Detailed).csv`
* **Description:** A detailed log of concerts attended in 2025, including venue location, artist lineup, and event notes.
* **Original Structure:** Long format (one row per artist performance).

## 2. Data Cleaning & Preprocessing Log
To ensure accurate visualization in Tableau, the following cleaning operations were performed using Python (Pandas).

### A. Data Quality & Standardization
* **Date Standardization:** Appended `/2025` to all date entries to ensure correct temporal parsing in Tableau (preventing default year assignment).
* **Artist Normalization:** Converted all artist names to **Title Case** to resolve case-sensitivity conflicts (e.g., merging "red sun" and "Red Sun" into a single entity).
* [cite_start]**Typo Correction:** * Corrected "Harison Gordon" to "Harrison Gordon" (Date: 2/22/2025)[cite: 1295].
    * Preserved specific acronym capitalizations (e.g., "EMWAY?", "YAAMC").
* **Whitespace Removal:** Trimmed trailing whitespace from `Venue` and `Artist` fields to prevent duplicate dimension members (e.g., "Bottom Lounge " vs. "Bottom Lounge").

### B. Deduplication
* [cite_start]**Duplicate Removal:** Identified and removed a duplicate entry for the artist "Harrison Gordon" on 6/13/2025 (Fauxchella 8) to prevent inflation of "Times Seen" metrics[cite: 1295].

### C. Feature Engineering & Schema Changes
* [cite_start]**Column Removal:** Dropped the `Tickets` column as it contained low-variance data (primary purchaser "Jason" >90%) relevant to finance tracking but irrelevant to this visualization's scope[cite: 1295].
* **Feature Enrichment (`Event Type`):** * Renamed the `Notes` column to `Event Type`.
    * Standardized values to create categorical groups for analysis:
        * [cite_start]**Festival:** Derived from keywords "Fauxchella", "Burn Bright", "Homiefest", and the high-volume event on 8/9/2025[cite: 1295].
        * **Showcase:** Derived from "Record Release" and "Fate Lines 1 Year".
        * **Standard Concert:** Applied to all remaining rows (replacing transactional notes like "Will Call" or "AXS").

## 3. Final Schema
The cleaned dataset (`2025_Concert_Log_Cleaned.csv`) contains the following columns optimized for Tableau:
* `Date` (Date)
* `Venue` (String)
* `Artist` (String)
* `Event Type` (String/Category)
* `City`, `State`, `Zip Code` (Geographic)
* `Latitude`, `Longitude` (Geographic)