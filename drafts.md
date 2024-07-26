
# FTrack API
#### Install ftrack Python API
Run cmd and enter: `pip install ftrack-python-api`
#### Connection
```python
session = ftrack_api.Session(server_url='https://kiryha.ftrackapp.com', 
                             api_key='36add3fe-c5f8-12x8-b1db-16010af0000k', 
                             api_user='kiryha@gmail.com')
```

# Hello AI World!
The big picture... The ML pipeline includes three steps: 
- Get or generate the data,  
- Teach the model with this data,  
- Utilize the model to make predictions. 

Data is a core of ML, the more data you have, the better models you can create. You can get existing datasets on Kaggle, or you can create your own data sets and Houdini is an amazing tool for this task. Creating your data is exciting because you have full control over it, you can make changes anywhere and see how it affects the models. 

Let's consider an example: you want to understand what your salary would be based on years of experience you have. 

So you need a program that takes years of experience as input and provides _prediction_: corresponding salary. 

Could we write a typical program to predict the salary?  
```Python
if years_of_expirience > 10:
    return 110
else:
    return 50
```

To solve this problem with ML algorithms you need [tons of records](https://www.kaggle.com/datasets/rsadiq/salary) from people with information about experience and salary. You feed this data to a proper algorithm, train the model, and save the model on disk. Then you can "send" a number to a model and get another number back: input=10, output=118618, which means that with 10 years of experience, you can get $118K.

Check the code for this task, you don't need to reproduce it, just notice how relatively simple it is:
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
```

The snippet is manageable, however, the prediction is not promising:  
``I will have $118618 income after 10 years!``

We used a **Linear Regression** model to predict a value (salary, dependent variable) based on another value (years of experience, independent variable).

# Vector Math
Before we deal with **scalar** numbers, which give us a certain **value** (like length, X coordinate, etc). Vector could give us the **direction** and **magnitude**. 

[Subtraction gives the vector between two points ](http://www.leadinglesson.com/subtraction-gives-the-vector-between-two-points)

If we have 2 points, A and B, the representation of vector AB between this points would be the difference in coordinates of points B and A. v@AB = [B.x, B.y, B.z] - [A.x, A.y., A.z]. [SRC](http://tutorial.math.lamar.edu/Classes/CalcII/Vectors_Basics.aspx)

Multiply Vectors:
A) By scalar (float, int): multiply each component by scalar --> multiply the length  
B) By vector:  
  B1) Scalar (DOT): Projection one vector onto another. result = scalar  
  B2) Vector (CROSS): Find 3rt vector, perpendicular to the source vectors  