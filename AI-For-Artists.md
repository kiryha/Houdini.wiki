# Introduction 
[![](https://live.staticflickr.com/65535/53813864728_d418450cc7_o.jpg)](https://live.staticflickr.com/65535/53813864728_d418450cc7_o.jpg)

Artificial Intelligence? Let's dive in, dummies! 

Artificial Intelligence is a huge and sophisticated topic... so huge and sophisticated that at this point I don't even dream of designing my own solutions, just trying to replicate anything. 

I am learning Machine Learning (a subset of AI), and my focus is the implementation of AI algorithms in Houdini to solve particular problems. At a high level, the pipeline includes three steps: get or generate the data, teach the model with this data, and utilize the model to make predictions. Here I am sharing my exercises and findings with a bit of theory and explanation. 

Data is a core of ML, the more data you have, the better models you can create. You can get existing datasets on Kaggle, or you can create your own data sets and Houdini is an amazing tool for this task. Creating your data is exciting because you have full control over it, you can make changes anywhere and see how it affects the models. 

Let's consider an example: you want to understand what would be your salary based on years of experience you have. So you need a program that takes years of experience as input and provides prediction: corresponding salary. To solve this problem with ML algorithms you need [tons of records](https://www.kaggle.com/datasets/rsadiq/salary) from people with information about experience and salary. This is just an Excel file with two columns, "years of experience" and "salary". You feed this data to a proper algorithm, train the model, and save the model on disk. Then you can "send" a number to a model and get another number back: input=10, output=235K, which means that with 10 years of experience, you can get $235K.

The code for this task seems not very scary:
```Python
import pandas as pd
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression

# Read the data
df = pd.read_csv('salary_dataset.csv')

# Split dataset
x=df[['YearsExperience']]
y=df[['Salary']]
x_train, x_test, y_train, y_test = train_test_split(x, y, test_size=0.2, random_state=42)

# Train model
linear_model = LinearRegression()
linear_model.fit(x_train, y_train)

# Make prediction
experience = 10
predicted_salary = linear_model.predict([[experience]])

# Print result
print(f'I will have ${int(predicted_salary[0][0])} income after {experience} years!')

>> I will have $118618 income after 10 years!
```

# Logistic Regression: a Sphere or Cube?
Let's try something simple, yet fun and intelligent. 

Imagine, you have 3D models of a sphere and cube. How can we determine programmatically if this object is a sphere or cube? Right, we need to teach a computer what is a sphere and what is cube, so it can understand the difference! But how do you describe an object?

## Environment Setup
### Google Collab
### Python Libraries for Houdini
