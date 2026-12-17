# Zomato Data Analysis Project

Exploratory data analysis (EDA) of a Zomato restaurant dataset using Python. The project studies customer votes, ratings, restaurant types, online ordering, table booking and the approximate cost for two people.

## Objectives

- Inspect the structure and data types of the dataset
- Clean the rating field and simplify column names
- Check for missing values and duplicate records
- Compare restaurant types by votes, record count, rating and cost
- Examine how ratings relate to votes and online ordering

## Dataset

`Zomato_data.csv` has 148 rows and 7 columns.

| Column | Description |
|---|---|
| `Restaurant Name` | Name of the restaurant |
| `Online_Order` | Online ordering available (Yes/No) |
| `Book_Table` | Table booking available (Yes/No) |
| `Rate` | Rating in `x/5` format |
| `Votes` | Number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two people |
| `Listed_In(Type)` | Buffet, Cafes, Dining or other |

## Tools

Python, Jupyter Notebook, Pandas, NumPy, Matplotlib, Seaborn

## Project Files

```
├── Zomato_Analysis_Project.ipynb            # Analysis notebook
├── Zomato_data.csv                          # Dataset
├── Zomato_EDA_Report_Syed_Umair_Shah.pdf    # Project report
└── README.md
```

## How to Run

1. Install the libraries:
   ```bash
   pip install numpy pandas matplotlib seaborn notebook
   ```
2. Keep `Zomato_data.csv` in the same folder as the notebook.
3. Start Jupyter from that folder:
   ```bash
   jupyter notebook Zomato_Analysis_Project.ipynb
   ```
4. Run all cells from top to bottom.

## Data Cleaning

- Converted `Rate` from text (`4.1/5`) to a decimal number (`4.1`)
- Renamed `Approx_Cost(For Two People)` to `Approx_Cost` and `Listed_In(Type)` to `Type`
- Found no missing values and no fully duplicated rows

## Questions Answered

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between ratings and votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type do most customers order from?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two?
9. Which order mode, online or offline, gets better ratings?
10. Which restaurant types have more records without online ordering?

## Key Findings

| Type | Records | Total votes | Mean rating | Mean cost for two |
|---|---:|---:|---:|---:|
| Dining | 110 | 20,363 | 3.57 | 357.27 |
| Cafes | 23 | 6,434 | 3.77 | 545.65 |
| other | 8 | 9,367 | 3.91 | 668.75 |
| Buffet | 7 | 3,028 | 3.84 | 671.43 |

- Dining is the largest category (74.3% of records) and has the most total votes.
- "other" has the highest mean rating and the most votes per record, but only 8 records.
- Only 8 records (5.4%) offer table booking.
- Empire Restaurant has the most votes (4,884), followed by Meghana Foods (4,401).
- Restaurants with online ordering have a higher median rating (about 3.9 against 3.4).

## Limitations

- The sample is small and may not represent all Zomato restaurants.
- There is no order data, so votes are only an indicator of customer engagement.
- The relationships shown are associations and do not prove cause and effect.

## Author

**Syed Umair Shah**
B.Sc. Mathematics, 5th Semester
Raza Degree College
