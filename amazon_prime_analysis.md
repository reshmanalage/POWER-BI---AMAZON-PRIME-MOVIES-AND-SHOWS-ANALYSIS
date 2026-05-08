# 📊 Amazon Prime Video — Data Analysis Report

**Prepared by:** Reshma Nalage
**Dataset:** `amazon_prime_titles.csv`
**Records:** 9,668 titles | **Columns:** 12 | **Timespan:** 1920–2021

---

## 📁 Dataset Overview

| Column | Description | Missing Values |
|---|---|---|
| `show_id` | Unique identifier for each title | 0 |
| `type` | Movie or TV Show | 0 |
| `title` | Name of the content | 0 |
| `director` | Director name(s) | 2,083 (21.5%) |
| `cast` | Main cast members | 1,233 (12.8%) |
| `country` | Country of origin | 8,996 (93.0%) ⚠️ |
| `date_added` | Date added to Prime | 9,513 (98.4%) ⚠️ |
| `release_year` | Year of original release | 0 |
| `rating` | Age/content rating | 337 (3.5%) |
| `duration` | Runtime (mins) or seasons | 0 |
| `listed_in` | Genre tags (multi-value) | 0 |
| `description` | Short synopsis | 0 |

---

## 📈 Key Metrics at a Glance

| Metric | Value |
|---|---|
| Total Titles | **9,668** |
| Total Movies | **7,814** (80.8%) |
| Total TV Shows | **1,854** (19.2%) |
| Average Movie Duration | **91 minutes** |
| Longest Movie | 601 minutes |
| Most Common Rating | **13+** (2,117 titles) |
| Top Genre | **Drama** (3,687 titles) |
| Top Director | Mark Knight (113 titles) |
| Content Growth 2020→2021 | **+49.9%** |
| 1-Season TV Shows | **72.4%** of all TV shows |

---

## 🔍 Part 1 — Detailed Insights

### 1.1 Content Growth Analysis

Amazon Prime's catalogue has grown dramatically, especially in the last decade.

**Content by Decade:**

| Decade | Titles |
|---|---|
| 1920s–1950s | ~487 |
| 1960s–1980s | ~632 |
| 1990s | 577 |
| 2000s | 1,185 |
| **2010s** | **4,383** |
| 2020–2021 only | **2,404** |

- **2021 alone contributed 1,442 titles** — a +49.9% jump from 2020 (962), the largest single-year increase ever recorded in this dataset.
- Content grew **281%** from 2015 (378 titles) to 2021 (1,442 titles) — a clear response to the global streaming wars against Netflix and Disney+.
- The 2010s were the **boom decade**, contributing 45% of all catalogue content.

---

### 1.2 Movies vs. TV Shows

> **80.8% of the catalogue is Movies. Only 19.2% are TV Shows.**

This is a distinctive trait of Amazon Prime compared to Netflix, which has a more balanced split. The strategy appears to be **volume acquisition of film libraries** rather than original TV productions.

**TV Show Season Depth:**

| Seasons | Count | % of TV Shows |
|---|---|---|
| 1 Season | 1,342 | **72.4%** |
| 2 Seasons | 229 | 12.4% |
| 3 Seasons | 110 | 5.9% |
| 4 Seasons | 62 | 3.3% |
| 5+ Seasons | 111 | 6.0% |

> ⚠️ **72.4% of TV shows have only 1 season.** This indicates a high reliance on limited series, miniseries, or cancelled shows — rather than long-running originals. Only 111 shows have reached 5+ seasons.

---

### 1.3 Genre Analysis

**Top 8 Genres (individual genre tags counted):**

| Rank | Genre | Count | % of Catalogue |
|---|---|---|---|
| 1 | Drama | 3,687 | 38.1% |
| 2 | Comedy | 2,099 | 21.7% |
| 3 | Action | 1,657 | 17.1% |
| 4 | Suspense | 1,501 | 15.5% |
| 5 | Kids | 1,085 | 11.2% |
| 6 | Documentary | 993 | 10.3% |
| 7 | Special Interest | 980 | 10.1% |
| 8 | Horror | 875 | 9.1% |

