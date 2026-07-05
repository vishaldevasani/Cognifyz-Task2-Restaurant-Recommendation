# Project Report: Restaurant Recommendation System

**Cognifyz Machine Learning Internship — Task 2**

## 1. Introduction

Online restaurant platforms typically list far more restaurants than a user can reasonably browse manually. This project addresses that problem by building a content-based recommendation system that narrows down restaurant listings to a small, ranked set based on preferences the user provides directly, rather than relying on a history of past interactions.

## 2. Objective

The goal of this project is to build a system that:

- Accepts user preferences for city, cuisine, price range, online delivery, and table booking.
- Filters the restaurant dataset according to these preferences.
- Ranks matching restaurants by aggregate rating and votes.
- Returns the top 10 recommendations with key details for each restaurant.

## 3. Dataset Description

The dataset contains 9,551 restaurant records across 141 cities, with the following relevant columns: Restaurant Name, City, Cuisines, Average Cost for two, Price range, Has Table booking, Has Online delivery, Aggregate rating, and Votes. The data is heavily concentrated in the National Capital Region of India (New Delhi, Gurgaon, Noida, Faridabad), with the remaining cities represented in smaller numbers.

## 4. Data Cleaning

The `Cuisines` column contained a small number of missing values, which were filled with "Not Specified" rather than dropped, to preserve otherwise complete restaurant records. Duplicate rows were checked and removed where present. The `Has Table booking` and `Has Online delivery` columns, originally stored as Yes/No text, were converted into binary (1/0) columns to support filtering and correlation analysis. A `Primary Cuisine` column was derived from the first cuisine listed in the `Cuisines` field to simplify cuisine-based grouping, while the original multi-cuisine field was retained for matching purposes.

## 5. Exploratory Data Analysis

Exploratory analysis was performed to understand the shape of the dataset before building the recommender:

- **Restaurants by City** — restaurant counts are dominated by New Delhi, followed by Gurgaon and Noida, confirming the dataset's regional concentration.
- **Top 15 Cuisines** — North Indian is the most frequent primary cuisine, followed by Chinese, Fast Food, Bakery, and Cafe.
- **Price Range Distribution** — most restaurants fall in the lowest price range, with progressively fewer restaurants in higher price tiers.
- **Aggregate Rating Distribution** — ratings cluster between 3.0 and 4.0 for restaurants that have received enough votes to be rated.
- **Online Delivery and Table Booking Distributions** — both services are offered by a minority of restaurants, with table booking being the less common of the two.
- **Top Rated Cities** — after filtering for restaurants with a meaningful number of votes, some smaller cities show higher average ratings, though this is based on far fewer restaurants than the NCR cities.
- **Correlation Heatmap** — price range and average cost for two are strongly correlated, as expected, while aggregate rating shows only a weak relationship with price and votes.

## 6. Feature Engineering

The features selected for the recommendation system are: City, Primary Cuisine, full Cuisines text, Price Range, Aggregate Rating, Votes, Average Cost for Two, and the binary online delivery and table booking flags. City and Primary Cuisine were label-encoded to provide numeric representations for potential future extensions. Cuisine matching during recommendation uses substring search against the full Cuisines field so that restaurants with multiple listed cuisines are still correctly matched.

## 7. Recommendation Methodology

The system uses a content-based filtering approach implemented as a `RestaurantRecommender` class. Given a set of preferences, it filters the dataset by city (exact match), cuisine (substring match against the full cuisines list), price range (exact match), online delivery (binary match), and table booking (binary match). Matching restaurants are then sorted by aggregate rating in descending order, with votes as the tie-breaker, and the top 10 results are returned. This approach was chosen over collaborative filtering because the dataset does not contain user-level interaction history, only restaurant-level attributes.

## 8. Testing

The recommender was tested against five distinct preference combinations covering different cities (Hyderabad, New Delhi, Gurgaon, Noida, Faridabad), cuisines, price ranges, and service availability settings. Each combination was verified against the dataset beforehand to confirm that matching restaurants exist. All five test cases returned relevant, correctly ranked results, with result counts varying naturally based on how common each combination is within the dataset.

## 9. Results

The recommendation system consistently returns restaurants that satisfy all specified filters, ordered by aggregate rating and votes. Testing across multiple cities confirmed the filtering and ranking logic behaves correctly regardless of the specific preference combination supplied.

## 10. Conclusion

This project demonstrates a working content-based recommendation system built entirely from restaurant attributes. It performs reliably for combinations of preferences that exist in the dataset, though it depends on the underlying data being representative, particularly for cities outside the NCR region where fewer restaurants are listed.

## 11. Future Scope

- Add a fallback mechanism to relax filters when no restaurants match all preferences exactly.
- Introduce similarity-based scoring using the encoded features to support approximate matches.
- Extend the system to a larger, more geographically diverse, and more recent dataset.
