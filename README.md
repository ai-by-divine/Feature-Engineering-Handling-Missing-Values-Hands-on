# WHO Life Expectancy – Feature Engineering & Data Cleaning Pipeline

### Overview

This project applies **real-world Machine Learning Engineering** principles to the [WHO Life Expectancy dataset](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who).
The goal is to transform messy, incomplete global health data into **clean, ML-ready features** through a production-style preprocessing pipeline.

The repository demonstrates how to:

* Analyze and classify missingness (**MNAR**, **MAR**, and structural**)**
* Apply **context-aware feature engineering** using domain knowledge
* Integrate **external UN and World Bank datasets** (Population, GDP)
* Build a **reproducible preprocessing pipeline** using modular Python scripts
* Preserve **data-distribution integrity** for downstream ML models

---

### 🧩 Key Features

* **External Data Merging:** Fills structural gaps in Population and GDP
* **Missingness Indicators:** Flags MNAR features for model awareness
* **Time-Series Interpolation:** Smooths temporal gaps in continuous data
* **Regional Mean Imputation:** Context-aware filling for grouped variables
* **Critical Row Dropping:** Removes unrecoverable data points safely
* **Refactored Pipeline:** Clean, modular scripts ready for ML and production use

---

### ⚙️ Technologies Used

* **Python 3.10+**
* **Pandas**, **NumPy**, **Scikit-Learn**
* **Seaborn**, **Matplotlib**
* **Jupyter Notebooks**
* External APIs / Datasets: **World Bank**, **UN Population**, **WHO**

---

### 📊 Results

* Reduced missing values from ~25% to <2% using targeted strategies
* Preserved statistical distribution across key health indicators
* Produced clean, ML-ready dataset for life expectancy prediction

---

### 💡 Learning Outcomes

* Demonstrated **end-to-end feature engineering workflow**
* Combined **domain reasoning + data engineering discipline**
* Built reusable, **production-grade preprocessing components**

---

### 🧑‍💻 Author

**[Divine Nwadigo]** — AI Engineer
📬 Connect on [LinkedIn](https://www.linkedin.com/in/divine-nwadigo1/)

---

## Pipeline Components

### 1. ExternalDataMerger
Merges external UN population and World Bank GDP data into the main dataset.

**Key Features:**
- Automatic country name standardization
- Fills missing population/GDP from external sources
- Handles naming mismatches between datasets

### 2. MissingIndicatorCreator
Creates binary flags for features with missing values (MNAR patterns).

**Use Case:** Preserves information about missingness patterns for ML models

### 3. TimeSeriesImputer
Imputes time-series data using interpolation with fallback strategies.

**Strategy:**
- Country-wise linear interpolation
- Fallback to year-mean or global-mean
- Automatic clipping to valid ranges

### 4. RegionalImputer
Imputes using regional/country-wise means.

**Strategy:**
- Group-by mean imputation
- Fallback to global mean
- Respects value constraints

### 5. DropMissingTransformer
Removes rows with missing values in critical columns.

**Use Case:** Drop rows where imputation would be unreliable

## SOLID Principles

1. **Single Responsibility**: Each transformer handles one type of operation
2. **Open/Closed**: Easy to extend without modifying existing code
3. **Liskov Substitution**: All transformers are interchangeable in pipelines
4. **Interface Segregation**: Minimal interface (fit/transform only)
5. **Dependency Inversion**: Depends on abstractions (BaseEstimator)

## Data Sources

- [**WHO Life Expectancy Data**](https://www.kaggle.com/datasets/kumarajarshi/life-expectancy-who/data): Health indicators from 193 countries (2000-2015)
- [**UN World Population Data**](https://population.un.org/wpp/assets/Excel%20Files/1_Indicator%20(Standard)/CSV_FILES/WPP2024_PopulationBySingleAgeSex_Medium_1950-2023.csv.gz): Total population by country and year
- [**World Bank GDP Data**](https://data.worldbank.org/indicator/NY.GDP.MKTP.CD): GDP in current US dollars

## Missing Value Handling

| Feature | Missingness Type | Strategy |
|---------|-----------------|----------|
| Population | MNAR | External UN data merge |
| GDP | MNAR | External World Bank data merge |
| Hepatitis B | MAR | Time interpolation + year mean |
| Total Expenditure | MAR | Time interpolation + year mean |
| Alcohol | MNAR | Time interpolation + year mean |
| Schooling | MNAR | Time interpolation + year mean |
| Income Composition | MAR | Regional mean + global fallback |
| Other features (<5% missing) | Random | Drop rows |

## Next Steps

After running the preprocessing pipeline:

1. **Feature Engineering**
   - Scaling/normalization
   - Encoding categorical variables
   - Feature interactions

2. **Modeling**
   - Train ML models (regression, ensemble methods)
   - Cross-validation
   - Hyperparameter tuning

3. **Production Deployment**
   - Serialize pipeline with joblib
   - Containerize with Docker
   - Deploy to cloud (AWS/GCP/Azure)

4. **MLOps Integration**
   - Add logging with Python logging module
   - Track experiments with MLflow
   - Implement CI/CD with GitHub Actions

## Best Practices Demonstrated

✅ Google Python Style Guide compliance  
✅ Comprehensive docstrings  
✅ Type hints for clarity  
✅ Modular, loosely-coupled design  
✅ DRY principle (no code duplication)  
✅ KISS principle (simple, readable code)  
✅ Separation of concerns  
✅ Production-ready error handling  

## Contributing

To extend the pipeline:

1. Create a new transformer in `src/transformers/`
2. Inherit from `BaseEstimator` and `TransformerMixin`
3. Implement `fit()` and `transform()` methods
4. Add to `src/transformers/__init__.py`
5. Update the pipeline in the notebook

## Author

If you found this useful please **Folow me on [LinkedIn](https://www.linkedin.com/in/divine-nwadigo1/) for more like this** 


**PS:** I’ve shared the key notebooks that demonstrate the EDA process, reasoning, and pipeline structure.
The underlying class implementations belong to my modular ML preprocessing framework, which I keep private for now,  but I’m happy to discuss the design and logic behind them.