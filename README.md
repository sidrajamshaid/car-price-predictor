# Car Price Predictor Using Linear Regression and Random Forest

This project explores how different vehicle features, such as year, mileage, manufacturer and condition, influence used car prices.

I developed a machine learning model to predict car prices and integrated it into a Streamlit web application, where users can enter vehicle details and receive an estimated price.

The application is publicly available on Hugging Face Spaces.

[View Live Application](https://huggingface.co/spaces/Sidrajamshaid/car-price-predictor)

## Project Development

### 1. Data Preparation

- Cleaned and filtered the Craigslist car dataset.
- Removed noisy data and handled missing values.
- Selected relevant features, including `year`, `odometer`, `manufacturer`, `fuel`, `transmission`, `condition` and `cylinders`.

### 2. Model Pipeline

- Encoded categorical variables using `OneHotEncoder`.
- Scaled numerical features using `StandardScaler`.
- Combined preprocessing and Linear Regression into a single pipeline using `Pipeline`.

### 3. Training and Evaluation

The model was trained using real-world used car data.

Linear Regression performance:

- R² Score: approximately 0.73
- RMSE: approximately 6130

The trained pipeline was saved as `car_price_model.pkl` using Joblib.

### 4. Application Development and Deployment

- Developed a Streamlit application for interactive price predictions.
- Used custom CSS to style the user interface.
- Integrated the trained model into the application.
- Deployed the application on Hugging Face Spaces.

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Programming language |
| Pandas | Data cleaning and manipulation |
| Scikit-learn | Data preprocessing and model development |
| Random Forest | Alternative regression model |
| Joblib | Saving and loading the trained model |
| Streamlit | Web application interface |
| Hugging Face Spaces | Application deployment |

## Project Structure

| File | Description |
| --- | --- |
| `app.py` | Streamlit application |
| `car_price_model.pkl` | Trained model pipeline |
| `requirements.txt` | Project dependencies |
| `style.css` | Custom interface styling |
| `space.yaml` | Hugging Face Space configuration |
| `Car_price_modelling_and_prediction.ipynb` | Linear Regression model notebook |
| `Car_price_modelling_and_prediction_RF.ipynb` | Random Forest and exploratory data analysis notebook |

## Model Development and Results

### Linear Regression

Categorical features were processed using one-hot encoding, while numerical features such as `year` and `odometer` were standardised.

During exploratory data analysis, outliers were removed using the Interquartile Range (IQR) method.

Features such as `drive`, `fuel`, `condition` and `cylinders` were found to have a significant influence on vehicle prices.

Neural Network and Random Forest models were also tested during the project.

### Random Forest Regressor

Random Forest was explored as an alternative to Linear Regression to better capture non-linear relationships between vehicle features and prices.

The notebook includes visualisations of actual versus predicted prices and residual distributions.

### Model Comparison

| Model | R² Score | RMSE |
| --- | --- | --- |
| Linear Regression | 0.73 | 6130 |
| Random Forest | 0.88 | 4234 |

Random Forest performed better than Linear Regression, achieving a higher R² score and a lower prediction error.

## Running the Application Locally

Clone the repository:

```bash
git clone https://github.com/sidrajamshaid/car-price-predictor
cd car-price-predictor
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Start the Streamlit application:

```bash
streamlit run app.py
```

## Dataset

The dataset, `vehicles.csv`, is not included in this repository because it exceeds GitHub's 100 MB file size limit.

To explore the original data or retrain the model:

1. Download the dataset from [Kaggle - Craigslist Car Listings](https://www.kaggle.com/datasets/austinreese/craigslist-carstrucks-data).
2. Save the file as `vehicles.csv` in the project's root directory.
3. Run the corresponding Jupyter notebook to explore the data or retrain the model.
