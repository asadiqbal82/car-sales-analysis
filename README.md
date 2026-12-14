# Exploring Car Sales Data

A small Python project where I look at car sales data and answer simple questions with pandas.

## Data
Dataset: "Car sales" on Kaggle, by GaganBhatia
https://www.kaggle.com/datasets/gagandeep16/car-sales

File: `Car_sales.csv`. It is also in this repository, so you can download it from here.

Credit: The dataset was shared on Kaggle by GaganBhatia. The Kaggle page says the data was taken from Analytixlabs.

License: The data is under the CC0 Public Domain license. My code is under Apache 2.0.

I used the file `Car_sales.csv` (CC0 Public Domain). It is also in this repository.

## Questions I answered
1. How many car models and companies are there?
2. Which companies have the most models?
3. Which cars sold the most?
4. Which cars are the most expensive?
5. Which companies sold the most cars in total?
6. How many cars are Passenger and how many are Car type?

## Results

**Cars and companies**
| | Count |
|---|---|
| Total car models | 157 |
| Total companies | 30 |

**Top 10 companies (number of models)**
| Company | Models |
|---|---|
| Ford | 11 |
| Dodge | 11 |
| Chevrolet | 9 |
| Mercedes-B | 9 |
| Toyota | 9 |
| Chrysler | 7 |
| Mitsubishi | 7 |
| Nissan | 7 |
| Mercury | 6 |
| Oldsmobile | 6 |

**Top 5 best selling cars (sales in thousands)**
| Company | Model | Sales_in_thousands |
|---|---|---|
| Ford | F-Series | 540.561 |
| Ford | Explorer | 276.747 |
| Toyota | Camry | 247.994 |
| Ford | Taurus | 245.815 |
| Honda | Accord | 230.902 |

**Top 5 most expensive cars (price in thousands)**
| Company | Model | Price_in_thousands |
|---|---|---|
| Mercedes-B | CL500 | 85.500 |
| Mercedes-B | SL-Class | 82.600 |
| Porsche | Carrera Cabrio | 74.970 |
| Porsche | Carrera Coupe | 71.020 |
| Dodge | Viper | 69.725 |

**Top 5 companies by total sales (in thousands)**
| Company | Sales_in_thousands |
|---|---|
| Ford | 2022.635 |
| Dodge | 910.149 |
| Toyota | 740.205 |
| Honda | 592.674 |
| Chevrolet | 554.365 |

**Vehicle type**
| Vehicle_type | Count |
|---|---|
| Passenger | 116 |
| Car | 41 |

## What I learned
- Load a CSV file with `pd.read_csv`
- Count unique values with `nunique`
- Count values with `value_counts`
- Sort a table with `sort_values`
- Find a total for each group with `groupby` and `sum`

## How to run
1. Download `Car_sales.csv` from this repository or from the Kaggle link above.
2. Open the notebook in Google Colab.
3. Upload `Car_sales.csv` in the Files panel.
4. Click **Runtime > Run all**.

## Tools
Python, pandas, Google Colab
