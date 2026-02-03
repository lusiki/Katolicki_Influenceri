# Research Proposal: Catholic Influencers and the Institutional Attention Deficit

## Attention Capture Strategies in Croatian Religious Digital Media

---

## 1. Executive Summary

This proposal outlines a research paper examining Catholic influencers in Croatia through the lens of attention economics. The study compares attention capture between influencer actors (lay influencers, individual priests, charismatic communities) and institutional actors (official Church bodies, dioceses, academic institutions) using the DigiKat database of 600,000+ posts from 2021 to 2024. The paper will test hypotheses about attention inequality, platform strategy effectiveness, and thematic specialization, contributing the first empirical analysis of religious influencer economics in the Croatian context.

**Target outlets:** Drustvena Istrazivanja, Medijske Studije, Crkva u Svijetu, or international journals such as Journal of Media and Religion, Information Communication and Society

---

## 2. Research Questions

**RQ1:** How does attention (measured by engagement) distribute between Catholic influencers and institutional actors in the Croatian digital space?

**RQ2:** What platform strategies differentiate successful influencers from institutional actors, and which platforms offer the highest attention returns?

**RQ3:** Do influencers and institutions occupy distinct thematic niches, and which topics generate the greatest attention returns for each actor category?

**RQ4:** What factors predict attention capture success among Catholic influencers?

---

## 3. Theoretical Framework

### 3.1 Attention Economics Foundation

The paper builds on Simon (1971), Goldhaber (1997), and Davenport and Beck (2001) who established that information abundance creates attention scarcity. In digital environments, attention becomes the primary scarce resource for which all communicators compete. Religious organizations, despite their nonprofit missions, must navigate these attention markets to reach audiences.

### 3.2 Influencer Economy and Religious Communication

The influencer economy literature (Khamis et al. 2017, Abidin 2018) documents how individual content creators leverage personal branding and platform affordances to capture attention disproportionate to their institutional resources. We extend this framework to religious contexts, asking whether Catholic influencers exhibit similar dynamics.

### 3.3 Institutional Communication Disadvantage

Platform logics (van Dijck et al. 2018) systematically advantage certain communication styles. Algorithms optimizing for engagement favor emotional resonance, personal authenticity, and frequent interaction over formal institutional messaging. This creates structural disadvantages for hierarchical organizations accustomed to one directional broadcast communication.

### 3.4 Conceptual Model

