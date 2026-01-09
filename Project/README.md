# Mattias Johansson - Project in Statistical Data Processing

# Adult Education and School Performance in Swedish Municipalities

## Introduction
As Sweden is supposed to be an egalitarian society, different school results among the regions raise questions about equal opportunities. This project investigates whether the socioeconomic differences between municipalities in Sweden are related to school grades for ninth grade students. In particular, it analyses the relationship between the mean merit values and the share of adults of ages 40-59 with a higher education in each municipality. The age range 40-59 is chosen to capture adults who are most likely to have children who are currently in the ninth grade.

**Hypothesis:** Municipalities with a higher share of adults having higher education tend to have higher merit values among ninth grade students.

The goal of this project is to highlight systematic differences rather than individual performances by combining data from different sources to visualize patterns between municipalities. The project is intended for bachelor students.

## Data
The data sources used for this project are:

- The csv-file `final_grade_year_9_2023.csv`
    - Source: [Skolverket.se](https://www.skolverket.se/statistik-och-utvarderingar/statistik-om-forskola-och-skola/sok-statistik-om-forskola-skola-och-vuxenutbildning?sok=SokD&niva=K&omr=grbetyg&exp=138&lasar=2023&uttag=null)

- The API `scb_education_level_municipality_2023_raw.json`
    - Source: [Statistiska Centralbyrån](https://www.statistikdatabasen.scb.se/pxweb/sv/ssd/START__HE__HE0000/HE0000Tab01/table/tableViewLayout1/)

- The xlsx file `residents_municipality_2023.xlsx`
    - Source: [Statistiska Centralbyrån](https://www.scb.se/hitta-statistik/statistik-efter-amne/befolkning-och-levnadsforhallanden/befolkningens-sammansattning-och-utveckling/befolkningsstatistik/pong/tabell-och-diagram/folkmangd-och-befolkningsforandringar---helarsstatistik/folkmangd-i-riket-lan-och-kommuner-31-december-2023-och-befolkningsforandringar-2023/)

- The shp file `Kommun_Sweref99TM.shp`
    - Source: [Statistiska Centralbyrån](https://www.scb.se/hitta-statistik/regional-statistik-och-kartor/regionala-indelningar/digitala-granser/)

- Cleaned and merged csv file `df_final.csv`

The followg code cell shows how the data is fetched.

```python
# --- Fetch the mean final grades for each municipality ---
df = pd.read_csv("data/final_grade_year_9_2023.csv",
                 sep = ";",
                 decimal = ",",
                 skiprows = 6,
                 skipfooter = 37,
                 engine = "python")

# --- Fetch the education level for each municipality ---
url = "https://api.scb.se/OV0104/v1/doris/sv/ssd/START/HE/HE0000/HE0000Tab01"

kommuner = ["0114","0115","0117", ..., "2584"]

query = {
    "query": [
        {
            "code": "Region",
            "selection": {
                "filter": "item",
                "values": kommuner
            }
        },
        {
            "code": "Kon",
            "selection": {
                "filter": "item",
                "values": ["1+2"]
            }
        },
        {
            "code": "Alder",
            "selection": {
                "filter": "item",
                "values": ["40-44", "45-49", "50-54", "55-59"]
            }
        },
        {
            "code": "Fodelseregion",
            "selection": {
                "filter": "item",
                "values": ["samt"]
            }
        },
        {
            "code": "UtbildningsNiva",
            "selection": {
                "filter": "item",
                "values": ["8"]
            }
        },
        {
            "code": "ContentsCode",
            "selection": {
                "filter": "item",
                "values": ["0000079G"]
            }
        },
        {
            "code": "Tid",
            "selection": {
                "filter": "item",
                "values": ["2023"]
            }
        }
    ],
    "response": {
        "format": "JSON"
    }
}

response = requests.post(url, json = query)
response.status_code

raw_data = response.json()

# Save it as a raw json file
with open("data/scb_education_level_municipality_2023_raw.json", "w", encoding="utf-8") as file:
    json.dump(raw_data, file, indent=2, ensure_ascii=False)

df_scb = pd.DataFrame(raw_data["data"])

# --- Fetch the number of residents for each municipality ---
df_residents = pd.read_excel("data/residents_municipality_2023.xlsx", skiprows=10, skipfooter=8)
df_residents = df_residents.iloc[:, :3]
df_residents.columns = ["municipality_code",
                        "municipality",
                        "population_total"]
                    
# --- Fetch the data for the Swedish map of municipalities ---
gdf_map = gpd.read_file("data/Kommun_Sweref99TM.shp")
```

<ins>Variables</ins>

**mean_merit:** Average final grades for students in ninth grade in each municipality.

**high_ed_share:** Share of self sufficient adults aged 40-59 with a higher education for each municipality.

**population_total:** Number of residents in each municipality.

**students:** Number of students in ninth grade for each municipality.

**all_subjects_share:** Share of students who met the grading criteria in all subjects.

**vocational_eligible_share:** Share of students eligible for vocational programs.

**municipality_size:** The size of each municipality defined by the number of residents.
    - Small: < 15 000 residents
    - Medium: 15 000 - 60 000 residents
    - Large: > 60 000 residents

## Method
The data collected from `final_grade_year_9_2023.csv` includes the mean merits from both private schools, municipality-schools put together, which is the one chosen. All data sources was then cleaned, reformatted and merged using the matching municipality codes, as shown in the code example below.

```python
# How the number-columns are cleaned and converted to numerics
df["mean_merit"] = pd.to_numeric(df["mean_merit"] \
                     .str.replace(r"[^0-9\.]", "", regex = True),
                      errors = "coerce")

# How different rows of ages are aggregated and grouped into one
df_scb = df_scb.groupby("municipality_code", as_index = False).agg(ages_40_to_59 = ("self_sufficient", "sum"))

# How the datasets are merged
df_merged = df_scb.merge(df).drop(columns = ["county_code", "school_provider"])
df_final = df_residents.merge(df_merged, on = ["municipality_code", "municipality"], how = "left")
gdf_map = gdf_map.merge(df_final)
```

As the municipalities differ alot in size, the share of adults with higher education between 40-59 was used as a parameter rather than the number of adults.

```python
df_final["high_ed_share"] = round((df_final["ages_40_to_59"] / df_final["population_total"]) * 100, 1)
```

Municipalities were also grouped by population size to further investigate whether the relationships differed between large, medium and small municipalities.

```python
df_final["municipality_size"] = pd.cut(df_final["population_total"],
                                       bins = [0, 15000, 60000, float("inf")],
                                       labels = ["Small", "Medium", "Large"])
```

Descriptive statistics and visual methods such as scatterplots, linear regression and geographic maps was used to analyse the relationship between mean merit values and education level.

See the [Jupyte Notebook](url) for further code

## Results

![Colour map of merits in Sweden 2023.](figures/map_of_merits_2023.png) \
**Figure 1:** Map of Swedish municipalities coloured by every municipality’s mean merit score in ninth grade (2023).


![Top 10 and bottom 10 municipalities by merit score.](figures/TopBottom10.png) \
**Figure 2:** Barplot of the top 10 and bottom 10 municipalities by mean merit score. Each bar includes the share of adults having a higher education in their respective municipality.


![Average merit score vs adults with higher education](figures/regression_all_municipality.png) \
**Figure 3:** Scatterplot and regression line of the average merit score for each municipality against the share of adults aged 40-59 with a higher education.


![Grouped average merit score vs adults with higher education](figures/regression_municipality_size.png) \
**Figure 4:** Scatterplot and regression line of the average merit score for each municipality against the share of adults aged 40-59 with a higher education. Each plot has been grouped into the category "Small", "Medium" and "Large".


![Average merit score in quintiles](figures/merit_quintiles.png) \
**Figure 5:** The quintiles of the average merit scores, with bars including the average share of adults aged 40–59 with higher education.


[Cleaned and merged dataframe](data/df_final.csv) \
**Table 1:** The final dataframe, cleaned and merged. \

Figure 1 shows an overview of how the average merit scores across Sweden differ, where we can see higher merit scores closer to larger cities such as Stockholm, Gothenburg and Malmö.

A clear pattern in higher education among adults and school performance across the municipalities is observed. Figure 2 illustrates large differences in the average merit scores between the highest and lowest performing municipalities, highlighting the differences in school results across the country.

Figure 3 shows a positive correlation between the share of adults aged 40-59 with a higher education and the average merit scores for students in the ninth grade. This correlation continues as the municipalities are grouped by the sizes small, medium and large, visualized in Figure 4. This indicates that the pattern persists throughout the different municipality sizes. However, the majority of the merit scores lies around 210-220 points, while the majority of the education levels lies between 5-10%.

The quintiles in Figure 5 are constructed based on municipalities’ mean merit scores. By studying these quintiles, it shows that as the merit scores stepwise increases, so does the educational level percentage. This further suggests that the education level of adults correlates with the merit scores of students in the ninth grade.

## Discussion
The analysis suggests that the municipalities having higher shares of adults aged 40-59 with higher education tend to have higher average merit scores among students in ninth grade, supporting the hypothesis stated in the introduction.

One important note is that, while there is a clear relationship between adults with higher education and ninth grade students average merit scores on a municipality level, the results do not imply a causal relationship at the individual level. There may be other factors, such as income, school resources, cultural differences among others, affecting these results. 

As the relationship between the education level and merit scores slightly varies, it is indicated that other factors may also affect the results. Figure 1 supports this by showing that the merit scores differs across the country.

There are some outliers not performing as expected given their education level among adults. These municipalities may be interesting to study further.

**Limitations:** The analysis only accounts for a single year, where taking many years into account may change the results. As the project only takes the average of each municipality, large variations within the municipalities may be hidden. Relevant factor such as income and school resources are not included.

## Conclusion
This project analyzed whether higher education among adults aged 40-59 is related to school performance among students in the ninth grade, on a municipality level. The results indicate a clear relationship between these variables, suggesting a socioeconomic gradient in school performance throughout the Swedish municipalities.

Municipalities with larger shares of adults having a higher education tend to have higher average merit scores among ninth grade students. This pattern continues across different municipality sizes and locations. Note however, that this analysis is based on aggregated data, meaning that it does not imply causal relationships at the individual level.