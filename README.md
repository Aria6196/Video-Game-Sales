# Video Game Sales Market Analysis (1980 - 2016)

## Executive Summary
This analysis explores historical trends in the global video game market using a dataset spanning from 1980 to 2016. Key findings reveal:

- **Market Peak:** Late 2000s, driven primarily by the Nintendo Wii and DS platforms and the Action and Sports genres.  
- **Decline Post-2010:** Indicates a shift toward digital distribution and mobile gaming (underrepresented in this dataset).  
- **Strategic Focus:** Future releases should prioritize Action and Sports genres, while recognizing North America's continued dominance in physical retail sales.

---

## 1. Data Preparation and Cleaning

- **Missing Values:**  
  - Dropped 271 rows with missing `Year` data for accurate time-series analysis.  
  - Imputed missing `Publisher` values with `'Unknown'`.

- **Data Types:**  
  - Converted `Year` from float to integer for accurate grouping.

- **Feature Engineering:**  
  - Created a new column, `Non_US_Sales`, to analyze sales outside the dominant North American market.

---

## 2. Global and Time-Series Trends

### Market Peak Analysis
- **Peak Release Year:** 2009 – 1,431 new game releases.  
- **Peak Sales Year:** 2008 – total global sales volume peaked, suggesting 2009's releases faced a declining market.

### Regional Sales Comparison (NA vs. EU)
- **Dominance:** North American (NA) sales consistently surpassed European (EU) sales.  
- **Decline:** Both regions peaked around 2008-2009 and then declined sharply, indicating a global shift from physical retail.

---

## 3. Platform and Game Performance

### Top 10 Best-Selling Games
- Dominated by Nintendo titles and bundled console games.
- **Top Game:** Wii Sports (Wii) – 82.74 million units sold.  
- Highlights Nintendo's success with broad, family-friendly titles.

### Top Platforms by Number of Releases
| Platform | Number of Releases |
|----------|-----------------|
| DS       | 2,133           |
| PS2      | 2,127           |

- Confirms PlayStation 2 and Nintendo DS as the most prolific platforms in terms of developer support and game catalog size.

### Genre Performance
| Rank | Genre   | Global Sales (Millions) | Key Regional Dominance |
|------|--------|------------------------|----------------------|
| 1    | Action | 1,722.97               | North America, Europe |
| 2    | Sports | 1,309.28               | North America, Europe |
| 3    | Shooter| 1,026.23               | North America, Europe |

- **Japan's Preference:** Role-Playing and Action genres dominate, indicating cultural differences in gaming trends.

---

## 4. Publisher Analysis

### Total Global Sales
| Publisher      | Global Sales (Millions) |
|----------------|------------------------|
| Nintendo       | 1,784.43               |
| Electronic Arts| 1,093.39               |
| Activision     | 721.41                 |

- Nintendo leads historically in total sales.

### Publisher Efficiency (Average Sales per Title)
| Rank | Publisher | Avg Global Sales per Title (Millions) | Insight |
|------|----------|--------------------------------------|--------|
| 1    | Palcom   | 4.17                                 | High efficiency from few successful titles |
| 2    | Red Orb  | 2.62                                 | Similar to Palcom; driven by major hit(s) |
| 3    | Nintendo | 2.56                                 | Major publisher with consistent success across a large catalog |

- Small publishers can achieve high efficiency with a few blockbusters, but Nintendo demonstrates consistent quality and market dominance.

---

## Conclusion and Recommendations

1. **Invest in Core Genres:** Action, Sports, and Shooter genres offer the safest global investment, particularly in Western markets.  
2. **Acknowledge Regional Nuance:** For Japan, focus on Role-Playing and Platform mechanics.  
3. **Address Post-2010 Shift:** The decline in physical sales post-2009 highlights the need to explore digital and mobile distribution channels.  
4. **Target High-Efficiency Platforms:** Wii and DS success indicates that innovative control schemes and broad audience appeal can drive market disruption and high sales volume.
