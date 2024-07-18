# Introduction 
[![](https://live.staticflickr.com/65535/53813864728_d418450cc7_o.jpg)](https://live.staticflickr.com/65535/53813864728_d418450cc7_o.jpg)

Artificial Intelligence? Let's dive in, dummies! 

I am learning Machine Learning (a subset of AI), and my focus is the implementation of AI algorithms in Houdini to solve particular problems. Here I am sharing my exercises and findings with a bit of theory and explanation. 

I guess these days the majority of people have at least heard about AI. I assume, whoever might read this page, has some basic understanding of this topic from a Software Engineering point of view. When I learn new things, the most exciting and challenging part is finding a good application example to play with. Something simple enough to understand, replicate, and modify to get the first grasp, yet applicable and relevant to your area of interest. It is much more thrilling to affect your Houdini scenes when you learn Python, rather than building a shopping list application.

So let's take our first steps in this field together.

# Hello AI World!
The big picture... The ML pipeline includes three steps: 
- Get or generate the data,  
- Teach the model with this data,  
- Utilize the model to make predictions. 

Data is a core of ML, the more data you have, the better models you can create. You can get existing datasets on Kaggle, or you can create your own data sets and Houdini is an amazing tool for this task. Creating your data is exciting because you have full control over it, you can make changes anywhere and see how it affects the models. 

Let's consider an example: you want to understand what your salary would be based on years of experience you have. So you need a program that takes years of experience as input and provides prediction: corresponding salary. To solve this problem with ML algorithms you need [tons of records](https://www.kaggle.com/datasets/rsadiq/salary) from people with information about experience and salary. You feed this data to a proper algorithm, train the model, and save the model on disk. Then you can "send" a number to a model and get another number back: input=10, output=118618, which means that with 10 years of experience, you can get $118K.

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

Could we write a typical program to predict the salary?  
```Python
if years_of_expirience > 10:
    return 110
else:
    return 50
```

# Logistic Regression: a Sphere or Cube?
Let's finally try something fun and intelligent, yet easy to implement. 

Imagine, you have 3D models of a sphere and cube. How can we determine **programmatically** if this object is a sphere or cube? 

By programmatically I mean that the computer should be able to consistently solve the problem instead of a human. In other words, you should have a piece of code that will accept an object as input and produce an output, the object classification decision: "This object is a Shpere!"

For humans, it is an easy task, you just show the Houdini viewport with an object to someone, ask what shape they see and you will get an answer. With a computer, it's a bit more tricky...

## Environment Setup
Before diving into the magic of teaching the computer, we need to install and utilize several extra things in addition to the Python you have in Houdini by default (I assume you already have Houdini).

This is the boring part of the tutorial, you can skip this for now, dive into the fun part, and return here later if necessary.

I am using **Houdini 20.5**, but it should also work in other versions. I have **Windows**, so the instructions provided for this OS. You will have to figure out how to deal with other systems by yourself, but it should not be that difficult. 

### Python 
Download and install Python 3 on your OS. To avoid extra issues, your major and minor Python versions in Houdini and OS should match, I have 3.10.10 vs 3.10.6 and it works. If you open the "Python Shell" tab in Houdini it will tell you the version of Python there.

Once installed, Python will be here:  
`C:/Users/<user name>/AppData/Local/Programs/Python/Python310`

Why do we need Python in the OS if we have Python in Houdini? Well, we will need some Python libraries, that are not included in the default Python shipped with Houdini, and getting those is much easier with OS Python.

### Pandas
This tutorial will utilize [Pandas](https://pandas.pydata.org/docs/getting_started/index.html), a very efficient library for analyzing, cleaning, exploring, and manipulating data.

Run Command Prompt and type `pip install pandas`, if you have Python installed properly you should get Pandas in your system here:  
`C:/Users/<user name>/AppData/Local/Programs/Python/Python310/Lib/site-packages/pandas`

Now you need to tell Houdini Python where to search for Pandas. You can do it in two ways, set a path in each Python script:
```Python
import sys
sys.path.append("C:/Users/<user name>/AppData/Local/Programs/Python/Python310/Lib/site-packages")
```

Or you can set this path globally in the houdini.env file (which is better for our case):
```c++
PYTHONPATH = "C:/Users/kko8/AppData/Local/Programs/Python/Python310/Lib/site-packages;$PYTHONPATH"
```

### Google Colab
You can run Python programs on your local computer however with a huge amount of data you will want to speed up things a bit. It is a common workflow to perform Machine learning computations on the cloud and here we will do the same. 

The [Google Colab](https://colab.research.google.com/) offers computational resources for free (to some extent). Another good thing is that in Colab environment you have all the necessary libraries installed.

## Describe Geometry
Now the fun part!

and the first thing you need to solve is how would you even "show" an object to a code.

To make this happen, we need to teach a computer what a sphere is and what a cube is, so it can understand the difference. But how do you describe an object?


# References
[Introduction to Machine Learning](https://www.rebelway.net/introduction-to-machine-learning)  
[Grokking Deep Learning](https://www.manning.com/books/grokking-deep-learning)