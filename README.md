# Cyclistic Bike-Share: How Members and Casual Riders Use Bikes Differently

**Google Data Analytics Certificate · Capstone Case Study**

An analysis of **6.2 million bike-share rides** (December 2025 – November 2026) to find out how annual members and casual riders use Cyclistic differently, and how to turn more casual riders into members.

![Cyclistic dashboard](Cyclistic_Overview.png)

🔗 **[Cyclcistic Overview](https://public.tableau.com/app/profile/eyoatham)** · 📄 **[Turning casual riders into members](Turning%20casual%20riders%20into%20members.pdf)** · 📓 **[Project Cyclistic Analysis](Project_Cyclistic.ipynb)**

### Background 

Cyclistic is a bike-share company in Chicago. The Director of Marketing, Lily Moreno, believes the company's future success depends on increasing the number of annual memberships.

### Business Task

How annual members and casual riders use Cyclistic bikes differently, so the marketing team can design a strategy to convert casual riders into members.


---

## The data

- **Source:** Divvy historical trip data (divvybikes.com/system-data), used as Cyclistic's data for this case study
- **Permission:** The data is publicly available from Divvy's System Data page and is provided for this case study as part of the Google Data Analytics Certificate.
- **Licensing:** The data is shared under the Divvy Data License Agreement. This analysis uses it only for learning and portfolio purposes.
- The 12 monthly CSV files are stored in one folder. First, find all the files:
- The combined data has **6,386,317 rows** and **13 columns**.
- The table uses about **3.1 GB** of memory, which this computer can is manage for any analysis.


### Cleaning log

| Step | Action | Rows removed | Rows remaining |
|---|---|---|---|
| 1 | Created a working copy (`df_clean`) | 0 | 6,386,317 |
| 2     | Converted ended_at to datetime and ride_id to text                                    | 0  | 6,386,317          |
| 3      | Removed 35 exact duplicate rides                                                                                       | 35   | 6,386,282                   |
| 4       | Removed 12 rides outside the analysis period                                                                                                                       | 12     | 6,386,270                          |
| 5        | Removed rides with no end location                                                                                                                                                                   | 5,166       | 6,381,104                                   |
| 6         | Checked text columns for inconsistent values (none found)                                                                                                                                                                                                    | 0           | 6,381,104                                            |
| 7          | Created new columns `ride_length`, `day_of_week`, `hour`, `month`                                                                                                                                                                                                                                                              | 0            | 6,381,104                                                     |
| 8           | Sorted rides by start time                                                                                                                                                                                                                                                                                                                                | 0             | 6,381,104                                                              |
| 9            | Removed rides under 1 minute or over 1 day                                                                                                                                                                                                                                                                                                                                                          | 159,445              | 6,221,659                                                                       |




---

## Key findings

1. **Casual riders take 27% longer rides.** Their median ride is 11.0 minutes vs 8.6 for members, and it grows to 12.7 minutes on weekends. The difference is statistically significant (Mann-Whitney U test, p < 0.001).
2. **Casual riders lean toward weekends; members ride on weekdays.** Saturday is the busiest day for casual riders, while members peak midweek.
3. **Members ride at commute times.** Member rides peak at 8 a.m. and 5 p.m. Casual riders have no morning rush and build up through the day to a single 5 p.m. peak, which means some of them already ride home from work.
4. **Casual riding is concentrated in summer.** Casual rides are 14.5× higher in their busiest month than in their quietest; members only 4.7×, because they ride all year.

**In short:** members use Cyclistic to **get somewhere**; casual riders use it **for leisure**.

---

## Recommendations

1. **Launch a spring membership campaign (March – May).** Promote memberships just before casual riding peaks in summer.
2. **Offer a weekend / leisure focused membership.** A lower-priced plan with perks for longer rides on Saturdays and Sundays.
3. **Target casual riders who already ride at commute times.** Show in-app offers after work that explain how much a membership saves on daily trips.

---

## Limitations and next steps

- The data has **no rider IDs**, so it can't show how often the same casual rider comes back.
- Pricing data was not available, so the savings of a membership could not be calculated.
- **Next step:** survey casual riders about why they haven't become members, and test the campaigns with an A/B test.

---

## Process

This project follows Google's six phases of data analysis:

**Ask → Prepare → Process → Analyze → Share → Act**

Every step, including the code, the cleaning decisions and the statistics, is documented in the [notebook](Project_Cyclistic.ipynb).

---

## Tools

| Tool | Used for |
|---|---|
| **Python** (pandas, NumPy, SciPy) | Combining, cleaning and analyzing 6.2M rows |
| **Seaborn / Matplotlib** | Charts inside the notebook |
| **Tableau Public** | Six charts and an interactive dashboard |
| **Google Slides** | The final presentation |

---

## Files in this repository

| File | What it is |
|---|---|
| `Project_Cyclistic.ipynb` | Full analysis: cleaning, analysis, charts and notes |
| `Cyclistic_Presentation.pdf` | 10-slide presentation for stakeholders |
| `dashboard.png` | Screenshot of the Tableau dashboard |
| `chart1` – `chart6` `.png` | Charts made with Seaborn |
| `tableau_*.csv` | Summary tables used to build the Tableau charts |

> The 12 raw Divvy CSV files are not included because of their size. They can be downloaded from the [Divvy trip data page](https://divvy-tripdata.s3.amazonaws.com/index.html).
🎓 [Google Data Analytics Professional Certificate (verified on Credly)](https://www.credly.com/badges/c02e770e-bfef-4f3d-bedd-089bcabdb6b9/public_url)
