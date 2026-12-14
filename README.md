# Used Car Price Predictor

Notebook: https://github.com/komilp13/used-car-price-predictor/blob/main/ridge_regression_only.ipynb

Data file: https://github.com/komilp13/used-car-price-predictor/blob/main/data/vehicles.csv

## Context

There are approximately 38.5 million used cars sold in the U.S. in 2026. This number will most likely increase as the U.S. population goes up. Therefore, it is very important for the used car dealerships to understand what makes a used car more desirable and have a suggested resale price predicted quickly.

## Overview

This is the purpose of this model. Using a dataset from Kaggle, we set out to determine which factors make a car more or less desirable, and thus, more or less expensive.

We will also use the *CRISP-DM* framework to work through the Kaggle dataset.

## Data Overview

There was a lot of analysis done on the source dataset. The data had missing data in key fields like: *odometer*, *condition*, *manufacturer*, etc. There were also zeros in fields like *odometer* and *price*. The following evaluation was done to the dataset:

- all records with **price = 0** can be dropped since that data cannot be used for training
- all records with **price between 1 and 999** can also be dropped because most car are typically not sold for that amount. Therefore, those records could be data capture error.
- all records with **price > 100k** can be removed because we want to evaluate the range for average buyers and anyting > 100k would be too high to afford for an average consumer.
- all records with **year < 1990** can be removed because those are probably too old and irrevelant for the anlaysis
- all records with **odometer > 300k** can be dropped because typically cars with that kind of mileage are not seen much
- also dropped the **id** and **VIN** columns since they do not provide any significance to the analysis

The data was also grouped by year (every decade) to see what the median price is for each group. The data was also grouped by mileage to see what the median price and year of the cars would be in those groups. This gave us a good idea of what kind of price to expect to support some of the decisions mentioned above.


## Data Preparation

![alt text](figures/price_distribution.png)

The following plot shows how the price data is right skewed. Analysis done on this data might produce biased results. By doing a *log('price')* on the price column would create a more symmetric distribution without affecting the underlying data.


![alt text](figures/age_odometer_vs_log_price.png)

These plots were an attempt to show how price correlates with the age of the cars and the odometer data. On the left plot, we can see that as the car ages, the price of the car varies a bit. The plot on the right shows the correlation of price to mileage. Here we can see that as the mileage increases, consumers will pay less for that vehicle. In both the plots, there are outliers where the price is higher as the vehicles age. This could be the result of older cars that are considered collector vehicles. These will be removed from our analysis since this skewes the data for an average consumer.

![alt text](figures/price_by_categorical_features.png)
These plots show the correlation of categorical features & price of the car.


## Modeling

The data was split into *training (80% of data)* and *testing (20% of data)*. *Linear Regression* was used to produce baseline. This provides us with a simple marker to see if multi-model regression would produce better results. For this, *Ridge* and *Laso* was used. Finally, all models were validated by using *5-fold cross-validation*.


## Evaluation

![alt text](figures/feature_importance.png)
In the plot above, we can see that the *age*, *mileage*, *number of cylinders*, and *fuel type* were the top most features which the consumers thought were important when they were looking for used cars.


## Deployment

The following would be communicated with the used car dealerships:

Based on 242,347 cleaned listings (model years 1990 to 2022, priced $1,000 to $100,000). A Lasso regression explains about 80% of the variation in (log) asking price; a typical listing is priced within about 18% of the model's estimate.

1. **Age is the biggest driver:** about **-6.7% per extra year**, other things equal. For a car at the average price of about $18,000, that is roughly $1,200 per year.
2. **Mileage is next:** about **-4.4% per extra 10,000 miles**, on top of the age effect (roughly $800 at the average price). Age and mileage together explain far more than any other feature.
3. **Engine, fuel and body type come third.** Compared with a 6-cylinder car, 8 cylinders sell for about **27% more** and 4 cylinders about **19% less**. Diesel asks about 80% more than gas (probably partly a stand-in for heavy-duty trucks). Against sedans, pickups ask about 35% more, trucks 44% and convertibles 41%; front-wheel drive asks about 21% less than 4-wheel drive.
4. **Brand still matters after age and mileage are accounted for.** Against Ford: Porsche about +87%, Lexus +44%, Toyota +29%; at the bottom Mercury -28%, Fiat -21%, Saturn -19%.
5. **Condition and title status matter a lot when they are bad.** Against "good": *fair* or *salvage* condition about **-38% to -39%**; excellent +11%, like new +9%. Against a clean title: rebuilt about -22%, salvage -27%.
6. **Location is a smaller effect:** roughly 5% to 14% (higher in Oregon, Montana and Washington; lower in Connecticut, Massachusetts and New Jersey than in California).
7. **Paint color has almost no effect** (spread within about 5%). Do not pay a premium for color.
