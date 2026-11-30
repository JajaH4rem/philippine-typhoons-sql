# Philippine typhoons, 1980 to 2024

969 storms, one SQLite table, six questions.

Each question below has the SQL that answers it and the result I got. Charts
were built in Power BI from the CSVs in `data/`.

---

## The data

`storms`, one row per tropical cyclone.

| Column        | Type    | Example                      |
| ------------- | ------- | ---------------------------- |
| `name`        | text    | HAIYAN                       |
| `year`        | integer | 2013                         |
| `month`       | text    | November                     |
| `month_num`   | integer | 11                           |
| `wind_kts`    | integer | 125 (empty for 274 storms) |
| `pressure_mb` | integer | 895 (empty for 199 storms) |
| `strength`    | text    | super typhoon                |
| `region`      | text    | Visayas                      |

**Source:** International Best Track Archive for Climate Stewardship (IBTrACS)
v04r01, from the US National Oceanic and Atmospheric Administration. Filtered to
storms that passed through Philippine waters. 969 storms, 1980 to 2024. Each
storm is labelled with one region, based on where it was strongest.

I live in South Luzon, near the sea. Storms are part of life here, and they feel
like they hit hard when they pass, so this was data I was curious about.

---

## 1. How many storms, and where do they go?

```sql
SELECT region, COUNT(*) AS storms
FROM storms
GROUP BY region
ORDER BY storms DESC;
```

| region      | storms |
| ----------- | ------ |
| North Luzon | 601    |
| Visayas     | 149    |
| South Luzon | 147    |
| Mindanao    | 72     |

North Luzon ranks first at 601, Visayas sits at second with 149, South Luzon
close behind at 147, and Mindanao last at 72. North Luzon alone takes more than
the other three combined.

---

## 2. Which months get the most storms?

```sql
SELECT month_num, month, COUNT(*) AS storms
FROM storms
GROUP BY month_num, month
ORDER BY storms DESC;
```

| month     | storms |
| --------- | ------ |
| August    | 170    |
| September | 156    |
| July      | 152    |
| October   | 137    |
| November  | 97     |
| June      | 81     |
| December  | 59     |
| May       | 48     |
| April     | 25     |
| January   | 16     |
| March     | 16     |
| February  | 12     |

August ranks first at 170, followed by September at 156 and July at 152. July to
October holds 615 of the 969 storms, around 63%. February is the quietest at 12.

---

## 3. Does Mindanao get its storms in the same months as the rest of the country?

```sql
SELECT month_num, month,
       SUM(CASE WHEN region = 'Mindanao' THEN 1 ELSE 0 END) AS mindanao,
       SUM(CASE WHEN region = 'Visayas'  THEN 1 ELSE 0 END) AS visayas
FROM storms
GROUP BY month_num, month
ORDER BY month_num;
```

| month     | Mindanao | Visayas |
| --------- | -------- | ------- |
| January   | 4        | 10      |
| February  | 7        | 3       |
| March     | 6        | 7       |
| April     | 5        | 11      |
| May       | 3        | 7       |
| June      | 4        | 10      |
| July      | 2        | 9       |
| August    | **1**    | 11      |
| September | 3        | 9       |
| October   | 8        | 22      |
| November  | **18**   | **26**  |
| December  | 11       | 24      |

![Storms per month, Mindanao and Visayas](images/storms-by-month-region.png)

**No.** On a national scale August is the busiest month at 170 storms. In
Mindanao August is the quietest at 1. Mindanao peaks in November at 18 and
December at 11.

The chart shows Visayas does the same thing. It sits between 3 and 11 for most
of the year, then jumps to 22 in October, 26 in November and 24 in December.

So this is not only a Mindanao pattern. Both southern regions get most of their
storms late in the year, while the national count peaks in August.

---

## 4. Was 2013, Yolanda's year, an unusual season?

```sql
-- 2013
SELECT COUNT(*) AS storms, ROUND(AVG(wind_kts), 1) AS avg_wind
FROM storms
WHERE year = 2013;

-- every other year, as a per-year baseline
SELECT ROUND(1.0 * COUNT(*) / COUNT(DISTINCT year), 1) AS storms_per_year,
       ROUND(AVG(wind_kts), 1) AS avg_wind
FROM storms
WHERE year != 2013;
```

|              | storms | avg wind (kts) |
| ------------ | ------ | -------------- |
| 2013         | 25     | 67.3           |
| typical year | 21.5   | 69.1           |

2013 had slightly more storms than a typical year and a slightly lower average
wind speed.

But two averages are not enough to say whether 2013 was normal. A difference of
3.5 storms only means something if I know how much the yearly count usually
moves. So I checked the range:

```sql
SELECT MIN(storms) AS fewest,
       MAX(storms) AS most,
       ROUND(AVG(storms), 1) AS average
FROM (SELECT year, COUNT(*) AS storms FROM storms GROUP BY year);
```

| fewest | most | average |
| ------ | ---- | ------- |
| 13     | 29   | 21.5    |

![Storms per year, 1980 to 2024](images/storms-per-year.png)

Storm counts fluctuate between 13 and 29 per year. Ranking every year by storm
count places 2013 as follows:

```sql
SELECT year, COUNT(*) AS storms
FROM storms
GROUP BY year
ORDER BY storms DESC;
```

The years around 2013 in that list:

| rank  | year     | storms |
| ----- | -------- | ------ |
| 5     | 1988     | 26     |
| 6     | 2018     | 25     |
| 7     | 2017     | 25     |
| **8** | **2013** | **25** |
| 9     | 1996     | 25     |
| 10    | 1995     | 25     |
| 11    | 2020     | 24     |

