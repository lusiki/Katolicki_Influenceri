# CLAUDE.md - AI Instructions for Catholic Influencers Analysis

## Project Overview

This is the **Catholic Influencers Attention Economics Study**, a research paper analyzing how Catholic influencers capture attention compared to institutional Church actors in the Croatian digital space. The study is part of the broader DigiKat Project (2025-2027) mapping Croatian Catholic digital media.

**Research Focus:** Comparing attention capture between influencer actors and institutional actors using engagement metrics, platform strategies, and thematic specialization.

**Output Goal:** Academic paper for publication in Croatian or international journals (target: Drustvena Istrazivanja, Medijske Studije, Crkva u Svijetu, or Journal of Media and Religion)

---

## Technology Stack

- **Document Format:** Quarto (.qmd files with embedded R code)
- **Language:** R
- **Key Libraries:** tidyverse, data.table, ggplot2, scales, ineq, knitr, kableExtra, viridis
- **Output:** HTML reports with tables and figures suitable for academic publication

---

## Data Source

The analysis uses `merged_comprehensive.rds` located at:
```
C:/Users/lsikic/Luka C/HKS/Projekti/Digitalni Kat/SHKM/DigiKat/data/
```

**Load command:**
```r
dta <- readRDS("C:/Users/lsikic/Luka C/HKS/Projekti/Digitalni Kat/SHKM/DigiKat/data/merged_comprehensive.rds") %>%
  filter(SOURCE_TYPE != "tiktok", !is.na(SOURCE_TYPE)) %>%
  filter(DATE >= as.Date("2021-01-01") & DATE <= as.Date("2024-12-31")) %>%
  filter(year >= 2021 & year <= 2024)
setDT(dta)
```

**Corpus size:** ~600,000 posts from 2021 to 2024

---

## Key Variables

### Identifiers
| Variable | Type | Description |
|----------|------|-------------|
| FROM | string | Source/actor name (unique identifier) |
| DATE | date | Publication date |
| URL | string | Direct link to post |

### Classification
| Variable | Type | Description |
|----------|------|-------------|
| SOURCE_TYPE | string | Platform: web, facebook, instagram, youtube, twitter, forum, reddit, comment |
| ACTOR_TYPE | string | Actor category (derived, see classification below) |

### Engagement Metrics (Primary DVs)
| Variable | Type | Description |
|----------|------|-------------|
| INTERACTIONS | integer | Total engagement (likes + comments + shares + reactions) |
| LIKE_COUNT | integer | Number of likes |
| COMMENT_COUNT | integer | Number of comments |
| SHARE_COUNT | integer | Number of shares |
| ENGAGEMENT_RATE | float | Interactions / reach or followers (uses comma decimal) |

### Audience Metrics
| Variable | Type | Description |
|----------|------|-------------|
| REACH | integer | Estimated unique viewers |
| FOLLOWERS_COUNT | integer | Source follower count at posting |
| INFLUENCE_SCORE | float | Determ source influence metric |

### Facebook Reactions (for emotional analysis)
| Variable | Type | Description |
|----------|------|-------------|
| LOVE_COUNT | integer | Love reactions |
| WOW_COUNT | integer | Wow reactions |
| HAHA_COUNT | integer | Haha reactions |
| SAD_COUNT | integer | Sad reactions |
| ANGRY_COUNT | integer | Angry reactions |

### Content
| Variable | Type | Description |
|----------|------|-------------|
| TITLE | string | Headline or title |
| FULL_TEXT | string | Complete post content |
| AUTO_SENTIMENT | string | ML predicted sentiment: positive, negative, neutral |

### Temporal
| Variable | Type | Description |
|----------|------|-------------|
| year | integer | Publication year |
| month | integer | Publication month |
| TIME | time | Publication time (HH:MM:SS) |

---

## Actor Classification System

### Primary Grouping for This Study

**INFLUENCER GROUP (Treatment):**
```r
influencer_types <- c("Lay Influencers", "Individual Priests", "Charismatic Communities")
```

**INSTITUTIONAL GROUP (Comparison):**
```r
institutional_types <- c("Institutional Official", "Diocesan", "Academic")
```

**EXCLUDED FROM PRIMARY ANALYSIS:**
```r
excluded_types <- c("Independent Media", "Religious Orders", "Youth Organizations", "Other")
```

### Actor Type Definitions

| Actor Type | Definition | Examples |
|------------|------------|----------|
| Lay Influencers | Personal devotional pages run by laity | Katolička obitelj, Moćne molitve, Hrana za dušu |
| Individual Priests | Named clergy with personal accounts | Fra X, Don Y, Msgr Z |
| Charismatic Communities | Movement based, personality driven | Božja pobjeda, Muževni budite, Cenacolo |
| Institutional Official | Central Church bodies | HBK, IKA, HKR, HKM, Radio Marija |
| Diocesan | Diocese and parish communications | Zagrebačka nadbiskupija, Župa X |
| Academic | Catholic educational institutions | Hrvatsko katoličko sveučilište, KBF |
| Independent Media | Catholic media outlets | Laudato TV, Bitno.net, Glas Koncila |
| Religious Orders | Order communications | Franjevci, Isusovci, Dominikanci |
| Youth Organizations | Youth ministry | FRAMA, SHKM |
| Other | Secular media, unclassified | Mainstream portals covering religion |

