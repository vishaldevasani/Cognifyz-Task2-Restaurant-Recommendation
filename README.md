# Restaurant Recommendation System

Task 2 of the Cognifyz Machine Learning Internship.

## Project Overview

This project implements a content-based restaurant recommendation system. Given a set of user preferences (city, cuisine, price range, online delivery availability, and table booking availability), the system filters and ranks restaurants from a real-world dataset and returns the top 10 matches.

## Objective

To build a recommendation system that uses restaurant attributes rather than user rating history to suggest restaurants, and to rank the matching restaurants by aggregate rating and number of votes.

## Dataset

The project uses `Dataset.csv`, a restaurant listing dataset containing 9,551 restaurants across 141 cities, with attributes including cuisine, location, price range, average cost for two, online delivery availability, table booking availability, aggregate rating, and votes.

The dataset must be placed at `data/Dataset.csv` before running the notebook. It is not included in this repository (see `.gitignore`); the notebook will raise a clear error if the file is missing.

## Technologies

- Python 3
- Jupyter Notebook

## Libraries

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- pickle

## Folder Structure

```
Task2/
│
├── data/
│   └── Dataset.csv
│
├── notebooks/
│   └── Task2_Restaurant_Recommendation_System.ipynb
│
├── recommendation_system/
│   ├── recommender.pkl
│   └── encoders.pkl
│
├── graphs/
├── screenshots/
│
├── README.md
├── Report_Task2.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

## Installation

1. Clone or download this repository.
2. Place `Dataset.csv` inside the `data/` folder.
3. Install dependencies:

```
pip install -r requirements.txt
```

## How to Run

1. Open a terminal in the project root.
2. Launch Jupyter Notebook:

```
jupyter notebook notebooks/Task2_Restaurant_Recommendation_System.ipynb
```

3. Run all cells from top to bottom. The notebook will load the dataset, perform cleaning and exploratory analysis, build the recommender, run test cases, and save the trained recommender to `recommendation_system/`.

## Example Usage

```python
recommender.recommend(
    city="Hyderabad",
    cuisine="North Indian",
    price_range=3,
    online_delivery="No",
    table_booking="No",
)
```

This returns up to 10 restaurants matching the given preferences, sorted by aggregate rating and then by votes.

## Results

The recommender was tested against five distinct preference combinations spanning different cities, cuisines, and price ranges. All test cases returned relevant, correctly ranked results. Full outputs and supporting exploratory analysis are available in the notebook.

## Future Improvements

- Add a fallback that relaxes filters (for example, price range) when no exact match is found.
- Introduce a similarity score based on encoded features to support "closest match" recommendations.
- Expand the dataset to cover more cities and more recent restaurant listings.
