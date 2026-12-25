# Kdrama-EDA

Exploratory data analysis of a K-drama dataset in Google Colab using pandas, matplotlib, and seaborn.

## Overview
- Clean mixed date formats, duration values, "None"/quote artifacts in credits, and missing network values.
- Visualize numeric distributions (`multi_plot`) with mean, median, and mode lines.
- Analyze episode counts, content ratings, top directors/screenwriters, and catalog patterns over time.

## Key Findings & EDA Summary
- Most drama duration is **4200** (mode value), mean **2149.8** and median **1800**, and most dramas are around total episodes **16** mode, **12** median.
- Number of episodes aired on **Monday and Tuesday** is very high as compared to the weekend.
- Most dramas broadcast mostly on South Korean TV channels, with No. 1 being **Naver TV Cast**.
- Top directors with the most dramas are **Ahn Gil Ho** and **Kim Jung Min**, and similarly you can highlight top screenwriters by drama count and story or rewatch scores after cleaning co-writer strings.
- Most directors in the dataset have just **1 drama** (median = **1.0**), where scores swing widely from around **2 to 10**. As drama count rises from **4 to 9**, average scores tighten into a narrower range around the **7.67** median. Prolific directors like **Kim Hong Seon**, **Hong Jong Chan**, and **Kwak Jung Hwan** stay above the **7.67** line, while several others with **7 to 9** dramas sit slightly below it, and larger popularity bubbles appear across different output levels.
- In the heatmap, `story_score`, `acting_cast_score`, `music_score`, and `rewatch_value_score` all have strong positive correlations with each other and with `overall_score` (with `story_score` leading at **0.95**), while `pop` and `tot_eps` show negative correlations with scores and `year` and `duration` have weak linear links.

## Tools
- Google Colab, Python
- `pandas`, `numpy`
- `matplotlib`, `seaborn`
- `plotly` (`plotly.express`, `plotly.graph_objects`)