### Classification Code

The actor classification uses a hierarchical priority system. Use the classify_actor_v4() function from the DigiKat maps. Key patterns:

```r
# Manual overrides (highest priority)
manual_overrides <- list(
  "Institutional Official" = c("hrvatska katolička mreža", "ika", "hkr", "hkm", "hbk", "radio marija"),
  "Lay Influencers" = c("katolička obitelj", "moćne molitve", "hrana za dušu", "dijete vjere"),
  "Charismatic Communities" = c("božja pobjeda", "muževni budite", "cenacolo"),
  "Independent Media" = c("laudato tv", "bitno.net", "glas koncila", "nova eva")
)

# Priest detection patterns
priest_prefixes <- c("fra ", "don ", "vlč.", "msgr.", "o. ", "pater ", "s. ", "sestra ")

# Lay influencer detection (social media + devotional keywords, no institutional markers)
lay_devotional <- c("vjera", "molitva", "isus", "gospa", "marija", "duhovnost", "biblija", "krunica")
```

---

## Research Questions and Hypotheses

### RQ1: Attention Distribution
How does attention distribute between Catholic influencers and institutional actors?

### RQ2: Platform Strategy
What platform strategies differentiate successful influencers from institutions?

### RQ3: Thematic Niches
Do influencers and institutions occupy distinct thematic niches?

### RQ4: Success Factors
What factors predict attention capture success among influencers?

### Hypotheses

| ID | Hypothesis | Test | Threshold |
|----|------------|------|-----------|
| H1 | Attention among influencers follows power law | Gini, R² of log-log fit | Gini > 0.70, R² > 0.85 |
| H2 | Influencers have higher engagement rates than institutions | Wilcoxon rank sum | p < 0.05 |
| H3 | Influencers concentrate on social platforms, institutions on web | Chi square, Cramers V | V > 0.20 |
| H4 | Influencers and institutions have different topic profiles | Jensen Shannon divergence | JS > 0.15 |
| H5 | Platform diversification and posting frequency predict influencer success | Multiple regression | R² > 0.30 |

---

## Analysis Structure

### Analysis 1: Attention Inequality (H1)
- Subset to influencer category
- Aggregate to source level
- Calculate Gini coefficient
- Fit power law (log-log regression)
- Compute concentration ratios (CR1, CR5, CR10, CR20)
- Produce Lorenz curve and rank-engagement plot

### Analysis 2: Influencer vs Institution Comparison (H2)
- Create binary Actor_Group variable
- Calculate engagement rates per source (INTERACTIONS / FOLLOWERS_COUNT)
- Wilcoxon rank sum test
- Kruskal Wallis across all actor types
- Violin/box plot visualization

### Analysis 3: Platform Strategy (H3)
- Platform distribution by actor group
- Chi square test of independence
- Cramers V effect size
- Engagement efficiency by platform × actor group
- Heatmap visualization

### Analysis 4: Thematic Niche Analysis (H4)
- Use topic assignments from Map 2 STM (35 topics)
- Calculate topic prevalence by actor group
- Jensen Shannon divergence
- Topic engagement returns
- Heatmap of topic × actor prevalence

### Analysis 5: Success Factor Modeling (H5)
- Aggregate influencer level predictors
- Multiple regression: log(Total_Interactions) ~ predictors
- Random forest for variable importance
- Key predictors: Posts, Platforms, Followers, Platform shares, Actor subtype

---

## Color Palettes

### Platform Colors
```r
platform_colors <- c(
  "web" = "#4285F4",
  "facebook" = "#1877F2", 
  "instagram" = "#E4405F",
  "youtube" = "#FF0000",
  "twitter" = "#1DA1F2",
  "forum" = "#FF6600",
  "reddit" = "#FF4500",
  "comment" = "#808080"
)
```

### Actor Type Colors
```r
actor_colors <- c(
  "Institutional Official" = "#1a3c5a",
  "Diocesan" = "#2c5f7c",
  "Independent Media" = "#4a9c6d",
  "Individual Priests" = "#e07b39",
  "Charismatic Communities" = "#c44536",
  "Religious Orders" = "#6b4c9a",
  "Youth Organizations" = "#eab308",
  "Academic" = "#64748b",
  "Lay Influencers" = "#ec4899",
  "Other" = "#94a3b8"
)
```

### Actor Group Colors (Binary)
```r
group_colors <- c(
  "Influencer" = "#e07b39",
  "Institutional" = "#1a3c5a"
)
```

---

## Standard Theme

```r
theme_set(theme_minimal(base_size = 12) +
          theme(
            plot.title = element_text(face = "bold", size = 14),
            plot.subtitle = element_text(color = "gray40"),
            legend.position = "bottom",
            panel.grid.minor = element_blank()
          ))
```

