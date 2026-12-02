# Implementation of Multivariate Linear Regression
## Aim
To write a python program to implement multivariate linear regression and predict the output.
## Equipment’s required:
1.	Hardware – PCs
2.	Anaconda – Python 3.7 Installation / Moodle-Code Runner
## Algorithm:

### Step1
Import necessary libraries like pandas and sklearn.linear_model.

### Step2
Read the dataset using pandas.read_csv() and extract input (Volume, Weight) and output (CO2) variables.

### Step3
Initialize a Linear Regression model using LinearRegression().

### Step4
Train the model using the .fit(x, y) method.

### Step5
Predict the output for new input data using .predict().

## Program:
```
## Developed By: LAKSHMI PAVITHRA M
## Register Number: 212225220055
import pandas as pd
from sklearn import linear_model
df = pd.read_csv("carsemission.csv")
X = df[['Weight', 'Volume']]
y = df['CO2']
regr = linear_model.LinearRegression()
regr.fit(X, y)
print('Coefficients:', regr.coef_)
print('Intercept:', regr.intercept_)
input_data = pd.DataFrame({'Weight': [3300], 'Volume': [1300]})
predictedCO2 = regr.predict(input_data)
print('Predicted CO2 for the corresponding weight and volume:', predictedCO2)

```
## Output:

<img width="1523" height="335" alt="image" src="https://github.com/user-attachments/assets/552bacea-ecba-4676-bc6c-ed87176ae1b4" />

<img width="1375" height="456" alt="image" src="https://github.com/user-attachments/assets/9965facb-0087-48eb-bb03-97d326cfa632" />


## Result:

Thus the multivariate linear regression is implemented and predicted the output using python program.