```
┌─────────────────────────────────────────────────────────────────┐
│                    ATTENTION MARKET                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   INFLUENCERS                      INSTITUTIONS                 │
│   ├─ Lay Influencers               ├─ Institutional Official   │
│   ├─ Individual Priests            ├─ Diocesan                  │
│   └─ Charismatic Communities       └─ Academic                  │
│                                                                 │
│         │                                │                      │
│         ▼                                ▼                      │
│   ┌───────────┐                    ┌───────────┐               │
│   │ PLATFORM  │                    │ PLATFORM  │               │
│   │ STRATEGY  │                    │ STRATEGY  │               │
│   └───────────┘                    └───────────┘               │
│         │                                │                      │
│         ▼                                ▼                      │
│   ┌───────────┐                    ┌───────────┐               │
│   │ THEMATIC  │                    │ THEMATIC  │               │
│   │   NICHE   │                    │   NICHE   │               │
│   └───────────┘                    └───────────┘               │
│         │                                │                      │
│         └──────────────┬─────────────────┘                      │
│                        ▼                                        │
│              ┌─────────────────┐                                │
│              │    ATTENTION    │                                │
│              │    OUTCOMES     │                                │
│              │  (Engagement)   │                                │
│              └─────────────────┘                                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Hypotheses

### H1: Attention Inequality Within Influencer Category

Attention among Catholic influencers follows a power law distribution with high concentration. Even within the influencer category, a small elite captures the majority of total engagement.

**Operationalization:**
- Gini coefficient > 0.70 among influencer actors
- Power law R² > 0.85 for rank engagement relationship
- CR10 (top 10 influencers) > 40% of total influencer engagement

### H2: Influencer Attention Advantage

Catholic influencers achieve higher engagement rates than institutional actors when controlling for audience size (followers) and content volume.

**Operationalization:**
- Median engagement rate (interactions/followers) significantly higher for influencers
- Wilcoxon rank sum test p < 0.05
- Effect size (Cohens d or rank biserial correlation) indicating practical significance

### H3: Platform Specialization Differential

Influencers concentrate on social media platforms (Facebook, Instagram, YouTube) while institutions maintain stronger web presence. Platform choice mediates attention outcomes.

**Operationalization:**
- Chi square test of platform × actor type association significant
- Cramers V indicating moderate to strong association (> 0.20)
- Engagement efficiency indices diverge by platform between actor categories

### H4: Thematic Niche Differentiation

Influencers and institutions specialize in distinct topics. Influencers concentrate on devotional and inspirational content while institutions focus on news and administrative communication. Influencer topics generate higher engagement returns.

**Operationalization:**
- Topic prevalence profiles differ significantly between categories (Chi square or permutation test)
- Jensen Shannon divergence between topic distributions > 0.15
- Mean engagement per topic higher for influencer dominated topics

### H5: Predictors of Influencer Success

Among influencers, attention capture success is predicted by platform diversification, posting frequency, and devotional content focus, but not by institutional affiliation (ordination status).

**Operationalization:**
- Multiple regression or random forest predicting log(total interactions)
- Significant predictors identified with appropriate effect sizes
- Model explains substantial variance (R² > 0.30)

---

## 5. Data and Methods

### 5.1 Data Source

The DigiKat database, containing approximately 600,000 posts from 2021 to 2024 across web, Facebook, Instagram, YouTube, Twitter, forums, Reddit, and comments.

### 5.2 Actor Classification

**Influencer category (treatment group):**
- Lay Influencers: Personal devotional pages without institutional affiliation (e.g., Katolička obitelj, Moćne molitve, Hrana za dušu)
- Individual Priests: Named clergy with personal social media presence (Fra X, Don Y)
- Charismatic Communities: Movement based actors with personality driven communication (Božja pobjeda, Muževni budite)

**Institutional category (comparison group):**
- Institutional Official: Central Church bodies (HBK, IKA, HKR, HKM)
- Diocesan: Diocese and parish level communications
- Academic: Catholic educational institutions

**Excluded from primary analysis:**
- Independent Media (ambiguous status between influencer and institution)
- Religious Orders (organizational but often personality driven)
- Youth Organizations (hybrid characteristics)
- Other (secular coverage, unclassified)

### 5.3 Key Variables

| Variable | Description | Source |
|----------|-------------|--------|
| INTERACTIONS | Total engagement (likes + comments + shares + reactions) | Primary DV |
| ENGAGEMENT_RATE | INTERACTIONS / FOLLOWERS_COUNT × 100 | Derived |
| REACH | Estimated audience exposure | Determ |
| FOLLOWERS_COUNT | Baseline audience size | Platform data |
| SOURCE_TYPE | Platform (web, facebook, instagram, etc.) | Classification |
| ACTOR_TYPE | Actor category per classification system | Derived |
| Topic_N | Topic prevalence from STM model (Map 2) | Derived |
| Post_Count | Total posts per source | Aggregated |
| Platform_Count | Number of platforms per source | Aggregated |

### 5.4 Analytical Strategy

#### Analysis 1: Attention Distribution (H1)

```r
# Subset to influencer category
influencers <- dta[ACTOR_TYPE %in% c("Lay Influencers", "Individual Priests", 
                                      "Charismatic Communities")]

# Source level aggregation
influencer_sources <- influencers[, .(
  Posts = .N,
  Total_Interactions = sum(INTERACTIONS, na.rm = TRUE),
  Mean_Interactions = mean(INTERACTIONS, na.rm = TRUE)
), by = FROM][order(-Total_Interactions)]

# Gini coefficient
gini_influencers <- ineq::Gini(influencer_sources$Total_Interactions)

# Power law test
influencer_sources[, Rank := .I]
log_model <- lm(log(Total_Interactions) ~ log(Rank), 
                data = influencer_sources[Total_Interactions > 0])

# Concentration ratios
influencer_sources[, Cumulative := cumsum(Total_Interactions) / sum(Total_Interactions) * 100]
```

**Output:** Table of concentration metrics, Lorenz curve figure, rank engagement plot (log log scale)

#### Analysis 2: Influencer vs Institution Comparison (H2)

```r
# Create binary grouping
dta[, Actor_Group := fifelse(
  ACTOR_TYPE %in% c("Lay Influencers", "Individual Priests", "Charismatic Communities"),
  "Influencer",
  fifelse(ACTOR_TYPE %in% c("Institutional Official", "Diocesan", "Academic"),
          "Institutional", NA_character_)
)]

# Source level engagement rates (for sources with follower data)
source_rates <- dta[!is.na(Actor_Group) & FOLLOWERS_COUNT > 0, .(
  Engagement_Rate = sum(INTERACTIONS, na.rm = TRUE) / mean(FOLLOWERS_COUNT) * 100,
  Posts = .N,
  Actor_Group = first(Actor_Group),
  ACTOR_TYPE = first(ACTOR_TYPE)
), by = FROM]

# Wilcoxon test
wilcox.test(Engagement_Rate ~ Actor_Group, data = source_rates)

# Kruskal Wallis across all actor types
kruskal.test(Engagement_Rate ~ ACTOR_TYPE, data = source_rates)

