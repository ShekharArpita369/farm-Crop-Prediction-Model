# Farm Crop Recommender (Maharashtra)

## Problem
Farmers need a shortlist of crops that suit their soil, weather and water. This project recommends the top 3 vegetables and top 3 fruits.

## Data
`maharashtra_veg_fruit_synthetic.csv`: 6,300 synthetic rows, 63 crops (40 vegetables, 23 fruits), 100 rows per crop.

| Column | Meaning (units assumed) |
|---|---|
| N, P, K | Nitrogen, phosphorus, potassium (kg/ha) |
| ph | Soil pH |
| temperature | °C |
| humidity | % |
| water_mm | Water in mm |
| soil_type | alluvial, black, laterite, red |
| season | kharif, rabi, summer, perennial |
| category | vegetable or fruit |
| label | Crop name |

**Source and generation method:** _add here_

## Method
1. Data checks and analysis charts.
2. Soil type is one-hot encoded; season filters the crops.
3. 80/20 split for each category.
4. Logistic Regression, Decision Tree, Random Forest and Gradient Boosting compared with 5-fold cross-validation (small fixed settings).
5. The best model (Random Forest for both) is tuned and then tested.
6. Confusion matrix, classification report, feature importance and noise test.

7. Village and district are required. The app gets that area's temperature, humidity and rainfall, and adds irrigation water.

## Results (test set)
| Group | Top-1 accuracy | Top-3 accuracy | Top-1 with 10% input noise |
|---|---|---|---|
| Vegetables | 81.9% | 97.9% | 63.1% |
| Fruits | 93.3% | 100.0% | 84.6% |

The test metrics are measured before the season filter is applied.

## How to run
1. Use Python 3.12.
2. `pip install -r requirements.txt`
3. Put the CSV in the same folder as the notebook.
4. Open `Farm_Crop_Recommender.ipynb` in Jupyter or VS Code and run all cells.

The run saves `crop_models.joblib` and opens the app. Weather lookup needs internet access.

## Limitations
- The data is synthetic, so the results do not show real farm accuracy.
- N, P, K and water_mm appear to describe crop needs, which differ from soil test readings.
- Soil type and soil test values are entered by the user, not detected from the village.
- Water above the largest value in the data is capped; waterlogging is not modelled.
- Market price, cost and time to harvest are not considered.
- The match % compares crops with each other; it is not a chance of success.

## Future work
- Validate with agricultural university or field data.
- Add profit factors.
- Deploy a live demo.

## Screenshots
_Add images here_

## Links
- Live demo: _add link_
- GitHub: _add link_

## Author
_Add your name and your contribution_