**Top Genre Combinations:**

| Genre Combo | Count |
|---|---|
| Drama (standalone) | 986 |
| Comedy (standalone) | 536 |
| Drama, Suspense | 399 |
| Comedy, Drama | 377 |
| Animation, Kids | 356 |
| Documentary | 350 |
| Kids (standalone) | 334 |
| Action, Drama | 297 |

> **Drama appears in 38.1% of all titles** — nearly 1.75× more than Comedy. Hybrid genre combos like Drama+Suspense and Comedy+Drama are extremely common, suggesting Prime targets broad audiences within single titles.

---

### 1.4 Rating & Audience Analysis

**Content Rating Distribution:**

| Rating | Count | Type |
|---|---|---|
| 13+ | 2,117 | Teen and above |
| 16+ | 1,547 | Older teen |
| ALL | 1,268 | All ages |
| 18+ | 1,243 | Adults only |
| R | 1,010 | Adults (US system) |
| PG-13 | 393 | Teen (US system) |
| 7+ | 385 | Kids and above |
| PG | 253 | Parental guidance |

- **Mature content (16+/18+/R):** 3,803 titles = **39.3%** of catalogue
- **Family-friendly (ALL/7+/G/PG):** 1,999 titles = **20.7%** of catalogue
- **13+ is the sweet spot** — widest single category, balancing mature themes with accessibility
- Prime's catalogue is **heavily adult-oriented** compared to family-first platforms

---

### 1.5 Movie Duration Analysis

**Duration Buckets:**

| Duration | Count | % of Movies |
|---|---|---|
| Under 1 hour | 1,339 | 17.1% |
| 1–1.5 hours | 2,438 | 31.2% |
| **1.5–2 hours** | **2,940** | **37.6%** |
| 2–3 hours | 1,040 | 13.3% |
| Over 3 hours | 47 | 0.6% |

> **Average movie length is 91 minutes.** 76% of movies fall between 1–2 hours — the ideal length for a single streaming session. Only 47 movies exceed 3 hours.

---

### 1.6 Geographic Distribution

> ⚠️ **Critical limitation: 93% of the country field is missing.** Only 672 of 9,668 titles have country data — making geographic analysis indicative only, not definitive.

**Known country distribution (from 672 tagged titles):**

| Country | Count |
|---|---|
| United States | 253 |
| India | 229 |
| United Kingdom | 28 |
| Canada | 16 |
| UK + US (co-production) | 12 |
| Spain | 8 |
| Others | ~126 |

> USA and India together account for **84%** of all country-tagged content. India's near-parity with the US suggests a strong Bollywood/regional Indian content strategy.

---

### 1.7 Data Quality Issues

| Field | Missing | Severity | Impact |
|---|---|---|---|
| `date_added` | 9,513 (98.4%) | 🔴 Critical | Cannot analyse catalogue growth timeline |
| `country` | 8,996 (93.0%) | 🔴 Critical | Geographic analysis impossible at scale |
| `director` | 2,083 (21.5%) | 🟡 Moderate | Director-based analysis incomplete |
| `cast` | 1,233 (12.8%) | 🟡 Moderate | Actor-based search/filter limited |
| `rating` | 337 (3.5%) | 🟢 Minor | Small gap in parental control data |

---

## 💡 Part 2 — Strategic Suggestions & Recommendations

### Content Strategy

