# What is Machine Learning

> Konverteret fra Google Docs. Billeder og diagrammer er ikke med. Se [originalen](https://docs.google.com/document/d/1ZrUyT91eeE6BfRWA7p5D_aUKLL0mjoapPyEtk4uMgcY/edit).

*[2022.01] What is Machine Learning? By: Jákup Wenningstedt Hansen*

You should be able to answer these questions after reading this document. Important passages are marked in red in the original.

## Questions you must be able to answer
1. What can be AI but not Machine Learning?
2. Is Deep Learning also Machine Learning?
3. What is Regression?
4. What is Classification?
5. What is Supervised Learning?
6. How do you know whether or not a system has been trained correctly?

## Artificial Intelligence
> "The study of the modelling of human mental functions by computer programs." (Collins Dictionary)

AI is composed of two words: *artificial* and *intelligence*. Anything that is not natural and is created by humans is artificial. Intelligence means the ability to understand, reason, plan etc. So any code, tech or algorithm that enables a machine to mimic, develop or demonstrate human cognition or behavior is AI.

The concept of AI is very old, but it became popular recently. Why? Earlier we had very little data to make accurate predictions. Today the amount of data generated every minute has increased tremendously, which helps us make more accurate predictions. Along with the enormous amount of data, we also have more advanced algorithms and high-end computing power and storage that can handle it. Examples include Tesla's self-driving car, Apple's Siri and many more.

## Machine Learning
What were the issues that led to the introduction of machine learning? A few reasons:

- In statistics, the problem was "How to efficiently train large complex models?"
- In computer science and AI, the problem was "How to train more robust versions of AI systems?"

### What is machine learning?
> "Machine learning is the science of getting computers to act without being explicitly programmed." (Stanford University)

It's a subset of AI that uses statistical methods to enable machines to improve with experience. It enables a computer to act and make data-driven decisions to carry out a task. These programs or algorithms are designed to learn and improve over time when exposed to new data.

*(Diagram in the original: different interpretations of the relationship between Artificial Intelligence, Machine Learning and Deep Learning.)*

### What is machine learning? (MathWorks)
Machine learning teaches computers to do what comes naturally to humans: learn from experience. Machine learning algorithms use computational methods to "learn" information directly from data without relying on a predetermined equation as a model. The algorithms adaptively improve their performance as the number of samples available for learning increases.

Machine learning uses two types of techniques:

- **Supervised learning** trains a model on known input and output data so that it can predict future outputs.
- **Unsupervised learning** finds hidden patterns or intrinsic structures in input data.

**Supervised machine learning** aims to build a model that makes predictions based on evidence in the presence of uncertainty. A supervised learning algorithm takes a known set of input data and known responses to the data (output) and trains a model to generate reasonable predictions for the response to new data. Supervised learning uses classification and regression techniques to develop predictive models.

- **Classification** techniques predict categorical responses, for example whether an email is genuine or spam, or whether a tumor is cancerous or benign. Classification models classify input data into categories. Typical applications include medical imaging, image and speech recognition, and credit scoring.
- **Regression** techniques predict continuous responses, for example changes in temperature or fluctuations in power demand. Typical applications include electricity load forecasting and algorithmic trading.

Fundamentally, classification is about predicting a label and regression is about predicting a quantity.

**Unsupervised learning** finds hidden patterns or intrinsic structures in data. It is used to draw inferences from datasets consisting of input data without labeled responses.

**Clustering** is the most common unsupervised learning technique. It is used for exploratory data analysis to find hidden patterns or groupings in data. Applications include gene sequence analysis, market research and object recognition.

## Selecting the right algorithm
Choosing the right algorithm can seem overwhelming. There are dozens of supervised and unsupervised machine learning algorithms, and each takes a different approach to learning. There is no best method or one size fits all. Finding the right algorithm is partly trial and error: even highly experienced data scientists cannot tell whether an algorithm will work without trying it out.

- Highly flexible models tend to **overfit** data by modeling minor variations that could be noise.
- Simple models are easier to interpret but might have lower accuracy.

Choosing the right algorithm therefore means trading off one benefit against another, including model speed, accuracy and complexity. Trial and error is at the core of machine learning: if one approach or algorithm doesn't work, you try another.

*(Table in the original: MATLAB apps and functions for machine learning tasks.)*

**P.S.** The picture is from MATLAB and shows the apps/methods they have; other tools have more. It is included only to give an overview of the subject, a sense of where we are when working with a particular algorithm.

**P.S.** All three (classification, regression and clustering) can be solved using neural networks.