---

## Required R Packages

```r
install.packages(c(
  "tidyverse",
  "data.table", 
  "scales",
  "ggplot2",
  "knitr",
  "kableExtra",
  "ineq",
  "viridis",
  "randomForest"
))
```

---

## Key Derived Variables to Create

```r
# Binary actor grouping
dta[, Actor_Group := fifelse(
  ACTOR_TYPE %in% c("Lay Influencers", "Individual Priests", "Charismatic Communities"),
  "Influencer",
  fifelse(ACTOR_TYPE %in% c("Institutional Official", "Diocesan", "Academic"),
          "Institutional", NA_character_)
)]

# Engagement rate (per source)
source_stats[, Engagement_Rate := Total_Interactions / Mean_Followers * 100]

# Platform count per source
source_stats[, Platform_Count := uniqueN(SOURCE_TYPE), by = FROM]

# Post frequency
source_stats[, Posts_Per_Month := Posts / as.numeric(difftime(max(DATE), min(DATE), units = "days")) * 30]
```

---

## Output Tables Plan

| Table | Content |
|-------|---------|
| T1 | Corpus descriptive statistics |
| T2 | Actor type distribution (sources, posts, engagement) |
| T3 | Concentration metrics for influencer attention (Gini, CR) |
| T4 | Engagement rate comparison by actor group |
| T5 | Statistical tests summary (Wilcoxon, Kruskal Wallis, Chi square) |
| T6 | Platform distribution by actor group |
| T7 | Top 10 influencers by total engagement |
| T8 | Topic prevalence by actor group |
| T9 | Regression results for success factors |

---

## Output Figures Plan

| Figure | Content |
|--------|---------|
| F1 | Lorenz curve of influencer attention inequality |
| F2 | Rank engagement plot (log-log scale) with power law fit |
| F3 | Violin/box plot comparing engagement rates |
| F4 | Platform × actor group heatmap or stacked bar |
| F5 | Topic specialization comparison (heatmap or diverging bar) |
| F6 | Variable importance plot from random forest |

---

## Notes for AI Assistants

1. **Always use data.table syntax** for efficiency with large dataset
2. **Filter out TikTok** (excluded from corpus) and NA SOURCE_TYPE
3. **Date filter:** 2021-01-01 to 2024-12-31
4. **Engagement rate calculation** requires FOLLOWERS_COUNT > 0
5. **Topic assignments** come from Map 2 STM model (35 topics)
6. **Do not use colons, hyphens in headers, or quotation marks** per user preference
7. **User is advanced R programmer** so code can be sophisticated
8. **Decimal separator issue:** VIRALITY and ENGAGEMENT_RATE use comma in raw data
9. **Primary comparison is always Influencer vs Institutional** binary groups
10. **Exclude Independent Media, Religious Orders, Youth Organizations, Other** from primary analysis but can include in sensitivity checks

---

## File Structure

```
project/
├── CLAUDE.md                          # This file
├── catholic_influencers_analysis.qmd  # Main analysis document
├── catholic_influencers_proposal.md   # Research proposal
└── data/
    └── merged_comprehensive.rds       # Source data (external path)
```

---

## Related Resources

The DigiKat project has four existing analytical maps that provide context and reusable code:

| Map | Focus | Relevant for |
|-----|-------|--------------|
| Map 1 | Platform and actor structure | Actor classification, Gini, Lorenz curves |
| Map 2 | Thematic structure (STM) | Topic assignments, topic prevalence |
| Map 3 | Emotional structure | Facebook reactions, sentiment |
| Map 4 | Temporal dynamics | Posting rhythms, growth patterns |

Actor classification function (classify_actor_v4) should be copied from Map 1 or Map 2.

---

## Quick Start Code Block

```r
# Load packages
library(tidyverse)
library(data.table)
library(scales)
library(ggplot2)
library(knitr)
library(kableExtra)
library(ineq)

# Load data
dta <- readRDS("C:/Users/lsikic/Luka C/HKS/Projekti/Digitalni Kat/SHKM/DigiKat/data/merged_comprehensive.rds") %>%
  filter(SOURCE_TYPE != "tiktok", !is.na(SOURCE_TYPE)) %>%
  filter(DATE >= as.Date("2021-01-01") & DATE <= as.Date("2024-12-31"))
setDT(dta)

# Apply actor classification (paste classify_actor_v4 function here)
# dta[, ACTOR_TYPE := mapply(classify_actor_v4, FROM, URL, SOURCE_TYPE)]

# Create binary grouping
dta[, Actor_Group := fifelse(
  ACTOR_TYPE %in% c("Lay Influencers", "Individual Priests", "Charismatic Communities"),
  "Influencer",
  fifelse(ACTOR_TYPE %in% c("Institutional Official", "Diocesan", "Academic"),
          "Institutional", NA_character_)
)]

# Verify
dta[!is.na(Actor_Group), .N, by = Actor_Group]
```
