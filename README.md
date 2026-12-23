# Farm Crop Recommender (Maharashtra)
 
Farm Crop Recommender is a machine learning app for Maharashtra that suggests the top 3 vegetables and top 3 fruits using soil nutrients, pH, soil type, water, weather and season. Built with Python, Random Forest and Gradio, with temperature and humidity lookup from Open-Meteo. Uses synthetic data.
 
## Features
 
### Crop recommendation
- Shows the top 3 vegetables (from 40) and top 3 fruits (from 23), using a separate model for each
- Gives a match percentage for each crop, comparing it with the other crops
 
### Weather lookup (Open-Meteo)
- Type a village or town in India and click **Fill weather** (optional)
- The place is located with the [Open-Meteo](https://open-meteo.com/) geocoding service
- Average temperature and humidity are filled in from the last completed season: kharif (June to September), rabi (October to February) or summer (March to May)
- This is past weather data, not a live reading or a forecast
- Values can be edited, and a message appears if the lookup fails
 
### Season filter
- Removes crops not listed for the chosen season, keeping year-round crops
 
### Crop notes
- Shows which of your values are above or below each suggested crop's usual range
 
### Input checks
- Rejects missing or impossible values, such as pH above 14
- Warns when a value is outside the range of the training data
 
### Web interface
- Built with Gradio, with dropdowns for season and soil type and number boxes for soil, water and weather values
 
## Data
The notebook uses `maharashtra_veg_fruit_synthetic.csv`: 6,300 rows, 63 crops, 100 rows per crop.
 
This repository has `maharashtra_crop_dataset_expanded_categorized.csv`, an expanded file with 7,100 rows and 71 crops. Its 6,300 rows marked `existing_dataset` reproduce the results below. Create the notebook's input file with:
 
```bash
python -c "import pandas as pd; d=pd.read_csv('maharashtra_crop_dataset_expanded_categorized.csv'); d[d.record_origin=='existing_dataset'].drop(columns=['record_origin','subtype']).to_csv('maharashtra_veg_fruit_synthetic.csv', index=False)"
```
 
The other 800 rows (`synthetic_proxy_sample`, 8 extra crops) are not used: they include many exact duplicates, which would leak between training and test data.
 
| Column | Meaning (units assumed) |
|---|---|
| `N`, `P`, `K` | Nitrogen, phosphorus, potassium (kg/ha) |
| `ph` | Soil pH |
| `temperature` | °C |
| `humidity` | % |
| `water_mm` | Water in mm |
| `soil_type` | alluvial, black, laterite, red |
| `season` | kharif, rabi, summer, perennial |
| `category` | vegetable or fruit |
| `label` | Crop name |
 
## Method
1. Data checks and charts.
2. Soil type is one-hot encoded. Season is not a model input; it filters the results.
3. 80/20 stratified split for each category.
4. Logistic Regression, Decision Tree, Random Forest and Gradient Boosting are compared with 5-fold cross-validation.
5. The best model (Random Forest for both) is tuned, then tested.
6. Evaluation: confusion matrix, classification report, permutation importance and a noise test.
 
## Results
 
**Cross-validation accuracy (training data, before tuning)**
 
| Model | Vegetables | Fruits |
|---|---|---|
| Logistic Regression | 77.4% | 86.1% |
| Decision Tree | 71.9% | 86.8% |
| **Random Forest** | **80.5%** | **92.4%** |
| Gradient Boosting | 78.8% | 91.3% |
 
**Test set (tuned Random Forest)**
 
| Group | Top-1 accuracy | Top-3 accuracy | Top-1 with 10% input noise |
|---|---|---|---|
| Vegetables | 81.9% | 97.9% | 63.1% |
| Fruits | 93.3% | 100.0% | 84.6% |
 
Test metrics are measured before the season filter is applied.
 
## Screenshots
 
### 1. Crops per category and rows per season
<img width="1472" height="480" alt="01-crops-and-seasons" src="https://github.com/user-attachments/assets/42a0fb2d-6b6f-4f2d-a259-1f3d25a5e3c8" />

 
### 2. Value distributions: N, P, K, pH, temperature, humidity
<img width="1438" height="622" alt="02-value-distributions" src="https://github.com/user-attachments/assets/ba06456d-25ad-4332-bb7d-28dcea98a8ee" />

 
### 3. Value distribution: water
<img width="522" height="327" alt="03-water-distribution" src="https://github.com/user-attachments/assets/ca034488-e0b8-445c-89be-fc91b42138f3" />

 
### 4. Correlation between numeric inputs
<img width="772" height="630" alt="04-correlation" src="https://github.com/user-attachments/assets/84d68d6e-97a9-49d4-bd7c-b338bebdfb08" />
 
### 5. Model comparison with 5-fold cross-validation
<img width="717" height="366" alt="05-model-comparison" src="https://github.com/user-attachments/assets/dc95b4ff-3791-4b8a-8e05-6f50098b793b" />
 
### 6. Feature importance
<img width="1423" height="505" alt="06-feature-importance" src="https://github.com/user-attachments/assets/8e795e9e-9779-4cac-a60e-e93e36f2f0bd" />

 
## How to run
Use Python 3.12.
 
```bash
pip install -r requirements.txt
```
 
1. Create `maharashtra_veg_fruit_synthetic.csv` with the command in [Data](#data).
2. Open `Farm_Crop_Recommender.ipynb` in Jupyter or VS Code and run all cells.
 
In Google Colab, upload the CSV and `requirements.txt` first.
 
The run saves `crop_models.joblib` and opens the app.
 
## Using the app
1. Choose the planting season and soil type.
2. Enter N, P, K, soil pH and the water available (rain plus irrigation).
3. Optionally type a village or town and click **Fill weather**. This needs internet access.
4. Check temperature and humidity, then click **Recommend**.
 
 
## Links
- GitHub repository: [farm-Crop-Prediction-Model](https://github.com/ShekharArpita369/farm-Crop-Prediction-Model)
 
## Author
**Arpita Shekhar**  
GitHub: [@ShekharArpita369](https://github.com/ShekharArpita369)  
LinkedIn: [Arpita Shekhar](https://www.linkedin.com/in/arpita-shekhar3/)
 
