# Digital Behavior Pattern Analysis

This project is about understanding daily digital habits like screen time, coding hours, study time, sleep, and social media usage. The goal is to see how these habits affect productivity and detect possible burnout patterns using data science.

I built this project to practice real-world data analysis — from cleaning messy data to building machine learning models.

## What This Project Does

- Analyzes daily digital behavior
- Finds patterns in productivity and focus
- Checks how sleep and screen time affect work
- Detects possible burnout situations
- Builds models to predict productivity

## Files in This Project

- `user_behavior_dataset.csv` → Original raw data
- `cleaned_user_behavior_dataset.csv` → Data after cleaning
- `featured_user_behavior_dataset.csv` → Data after feature creation
- `behaviour_dataset.ipynb` → Data loading and cleaning
- `behaviour_EDA.ipynb` → Graphs and behavior analysis
- `behaviour_feature_extraction.ipynb` → Creating new useful columns
- `beahviour_ml.ipynb` → Machine learning models

## Features Created in the Project

Some new columns were made to make the analysis better:

- Productivity Score
- Focus Ratio
- Sleep Quality
- Distraction Index

These help understand behavior instead of just raw numbers.

## Analysis Done

- Compared daily habits
- Checked weekly productivity trends
- Looked at relation between:
  - Sleep vs Productivity
  - Screen Time vs Coding
  - Social Media vs Focus

## Machine Learning Used

### Productivity Prediction

Tried to predict how productive someone is based on:

- Sleep hours
- Study time
- Coding time
- Screen usage
- Social media time

**Models used:**
- Linear Regression
- Random Forest

### Burnout Detection

Tried to identify burnout patterns based on behavior like:

- Very low sleep
- High screen time
- Very low productive hours

**Models used:**
- Logistic Regression
- Random Forest

## Tools Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook
- Matplotlib

## How to Run
```bash
# Clone the repository
git clone https://github.com/trusha-anand-2205/Behavior-Pattern.git

# Install dependencies
pip install pandas numpy scikit-learn matplotlib jupyter

# Open Jupyter Notebook
jupyter notebook
```

## Author

**Trusha Anand**
- GitHub: [@trusha-anand-2205](https://github.com/trusha-anand-2205)

---

⭐ If you find this project helpful, please give it a star!
