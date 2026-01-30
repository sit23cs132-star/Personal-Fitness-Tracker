# Personal Fitness Tracker using Python

A machine learning-powered web application that predicts calories burned during exercise based on user parameters. Built with Streamlit and scikit-learn.

## 📋 Overview

This project implements a personal fitness tracker that uses machine learning (Random Forest Regression) to predict the number of calories burned during exercise. The application provides an interactive web interface where users can input their physical parameters and exercise details to get real-time calorie burn predictions.

## ✨ Features

- **Calorie Prediction**: Predicts calories burned based on user inputs (age, BMI, duration, heart rate, body temperature, and gender)
- **Interactive Web Interface**: Built with Streamlit for easy user interaction
- **Data Analysis**: Jupyter notebook included for exploratory data analysis and model development
- **Comparative Analytics**: Shows how user parameters compare to the general population
- **Similar Results**: Displays similar exercise sessions based on predicted calorie burn
- **Visual Progress Indicators**: Engaging progress bars for better user experience

## 🛠️ Technologies Used

- **Python 3.x**
- **Streamlit**: Web application framework
- **scikit-learn**: Machine learning library
  - Random Forest Regressor
  - Linear Regression
  - Train-test split
  - Model evaluation metrics
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib & Seaborn**: Data visualization
- **Plotly**: Interactive visualizations (in Jupyter notebook)

## 📊 Dataset

The project uses two CSV files:

1. **exercise.csv** (15,000+ records)
   - User_ID
   - Gender
   - Age
   - Height (cm)
   - Weight (kg)
   - Duration (minutes)
   - Heart_Rate (bpm)
   - Body_Temp (°C)

2. **calories.csv** (15,000+ records)
   - User_ID
   - Calories (kilocalories burned)

The datasets are merged on User_ID to create the training data, with BMI calculated from height and weight.

## 🚀 Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Implementation-of-Personal-Fitness-Tracker-using-Python-main
```

2. Install required dependencies:
```bash
pip install streamlit numpy pandas matplotlib seaborn scikit-learn plotly
```

## 💻 Usage

### Running the Web Application

Launch the Streamlit web app:
```bash
streamlit run app.py
```

The application will open in your default web browser at `http://localhost:8501`

### Using the Application

1. **Input Parameters** (via sidebar sliders):
   - Age: 10-100 years
   - BMI: 15-40
   - Duration: 0-35 minutes
   - Heart Rate: 60-130 bpm
   - Body Temperature: 36-42°C
   - Gender: Male/Female

2. **View Results**:
   - Your input parameters
   - Predicted calories burned
   - Similar exercise sessions from the dataset
   - Comparative statistics with other users

### Jupyter Notebook Analysis

Open the Jupyter notebook for detailed data analysis:
```bash
jupyter notebook fitness_tracker.ipynb
```

The notebook contains:
- Exploratory Data Analysis (EDA)
- Data preprocessing steps
- Model training and evaluation
- Visualizations and insights

## 🤖 Machine Learning Model

**Algorithm**: Random Forest Regressor

**Model Parameters**:
- n_estimators: 1000 trees
- max_features: 3
- max_depth: 6

**Features Used**:
- Age
- BMI (calculated as Weight / (Height/100)²)
- Duration
- Heart_Rate
- Body_Temp
- Gender (encoded: Male=1, Female=0)

**Target Variable**: Calories burned (kilocalories)

**Data Split**: 80% training, 20% testing

## 📈 Model Performance

The Random Forest model is trained on over 12,000 exercise sessions, providing accurate calorie burn predictions based on physiological and exercise parameters.

## 📁 Project Structure

```
Implementation-of-Personal-Fitness-Tracker-using-Python-main/
│
├── app.py                      # Streamlit web application
├── fitness_tracker.ipynb       # Jupyter notebook for analysis
├── calories.csv                # Calories burned dataset
├── exercise.csv                # Exercise parameters dataset
└── README.md                   # Project documentation
```

## 🎯 Key Insights

The application provides comparative analytics showing:
- How your age compares to other users
- Exercise duration relative to the dataset
- Heart rate comparison during exercise
- Body temperature comparison during exercise

## 🔮 Future Enhancements

Potential improvements for the project:
- Add more exercise types and activities
- Implement user authentication and history tracking
- Include diet and nutrition tracking
- Add data visualization dashboard
- Export workout reports
- Mobile application version
- Integration with fitness wearables

## 📝 Notes

- The BMI is automatically calculated from height and weight in the dataset
- Gender is one-hot encoded for the model (male=1, female=0)
- Progress bars provide visual feedback during data loading and prediction
- The model shows similar results within ±10 kilocalories of the prediction

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

## 📄 License

This project is available for educational and personal use.

## 👤 Author

Personal Fitness Tracker Implementation using Python and Machine Learning

---

**Note**: Ensure you have the required CSV files (`calories.csv` and `exercise.csv`) in the same directory as `app.py` before running the application.
