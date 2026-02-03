# Catholic Influencers and the Institutional Attention Deficit

## Attention Capture Strategies in Croatian Religious Digital Media

This repository contains the analysis code and supplementary materials for a research paper examining how Catholic influencers capture attention compared to institutional Church actors in the Croatian digital space.

**Part of the DigiKat Project (2025-2027)** mapping Croatian Catholic digital media.

## Working Paper

**[View the Full Analysis (Croatian)](https://lusiki.github.io/Katolicki_Influenceri/code/analysis_hr.html)**

The working paper presents complete results including:
- Attention inequality analysis among Catholic influencers
- Comparison of engagement rates between influencers and institutions
- Platform strategy analysis
- Thematic niche differentiation
- Success factor modeling

## Repository Structure

```
.
├── code/                    # R scripts and Quarto analysis documents
│   ├── analysis_hr.qmd     # Main analysis in Croatian (source)
│   ├── analysis_hr.html    # Rendered working paper
│   ├── analysis.qmd        # English version (source)
│   └── analysis.html       # English rendered version
├── figures/                 # Generated plots and visualizations
├── tables/                  # Generated tables (HTML/CSV)
├── docs/                    # Research proposal and supplementary documents
│   └── catholic_influencers_proposal.md
├── CLAUDE.md                # AI assistant instructions
├── README.md                # This file
├── LICENSE                  # MIT License
└── .gitignore
```

## Research Questions

1. **RQ1:** How does attention distribute between Catholic influencers and institutional actors?
2. **RQ2:** What platform strategies differentiate successful influencers from institutions?
3. **RQ3:** Do influencers and institutions occupy distinct thematic niches?
4. **RQ4:** What factors predict attention capture success among Catholic influencers?

## Key Findings

- Attention among influencers follows a power-law distribution with extreme concentration (Gini > 0.70)
- Influencers achieve significantly higher engagement rates than institutional communicators
- Platform strategies diverge significantly between actor categories
- Thematic specialization patterns reveal distinct niches for influencers vs. institutions

## Data

The analysis uses the DigiKat corpus (~600,000 posts, 2021-2024) collected from Croatian Catholic digital sources across web, Facebook, Instagram, YouTube, Twitter, forums, and Reddit. The raw data is not included in this repository due to size and licensing constraints.

**Actor classification:**
- **Influencer group:** Lay Influencers, Individual Priests, Charismatic Communities
- **Institutional group:** Institutional Official, Diocesan, Academic

## Methods

- Attention inequality: Gini coefficient, Lorenz curves, power law fitting
- Group comparison: Wilcoxon rank-sum, Kruskal-Wallis tests
- Platform strategy: Chi-square tests, Cramer's V
- Thematic analysis: Structural Topic Model (STM), Jensen-Shannon divergence
- Success factors: Multiple regression, random forest variable importance

## Requirements

R packages:

```r
install.packages(c(
  "tidyverse", "data.table", "scales", "ggplot2",
  "knitr", "kableExtra", "ineq", "viridis", "randomForest"
))
```

[Quarto](https://quarto.org/) is required to render the `.qmd` analysis documents.

## Reproduction

1. Clone this repository
2. Place the `merged_comprehensive.rds` data file in the path specified in `code/analysis_hr.qmd`
3. Open `code/analysis_hr.qmd` in RStudio
4. Render the document (`Ctrl+Shift+K` or `quarto render`)

## Author

Luka Sikic

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.

## Citation

If you use this code or findings, please cite:

> Sikic, L. (2025). Catholic Influencers and the Institutional Attention Deficit: Attention Capture Strategies in Croatian Religious Digital Media. *Working Paper*.

## Acknowledgments

This research is part of the DigiKat Project funded by [funding source]. We thank [acknowledgments] for their support.
