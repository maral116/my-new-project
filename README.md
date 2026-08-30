<!-- This is the markdown template for the final project of the Building AI course, 
created by Reaktor Innovations and University of Helsinki. 
Copy the template, paste it to your GitHub README and edit! -->

# AI Study Assistant

Final project for the Building AI course

## Summary
This project uses machine learning to predict whether a student may need extra help with their studies. It uses information such as quiz results, study time, and completed exercises to make a prediction.

## Background
Some students struggle with their studies without realising that they need extra help. Teachers may also have many students, making it difficult to notice everyone who is struggling.
This project aims to help identify students who may benefit from additional support.

The main problems are:

Students may fall behind before they receive help.
Teachers have limited time to monitor every student.
Students may be unsure when they need additional support.
I chose this topic because AI can be used to support education and help students learn more effectively.

## How is it used?
The student provides information such as:
Recent quiz scores
Number of hours spent studying
Number of exercises completed
Previous test results
The machine learning model uses this information to predict whether the student may need extra help.
The system could be used by students or teachers as an early warning tool.

The prediction should not be treated as a final decision. A teacher should be able to look at the student's situation and decide what support is appropriate.

## Data sources and AI methods
For this project, I would use a dataset containing student learning information, such as study time, test scores, and exercise completion.
The data could come from an educational dataset or from anonymised data collected from students with permission.

The project will use a simple machine learning classification model to predict whether a student needs extra help.

The model will be trained using part of the data and tested using data that it has not seen before. The accuracy of the model can then be measured using the test data.


## Challenges
The model cannot understand everything about a student's situation.
For example:

A low test score does not always mean that a student needs help.
Students learn at different speeds.
The model may make incorrect predictions.
Poor-quality training data could lead to inaccurate results.
Student information is private and must be protected.
There is also an ethical concern about labelling students as "struggling". The system should therefore be used to offer support rather than to punish or negatively label students.

## What next?
The project could be improved by using more information about how students learn.
Future versions could:

Track changes in performance over time.
Recommend specific exercises.
Suggest study materials.
Give teachers an overview of students who may need support.
Use a larger and more diverse dataset.
Improve the accuracy of the predictions.
To develop the project further, I would need more experience with Python, machine learning, data analysis, and handling educational data safely.


## Acknowledgments
* Building AI course, taught me the fundamentals about machine learning.
