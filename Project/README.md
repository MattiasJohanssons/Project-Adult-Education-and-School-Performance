# Grades and Socioeconomics in Sweden

## Introduction
As Sweden is supposed to be an egalitarian society, different school results among the regions raise questions about equal opportunities. This project investigates whether the socioeconomic differences between municipalities in Sweden are related to school grades for ninth grade students. In particular, it analyses the relationship between the mean merit values and the share of adults of ages 40-59 with a higher education in each municipality. The age range 40-59 is chosen to capture adults who are most likely to have children who are currently in the ninth grade.

**Hypothesis:** Municipalities with a higher share of adults having higher education tend to have higher merit values among ninth grade students.

The goal of this project is to highligt systematic differences rather than induvidual performances by combining data from different sources to visualize patterns between municipalities. The project is intended for the **GENERAL PUBLIC and BCs STUDENTS**.

## Data
The data sources used for this project are:

- The csv-file `final_grade_year_9_2023.csv`
- Source: [Skolverket.se](https://www.skolverket.se/statistik-och-utvarderingar/statistik-om-forskola-och-skola/sok-statistik-om-forskola-skola-och-vuxenutbildning?sok=SokD&niva=K&omr=grbetyg&exp=138&lasar=2023&uttag=null)

- The API `scb_education_level_municipality_2023_raw.json`
- Source: [Statistiska Centralbyrån](https://www.statistikdatabasen.scb.se/pxweb/sv/ssd/START__HE__HE0000/HE0000Tab01/table/tableViewLayout1/)

- The xlsx file `residents_municipality_2023.xlsx`
- Source: [Statistiska Centralbyrån](https://www.scb.se/hitta-statistik/statistik-efter-amne/befolkning-och-levnadsforhallanden/befolkningens-sammansattning-och-utveckling/befolkningsstatistik/pong/tabell-och-diagram/folkmangd-och-befolkningsforandringar---helarsstatistik/folkmangd-i-riket-lan-och-kommuner-31-december-2023-och-befolkningsforandringar-2023/)

- The shp file `Kommun_Sweref99TM.shp`
 Source: [Statistiska Centralbyrån](https://www.scb.se/hitta-statistik/regional-statistik-och-kartor/regionala-indelningar/digitala-granser/)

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
```

*Variables:* \
**mean_merit:** Average final grades for students in ninth grade in each municipality. \
**high_ed_share:** Share of self sufficient adults aged 40-59 with a higher education for each municipality. \
**population_total:** Number of residents in each municipality. \
**students:** Number of students in ninth grade for each municipality. \
**all_subjects_share:** Share of students who met the grading criteria in all subjects \
**vocational_eligible_share:** Share of students eligible for vocational programs.\
**municipality_size:** The size of each municipality defined by the number of residents. \
- Small: < 15 000 residents
- Medium: 15 000 - 60 000 residents
- Large: > 60 000 residents

## Method
The data collected from `final_grade_year_9_2023.csv` includes the mean merits from both private schools, municipality-schools put together, which is the one chosen. All data sources was then cleaned, reformatted and merged using the matching municipality codes.

As the municipalities differ alot in size, the share of adults with higher education between 40-59 was used as a parameter rather than the number of adults.

Municipalities were also grouped by population size to further investigate wether the relationships differed between large, medium and small municipalites.

Descriptive statistics and visual methods such as scatterplots, linear regression and geographic maps was used to analyse the relationship between mean merit values and education level.

## Results

![Colour map of merits in Sweden 2023.](figures/map_of_merits_2023.png)
**Figure 1:** Map of Swedish municipalities coloured by every municiaplites mean merit score of ninth grade.

![Top 10 and bottom 10 municipalities by merit score.](figures/TopBottom10.png)
**Figure 2:** Barplot of the top 10 and bottom 10 municipalities by mean merit score. Each bar includes the share of adults having a higher education in their respetive municipality.

![alt text](figures/regression_all_municipality.png)
**Figure 3:**

![alt text](figures/regression_municipality_size.png)
**Figure 4:**

![alt text](figures/merit_quintiles.png)
**Figure 5:**

[text](data/df_final.csv)
**Table 1:**

