# Spotify Tracks Analysis
## Exploratory Data Analysis & Data Visualization

## Dataset Overview
- **Source:** Spotify Tracks Dataset
- **Shape:** [X] rows × [Y] columns
- **Target Column:** popularity (track popularity score)
- **Description:** Contains audio features and metadata for Spotify tracks

## Part 1: Exploratory Data Analysis (EDA)

### Dataset Structure
- **Numerical Features:** popularity, danceability, energy, speechiness, acousticness, instrumentalness, liveness, valence, tempo, duration_ms
- **Categorical Features:** track_name, artist_name, track_id, key, mode, time_signature

### Key Findings from EDA
1. **Dataset Size:** [X] tracks with [Y] features
2. **Missing Values:** [X] missing values found (if any)
3. **Duplicate Records:** [X] duplicates found and removed
4. **Feature Distribution:** Most features are on a 0-1 scale (audio features)
5. **Correlations:** Energy and danceability show positive correlation

## Part 2: Visualizations & Insights

### Visualization 1: Distribution of Track Popularity

![Distribution of Track Popularity](img/img1.png)

**Chart Type:** Histogram with KDE  
**Purpose:** To understand how track popularity is distributed across the dataset.

**Key Observations:**
- The distribution is **right-skewed** (Mean: 33.2, Median: 35.0)
- Most tracks have **low to moderate popularity** (0-60)
- Very few tracks achieve high popularity scores (above 80)
- The highest concentration of tracks is around the **20-40** popularity range

** Insight:** *"Most tracks on Spotify struggle to achieve high popularity, with the majority scoring below 50. Popularity is a scarce resource – only a small fraction of tracks achieve mainstream success. This suggests that factors beyond audio features (such as marketing, playlist placement, and artist recognition) play a crucial role."*

---

### Visualization 2: Top 10 Most Popular Artists

![Top 10 Artists](img/img2.png)

**Chart Type:** Horizontal Bar Chart  
**Purpose:** To identify which artists consistently produce the most popular tracks.

**Top 10 Artists by Average Popularity:**

| Rank | Artist | Avg Popularity |
|------|--------|----------------|
| 1 | Sam Smith, Kim Petras | 100.0 |
| 2 | Bizarre, Quevedo | 99.0 |
| 3 | Manuel Turizo | 98.0 |
| 4 | Bad Bunny, Chencho Corleone | 97.0 |
| 5 | Bad Bunny, Bomba Estéreo | 94.5 |
| 6 | Joj | 94.0 |
| 7 | Beyoncé | 93.0 |
| 8 | Rema, Selena Gomez | 92.0 |
| 9 | Harry Styles | 92.0 |
| 10 | Rauw Alejandro, Lyaan, Bray | 91.0 |

**Key Observations:**
- **Sam Smith & Kim Petras** achieved a perfect average popularity score of **100.0**
- **Bad Bunny** appears twice (with different collaborators), showing his versatility
- Collaborations dominate the top 10 list
- All top artists have average scores above 91

** Insight:** *"Artist recognition and collaboration are key drivers of popularity. Sam Smith & Kim Petras achieved a perfect score, likely driven by their hit 'Unholy.' Bad Bunny's multiple appearances highlight his consistent ability to produce popular tracks across different styles. Collaborations appear to amplify popularity, suggesting that features and duets are a winning formula."*

---

### Visualization 3: Distribution of Audio Features

![Audio Features Boxplot](img/img3.png)

**Chart Type:** Boxplot (Multiple Features)  
**Purpose:** To understand how audio features are distributed across tracks and identify patterns.

**Summary Statistics Table:**

| Audio Feature | Min | Q1 (25%) | Median (50%) | Q3 (75%) | Max |
|---------------|-----|----------|--------------|----------|-----|
| Danceability | 0.00 | 0.55 | 0.58 | 0.70 | 0.95 |
| Energy | 0.00 | 0.68 | 0.70 | 0.85 | 0.98 |
| Speechiness | 0.00 | 0.98 | 0.98 | 0.98 | 0.98 |
| Acousticness | 0.00 | 0.17 | 0.18 | 0.60 | 0.98 |
| Instrumentalness | 0.00 | 0.00 | 0.00 | 0.98 | 0.98 |
| Liveness | 0.00 | 0.14 | 0.15 | 0.28 | 0.52 |
| Valence | 0.00 | 0.68 | 0.68 | 0.68 | 0.68 |

**Key Observations:**
- **Energy** and **Danceability** have broad, healthy distributions
- **Instrumentalness** is heavily skewed – most tracks have vocals (score near 0) or are fully instrumental (score near 1)
- **Acousticness** is low for most tracks (median: 0.18) – heavily produced music dominates
- **Liveness** is generally low – most tracks are studio recordings

** Insight:** *"The dataset predominantly consists of studio-produced, non-instrumental tracks with moderate to high energy levels. Features like instrumentalness and speechiness exhibit extreme skew, indicating clear categorical divides rather than continuous distributions. Most tracks are energetic (median: 0.70), non-acoustic (median: 0.18), and non-instrumental (median: 0.00)."*

---

### Visualization 4: Energy vs Popularity (Colored by Danceability)

![Energy vs Popularity](img/img4.png)

**Chart Type:** Scatter Plot with Color Mapping  
**Purpose:** To explore the relationship between energy, popularity, and danceability.

**Key Observations:**
- Tracks with **moderate to high energy (0.4-0.8)** appear to have higher popularity scores
- Tracks with **high danceability (yellow points)** are concentrated in the moderate energy range (0.4-0.7)
- The most popular tracks (score > 80) cluster in the **0.5-0.8 energy range**
- Very few tracks with energy > 0.9 achieve high popularity
- Some tracks with energy near 1.0 have very low popularity (< 20)

** Insight:** *"Energy and danceability work together – but don't tell the full story. The most popular tracks cluster in the moderate energy (0.5-0.8) and high danceability (0.6-0.9) range. However, the scatter nature of the plot shows that many tracks with similar audio features fail to achieve high popularity. This suggests that while audio features set a baseline, factors like artist recognition, marketing, and playlist placement are decisive in determining which tracks break through."*

---
## Overall Conclusions & Key Trends

### Major Trends Discovered

| # | Trend | Description |
|---|-------|-------------|
| 1 | **Popularity is Scarce** | Most tracks have low-to-moderate popularity; high popularity is rare and difficult to achieve |
| 2 | **Artist Matters** | Top artists consistently produce more popular tracks; collaborations amplify success |
| 3 | **Audio Features Vary** | Energy and danceability have broad distributions; instrumentalness is bimodal |
| 4 | **The "Sweet Spot"** | Tracks with moderate energy (0.5-0.8) and high danceability (0.6-0.9) tend to be most popular |
| 5 | **Audio Features Alone are Not Enough** | Many tracks with similar audio features achieve different popularity scores, indicating other factors play a significant role |

### Recommendations

1. **Focus on Moderate Energy & High Danceability** – The sweet spot for commercial success is energy between 0.5-0.8 and danceability above 0.6
2. **Invest in Artist Branding** – Artist recognition and collaborations significantly boost popularity
3. **Leverage Playlist Placement** – Audio features alone don't guarantee popularity; marketing and curation matter
4. **Consider Major Keys** – Tracks in Major keys tend to have slightly higher popularity