2013 sits 8th of 45 years, but five years had exactly 25 storms, so the rank is
arbitrary. 2013 is tied with 2018, 2017, 1996 and 1995.

2013, if we look at the table and its averages, gives the idea that it was not a
strong year. It had 25 storms, like other years also had, and the storms in this
year were also weaker than average. But 2013 is a year most Filipinos will not
claim as average or normal, because of Yolanda. The table says the season was
ordinary. One storm was not.

---

## 5. Which storms were strongest?

```sql
SELECT name, year, wind_kts, pressure_mb, region
FROM storms
WHERE wind_kts IS NOT NULL
ORDER BY wind_kts DESC
LIMIT 10;
```

| name    | year | wind_kts | region      |
| ------- | ---- | -------- | ----------- |
| MEGI    | 2010 | 125      | North Luzon |
| HAIYAN  | 2013 | 125      | Visayas     |
| ELSIE   | 1981 | 120      | North Luzon |
| ABBY    | 1983 | 120      | North Luzon |
| VANESSA | 1984 | 120      | South Luzon |

These are international names. PAGASA uses different Philippine names (Megi was
Juan, Haiyan was Yolanda), and this data has no column for them.

Megi in 2010 and Haiyan in 2013 tie at the top with 125 kts. The rest of the top
five are from the 1980s, so the strongest storms are not grouped in any one
period.

---

## 6. How much of the wind data is actually there?

This is the question I should have asked first.

```sql
SELECT region,
       COUNT(*)                AS storms,
       COUNT(wind_kts)         AS with_wind_data,
       ROUND(AVG(wind_kts), 1) AS avg_wind,
       ROUND(100.0 * (COUNT(*) - COUNT(wind_kts)) / COUNT(*), 1) AS pct_missing
FROM storms
GROUP BY region
ORDER BY avg_wind;
```

| region      | storms | with wind data | avg wind | % missing |
| ----------- | ------ | -------------- | -------- | --------- |
| Mindanao    | 72     | **13**         | 52.3     | **81.9**  |
| Visayas     | 149    | 81             | 65.6     | 45.6      |
| North Luzon | 601    | 495            | 69.8     | 17.6      |
| South Luzon | 147    | 106            | 69.8     | 27.9      |

![Storms with and without a wind reading, by region](images/missing-wind-by-region.png)

**Mindanao's average of 52.3 kts comes from only 13 storms, not 72.**

`AVG()` skips empty values, so the count and the average in the same row
describe different groups of storms.

Earlier I said "Mindanao gets the weakest storms." I had to take that back.
Two things could explain the low average, and my query cannot tell which:

1. Mindanao really does get weaker storms, or
2. Mindanao's storms were measured less often, so the 13 that were measured
   are not a fair sample.

Next, the same check over time:

```sql
SELECT year/10*10 AS decade,
       COUNT(*) AS total,
       SUM(CASE WHEN wind_kts IS NULL THEN 1 ELSE 0 END) AS missing,
       ROUND(100.0 * SUM(CASE WHEN wind_kts IS NULL THEN 1 ELSE 0 END) / COUNT(*), 1) AS pct_missing
FROM storms
GROUP BY decade
ORDER BY decade;
```

| decade | total | missing | % missing |
| ------ | ----- | ------- | --------- |
| 1980   | 233   | 70      | 30.0      |
| 1990   | 236   | 77      | 32.6      |
| 2000   | 199   | 50      | 25.1      |
| 2010   | 206   | 48      | 23.3      |
| 2020   | 95    | 29      | 30.5      |

Every decade is missing roughly the same amount, 23% to 33%. The regions are
not, ranging from 18% to 82%.

**So wind can be compared between decades, but not between regions.** When every
decade is missing about the same amount, the gaps affect them equally and the
comparison holds. Mindanao at 82% against North Luzon at 18% does not compare
like with like.

52.3, if we check the table honestly, is not reliable. The table has complete
rows, but each row's data can have a non-existing value (or a NULL), which means
our SQL can be honest, but what we get is not honest. Out of 72 rows, 59 have no
record of wind knots.

This is also the trigger point of the need to confirm the data before trusting
the average we get. A number can be correct and still mislead, if what's stored
in the row is mostly empty.

---

## What I'd do next

**Why Mindanao's wind data is missing.** 59 of 72 storms have no reading.
Finding out why would say whether the low average means anything.

**Charts.** Everything here is a table. A chart would show the Mindanao month
pattern much faster.

**Statistics.** SQL gave me the numbers. Checking if a difference is real and
not luck needs statistics, which is outside what SQL covers.

---

## What this data cannot show

**The region is a guess, not the real landing spot.** Each storm is assigned to
a region based on where it was at its strongest, not where it actually hit land.
A storm that was strongest out at sea and had weakened by the time it reached
land will be filed under the wrong place.

**28% of storms have no wind reading** (274 out of 969). Any average that uses
wind only covers the storms that were measured. For Mindanao that is 13 out of
72, so the Mindanao numbers are the weakest in the whole project.

**Nothing here measures damage.** No data on people, money or deaths.
"Strongest" means highest wind speed, which is not the same as most harmful.
Haiyan and Megi tie on wind speed, but the two are not remembered the same way.

**Storm names are international only.** The data has HAIYAN, not Yolanda, so
searching by the familiar name is not possible.

**2025 and 2026 are left out.** Those seasons are still being finalised and most
of their storms have no wind reading yet. Including them would make recent years
look weaker than they are.

**No test for whether a difference is real.** "Inside the normal range" is based
on the lowest, highest, and where 2013 ranks. Confirming it properly needs
statistics, which is outside what SQL covers.