# Effect size (rank biserial correlation)
```

**Output:** Summary statistics table by actor type, violin/box plot comparison, statistical test results table

#### Analysis 3: Platform Strategy Analysis (H3)

```r
# Platform distribution by actor group
platform_dist <- dta[!is.na(Actor_Group), .(Posts = .N), by = .(Actor_Group, SOURCE_TYPE)]
platform_dist[, Share := Posts / sum(Posts) * 100, by = Actor_Group]

# Chi square test
platform_table <- table(dta[!is.na(Actor_Group)]$SOURCE_TYPE, 
                        dta[!is.na(Actor_Group)]$Actor_Group)
chisq.test(platform_table)

# Cramers V
cramers_v <- sqrt(chisq$statistic / (sum(platform_table) * (min(dim(platform_table)) - 1)))

# Engagement efficiency by platform and actor group
platform_efficiency <- dta[!is.na(Actor_Group), .(
  Posts = .N,
  Total_Interactions = sum(INTERACTIONS, na.rm = TRUE),
  Efficiency = sum(INTERACTIONS, na.rm = TRUE) / .N
), by = .(Actor_Group, SOURCE_TYPE)]
```

**Output:** Stacked bar chart of platform distribution, heatmap of efficiency by platform × actor group, statistical association table

#### Analysis 4: Thematic Niche Analysis (H4)

Using topic assignments from the Map 2 STM model with 35 topics.

```r
# Topic prevalence by actor group
topic_prevalence <- doc_topics[!is.na(Actor_Group), lapply(.SD, mean), 
                               by = Actor_Group, 
                               .SDcols = paste0("Topic_", 1:35)]

# Jensen Shannon divergence
js_divergence <- function(p, q) {
  m <- 0.5 * (p + q)
  0.5 * sum(p * log(p/m), na.rm = TRUE) + 0.5 * sum(q * log(q/m), na.rm = TRUE)
}

# Topic engagement returns
topic_engagement <- doc_topics[, .(
  Mean_Engagement = mean(INTERACTIONS, na.rm = TRUE)
), by = Dominant_Topic][order(-Mean_Engagement)]

# Identify influencer vs institution dominant topics
topic_dominance <- topic_prevalence %>%
  pivot_longer(-Actor_Group) %>%
  pivot_wider(names_from = Actor_Group, values_from = value) %>%
  mutate(Dominance = Influencer - Institutional)
```

**Output:** Heatmap of topic × actor group prevalence, scatter plot of topic prevalence vs engagement, table of top topics by actor group

#### Analysis 5: Success Factor Modeling (H5)

```r
# Prepare influencer level dataset
influencer_success <- influencers[, .(
  Total_Interactions = sum(INTERACTIONS, na.rm = TRUE),
  Posts = .N,
  Platforms = uniqueN(SOURCE_TYPE),
  Mean_Followers = mean(FOLLOWERS_COUNT, na.rm = TRUE),
  Pct_Facebook = sum(SOURCE_TYPE == "facebook") / .N,
  Pct_Instagram = sum(SOURCE_TYPE == "instagram") / .N,
  Is_Priest = first(ACTOR_TYPE) == "Individual Priests",
  Is_Charismatic = first(ACTOR_TYPE) == "Charismatic Communities"
  # Add topic concentration measures from STM
), by = FROM]

# Multiple regression
model <- lm(log(Total_Interactions + 1) ~ 
              log(Posts) + Platforms + log(Mean_Followers + 1) + 
              Pct_Facebook + Pct_Instagram + Is_Priest + Is_Charismatic,
            data = influencer_success)

# Random forest for variable importance
rf_model <- randomForest(log(Total_Interactions + 1) ~ ., 
                         data = influencer_success[, -"FROM"])