**1. Invest in Long-Running Original TV Series**
72.4% of TV shows have only 1 season. Multi-season original series (like Amazon's own *The Boys* or *Rings of Power*) are the primary driver of subscription retention. Commission more serialised dramas, comedies, and sci-fi to compete with Netflix's deep original TV catalogue.

**2. Expand Family & Kids Content**
Only 20.7% of content is family-rated. Kids + Animation already has 1,632 titles showing strong traction. Expanding this category increases household subscription rates and reduces churn — families are the stickiest subscribers on any streaming platform.

**3. Diversify Geographic Content**
Known data shows USA and India dominate with 84% share. Strategic acquisition of Korean, Japanese, Spanish, Turkish, and African content is the fastest-growing streaming category globally. Non-English originals drove Netflix's biggest growth years (2020–2022).

**4. Address Drama Saturation**
38.1% of all content is tagged Drama. While popular, this risks genre fatigue. Users seeking Sci-Fi, Thriller, or Niche Documentary content may not feel well-served. Consider curated genre collections and better surface navigation for underrepresented genres.

### Data & Platform Recommendations

**5. Enrich Country & Date Data via API**
Integrate with the TMDB or IMDb API to backfill country of origin, original language, and date of addition for the 93% of records with missing country data. This unlocks regional content performance analysis and compliance reporting.

**6. Add Viewer/Critic Ratings**
The dataset only contains age classification ratings — not viewer quality ratings. Merging with IMDb scores or internal watch-time metrics enables quality vs. quantity analysis and helps prioritise content investments.

**7. Build a Genre Recommendation Engine**
The multi-value `listed_in` column is underutilised. Analysing genre co-occurrence patterns (e.g., Drama+Suspense is the most popular combo) can power a content-based recommendation system without requiring watch history data.

**8. Standardise the Rating System**
The dataset mixes US ratings (R, PG-13, G, NC-17), Amazon's own system (13+, 16+, 18+, ALL), and other international formats. Normalising to a single standard improves parental control accuracy, compliance reporting, and cross-platform audience segmentation.

---

## 🔷 Part 3 — How This Would Be Done in Power BI

### Step 1 — Get Data: Import the CSV

Open **Power BI Desktop** → `Home → Get Data → Text/CSV`. Select `amazon_prime_titles.csv`. Power BI auto-detects column types and previews all 9,668 rows. Click **Load** to import, or **Transform Data** to enter Power Query Editor first.

> 💡 If your CSV updates regularly, connect to a folder path so Power BI can refresh automatically.

---

### Step 2 — Power Query: Clean & Transform Data

In **Power Query Editor**, perform these transformations:

- **Fix nulls:** Replace null in `rating` with "Unknown", `country` with "Not Specified"
- **Split genres:** Split `listed_in` column by delimiter `,` → Transpose → each genre becomes its own row. This creates a proper **Genre dimension table**
- **Extract duration numbers:** Use `Extract → Text Before Delimiter` on `duration` to get numeric minutes for movies and season count for TV shows
- **Date parsing:** Create `Year Added` column using `Date.Year([date_added])` for time-series analysis
- **Type column:** Already clean — Movie / TV Show. Create a binary flag `Is_Movie = if [type] = "Movie" then 1 else 0` for quick measures
- **Remove duplicates** on `show_id`

---

### Step 3 — Data Modelling: Star Schema

Build a **Star Schema** in Model View:

```
FactTitles (show_id, type, release_year, rating_id, duration_mins, seasons)
    ├── DimGenre     (genre_id, genre_name)           — one-to-many via bridge table
    ├── DimCountry   (country_id, country_name)
    ├── DimRating    (rating_id, rating_label, audience_type: Family/Teen/Adult)
    └── DimDate      (date, year, month, quarter)     — built via CALENDARAUTO()
```

Connect tables via **relationships** (1-to-many). This enables cross-filtering — clicking a genre bar automatically filters all other visuals.

---

### Step 4 — DAX Measures: Build KPIs

```dax
-- Total Titles
Total Titles = COUNTROWS(FactTitles)

-- Movies only
Total Movies = CALCULATE([Total Titles], FactTitles[type] = "Movie")

-- Movie percentage
Movie % = DIVIDE([Total Movies], [Total Titles], 0)

-- Year-over-Year Growth
YoY Growth % = 
    VAR CurrentYear = CALCULATE([Total Titles], YEAR(DimDate[Date]) = MAX(DimDate[Year]))
    VAR PriorYear   = CALCULATE([Total Titles], YEAR(DimDate[Date]) = MAX(DimDate[Year]) - 1)
    RETURN DIVIDE(CurrentYear - PriorYear, PriorYear, 0)

-- Average movie duration
Avg Movie Duration = 
    AVERAGEX(FILTER(FactTitles, FactTitles[type] = "Movie"), FactTitles[duration_mins])

-- 1-Season TV Show percentage
1-Season Shows % = 
    DIVIDE(
        CALCULATE(COUNTROWS(FactTitles), FactTitles[seasons] = 1),
        CALCULATE(COUNTROWS(FactTitles), FactTitles[type] = "TV Show"),
        0
    )
```

---

### Step 5 — Build Visuals: Dashboard Design

| Visual Type | Used For | Configuration |
|---|---|---|
| **Card** | KPI metrics (Total Titles, Movie %) | Large font, icon |
| **Area / Line Chart** | Content by release year | X = Year, Y = Count, Legend = Type |
| **Donut Chart** | Movie vs TV Show ratio | Values = Count, Legend = Type |
| **Horizontal Bar** | Genres, Ratings, Countries | Sort descending by count |
| **Filled Map** | Country distribution | After enriching country data |
| **Matrix** | Rating × Type cross-tab | Rows = Rating, Columns = Type |
| **Slicer** | Interactive filter | Type, Rating, Year range |
| **Decomposition Tree** | Root-cause analysis | Analyse: Total Titles → by Genre → by Year |

---

### Step 6 — Formatting & Theming

- **Dark theme:** `View → Themes → Browse for themes`. Use a custom `.json` file with `background: #0a0e1a`, accent colours purple and cyan
- **Bookmarks:** Save views like "Movies Only", "TV Shows Deep Dive", "Kids Content" for quick navigation
- **Drillthrough pages:** Right-click any genre bar → drill to a genre-specific page showing individual titles, top directors, year distribution
- **Tooltips:** Custom tooltip pages showing richer data on hover (e.g., hover a year bar → see top 5 genres that year)
- **Conditional formatting:** Colour bars by value intensity — darker purple = higher count

---

### Step 7 — Publish & Share

1. Click **Publish** → select your Power BI Workspace
2. In **powerbi.com:** set up **Scheduled Refresh** if the CSV is updated regularly
3. Share via workspace link or embed in **SharePoint / Microsoft Teams**
4. Export as **PDF** for static stakeholder reports
5. Enable **Row-Level Security (RLS)** if different regional teams should see only their content
6. Access on **Power BI Mobile app** for on-the-go stakeholder demos

---

### Power BI vs. Python/Claude: Quick Comparison

| Feature | Python / Claude | Power BI |
|---|---|---|
| Interactivity | ❌ Static image | ✅ Click-to-filter slicers |
| Drillthrough | ❌ Manual re-run | ✅ Built-in page drillthrough |
| Live data refresh | ❌ Manual re-run | ✅ Scheduled auto-refresh |
| Team sharing | ❌ File sharing | ✅ Web link / Teams embed |
| Coding required | ✅ Yes (Python) | ❌ No (drag-and-drop + DAX) |
| Custom charts | ✅ Full control | 🟡 Limited to built-in visuals |
| Free | ✅ Yes | 🟡 Free desktop, paid service |
| Reproducibility | ✅ Full code trail | 🟡 .pbix file |
| Speed of setup | 🟡 Slower | ✅ Faster for business users |

---

## 📝 Summary

Amazon Prime Video's catalogue of **9,668 titles** (1920–2021) reveals a platform that has grown aggressively in recent years, is heavily movie-dominated, skews toward adult audiences, and has significant untapped potential in long-running TV originals, international content, and family programming.

The most pressing data quality issue is the **93% missing country field** — enriching this via external APIs would unlock the most impactful geographic insights for content strategy decisions.

---

*Report generated from `amazon_prime_titles.csv` | Analysis by Reshma Nalage*
