# Life Expectancy Data Preprocessing Pipeline

A production-ready, modular data preprocessing pipeline for the WHO Life Expectancy dataset, built with MLOps best practices and sklearn-compatible transformers.

## Overview

This project demonstrates professional ML engineering practices by refactoring exploratory data analysis code into a clean, reusable, and production-ready pipeline. The goal is to identify factors contributing to lower life expectancy across countries from 2000-2015.

## Features

✅ **Modular Architecture**: Separated concerns with dedicated modules for loading, analysis, transformation, and visualization  
✅ **sklearn-Compatible**: All transformers work seamlessly with sklearn pipelines  
✅ **Reusable Components**: Each transformer can be used independently or as part of a pipeline  
✅ **Production-Ready**: Follows SOLID principles, DRY, and Google Python style guide  
✅ **Comprehensive Documentation**: Docstrings following Google style for all functions and classes  
✅ **Type Hints**: Clear function signatures for better code readability  
✅ **Easy to Extend**: Add new transformers or preprocessing steps with minimal effort  

## Project Structure

```
MLOps-Feature-Engineering/
├── src/
│   ├── __init__.py
│   ├── data_loader.py              # Load and clean raw data
│   ├── missing_analyzer.py          # Analyze missing patterns
│   ├── transformers/
│   │   ├── __init__.py
│   │   ├── external_merger.py       # Merge external population/GDP
│   │   ├── time_imputer.py          # Time-series interpolation
│   │   ├── regional_imputer.py      # Regional mean imputation
│   │   ├── missing_indicators.py    # Create missing flags
│   │   └── drop_missing.py          # Drop rows with missing values
│   └── visualization.py             # Reusable viz functions
├── notebooks/
│   └── life_expectancy_eda_refactored.ipynb  # Clean notebook
├── data/                            # Data directory
├── requirements.txt
└── README.md
```

## Installation

### Prerequisites

- Python >=3.10
- pip

### Setup

1. Clone the repository:
```bash
cd MLOps-Feature-Engineering
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Place your data files in the root directory:
   - `Life Expectancy Data.csv` (WHO dataset)
   - `WPP2024_PopulationBySingleAgeSex_Medium_1950-2023.csv` (UN Population data)
   - `API_NY.GDP.MKTP.CD_DS2_en_csv_v2_2.csv` (World Bank GDP data)

## Usage

### Quick Start (Jupyter Notebook)

Open and run the refactored notebook

### Using the Pipeline in Python

```python
from sklearn.pipeline import Pipeline
from src.data_loader import load_life_expectancy_data
from src.transformers import (
    ExternalDataMerger,
    MissingIndicatorCreator,
    TimeSeriesImputer,
    RegionalImputer,
    DropMissingTransformer
)

# Load data
df = load_life_expectancy_data('Life Expectancy Data.csv')

# Build pipeline
preprocessing_pipeline = Pipeline([
    ('external_merge', ExternalDataMerger(
        population_path='WPP2024_PopulationBySingleAgeSex_Medium_1950-2023.csv',
        gdp_path='API_NY.GDP.MKTP.CD_DS2_en_csv_v2_2.csv'
    )),
    ('missing_flags', MissingIndicatorCreator(
        columns=['hepatitis_b', 'total_expenditure', 'alcohol', 
                 'schooling', 'income_composition_of_resources']
    )),
    ('time_impute', TimeSeriesImputer(
        columns=['hepatitis_b', 'total_expenditure', 'alcohol', 'schooling'],
        fallback_strategy='year_mean',
        clip_ranges={'hepatitis_b': (0, 100), 'total_expenditure': (0, 100)}
    )),
    ('regional_impute', RegionalImputer(
        columns=['income_composition_of_resources'],
        clip_ranges={'income_composition_of_resources': (0, 1)}
    )),
    ('drop_missing', DropMissingTransformer(
        columns=['gdp', 'life_expectancy', 'adult_mortality']
    ))
])

# Execute
df_clean = preprocessing_pipeline.fit_transform(df)
```

### Using Individual Components

```python
from src.missing_analyzer import MissingValueAnalyzer

# Analyze missing patterns
analyzer = MissingValueAnalyzer()
summary = analyzer.analyze(df)
analyzer.plot_missing_heatmap(df, 'population')
```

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

## Design Patterns

| Pattern | Application | Benefit |
|---------|-------------|---------|
| **Strategy** | Different imputation strategies | Easy to add new methods |
| **Transformer** | sklearn-compatible classes | Pipeline compatibility |
| **Template Method** | Base transformer interface | Consistent API |
| **Single Responsibility** | One class, one job | Easy to test and maintain |
| **Composition** | Pipeline chains transformers | Flexible preprocessing |

## SOLID Principles

1. **Single Responsibility**: Each transformer handles one type of operation
2. **Open/Closed**: Easy to extend without modifying existing code
3. **Liskov Substitution**: All transformers are interchangeable in pipelines
4. **Interface Segregation**: Minimal interface (fit/transform only)
5. **Dependency Inversion**: Depends on abstractions (BaseEstimator)

## Data Sources

- **WHO Life Expectancy Data**: Health indicators from 193 countries (2000-2015)
- **UN World Population Data**: Total population by country and year
- **World Bank GDP Data**: GDP in current US dollars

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