importance(rf_model)
```

**Output:** Regression table with standardized coefficients, variable importance plot, partial dependence plots for key predictors

---

## 6. Expected Contributions

### 6.1 For Croatian Scientific Literature

1. **First systematic study of religious influencers in Croatia** using large scale quantitative data
2. **Introduction of attention economics framework** to Croatian media and communication research
3. **Empirical baseline** for understanding the Catholic digital space structure
4. **Methodological template** demonstrating social listening data analysis for Croatian researchers

### 6.2 For Church Communication Practice

1. **Evidence based assessment** of institutional communication effectiveness
2. **Platform strategy insights** identifying where attention returns are highest
3. **Thematic guidance** on content types that resonate with digital audiences
4. **Competitive landscape mapping** showing who captures attention and why

### 6.3 For International Scholarship

1. **Extension of influencer economy research** to nonprofit religious contexts
2. **Test of attention economics predictions** in non commercial media ecosystem
3. **Comparative case** from Catholic majority post socialist European country

---

## 7. Paper Structure

### Abstract (250 words)

### 1. Introduction (1500 words)
- Attention scarcity in religious digital communication
- Croatian Catholic digital space as research site
- Research questions and contribution preview

### 2. Theoretical Framework (2000 words)
- Attention economics foundations (Simon, Goldhaber, Davenport and Beck)
- Influencer economy and platform logics
- Institutional communication in digital environments
- Hypotheses derivation

### 3. Data and Methods (1500 words)
- DigiKat database description
- Actor classification system
- Variables and measures
- Analytical strategy

### 4. Results (3000 words)
- 4.1 Attention distribution among influencers (H1)
- 4.2 Influencer vs institutional comparison (H2)
- 4.3 Platform strategy analysis (H3)
- 4.4 Thematic niche differentiation (H4)
- 4.5 Success factor modeling (H5)

### 5. Discussion (2000 words)
- Summary of findings against hypotheses
- Theoretical implications for attention economics
- Practical implications for Catholic communication
- Limitations

### 6. Conclusion (500 words)

### References

### Appendix
- Full actor classification rules
- Topic model details
- Robustness checks

**Total target length:** 10,000 to 12,000 words

---

## 8. Tables and Figures Plan

| # | Type | Content |
|---|------|---------|
| T1 | Table | Corpus descriptive statistics |
| T2 | Table | Actor type distribution (sources, posts, engagement) |
| T3 | Table | Concentration metrics for influencer attention |
| T4 | Table | Engagement rate comparison (influencer vs institution) |
| T5 | Table | Statistical tests summary |
| T6 | Table | Platform distribution by actor group |
| T7 | Table | Top 10 influencers by engagement |
| T8 | Table | Topic prevalence by actor group |
| T9 | Table | Regression results for success factors |
| F1 | Figure | Lorenz curve of influencer attention inequality |
| F2 | Figure | Rank engagement plot (log log) with power law fit |
| F3 | Figure | Violin plot comparing engagement rates |
| F4 | Figure | Platform × actor group heatmap |
| F5 | Figure | Topic specialization comparison |
| F6 | Figure | Variable importance plot |

---

## 9. Timeline

| Phase | Duration | Activities |
|-------|----------|------------|
| 1 | 2 weeks | Data preparation and actor classification validation |
| 2 | 2 weeks | Core analyses (H1 to H4) |
| 3 | 1 week | Success factor modeling (H5) |
| 4 | 2 weeks | Writing results and methods |
| 5 | 2 weeks | Writing introduction, theory, discussion |
| 6 | 1 week | Revision and formatting |
| **Total** | **10 weeks** | |

---

## 10. Key References

Abidin, C. (2018). Internet Celebrity: Understanding Fame Online. Emerald Publishing.

Davenport, T. H., and Beck, J. C. (2001). The Attention Economy: Understanding the New Currency of Business. Harvard Business School Press.

Goldhaber, M. H. (1997). The attention economy and the net. First Monday, 2(4).

Khamis, S., Ang, L., and Welling, R. (2017). Self branding, micro celebrity and the rise of social media influencers. Celebrity Studies, 8(2), 191 to 208.

Simon, H. A. (1971). Designing organizations for an information rich world. In M. Greenberger (Ed.), Computers, Communications, and the Public Interest (pp. 37 to 72). Johns Hopkins Press.

van Dijck, J., Poell, T., and de Waal, M. (2018). The Platform Society: Public Values in a Connective World. Oxford University Press.

Webster, J. G. (2014). The Marketplace of Attention: How Audiences Take Shape in a Digital Age. MIT Press.

---

## 11. Data Requirements Checklist

Based on your available data, the following variables are needed:

| Variable | Status | Notes |
|----------|--------|-------|
| INTERACTIONS | ✓ Available | Primary DV |
| FOLLOWERS_COUNT | ✓ Available | For engagement rate normalization |
| SOURCE_TYPE | ✓ Available | Platform classification |
| FROM | ✓ Available | Source identifier |
| ACTOR_TYPE | ✓ Available | From classification system |
| DATE | ✓ Available | For temporal controls |
| Topic assignments | ✓ Available | From Map 2 STM model |
| REACH | ✓ Available | Secondary visibility measure |
| INFLUENCE_SCORE | ✓ Available | Determ metric for validation |

All required data appears available in your existing dataset and analyses.

---

## 12. Next Steps

Upon your approval of this proposal:

1. I can generate the complete Quarto document (.qmd) with all R code implementing the analyses
2. The document will follow the structure of your example file (attention_markets_complete_2.qmd)
3. Code will use your existing data path and classification system
4. Output will be ready to render to HTML, PDF, or Word

Do you want me to proceed with creating the full analysis document?
