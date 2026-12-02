# AI-Based-Network-Intrusion-Detection-System
Overview
This project is a Streamlit-based AI Network Intrusion Detection System. It uses machine learning models to analyze network traffic data and predict whether a connection is normal or an intrusion attack.

The project was developed as an AI Lab final project and includes supervised learning, clustering, PCA visualization, preprocessing, model evaluation, and a simple live prediction demo.

Features
Interactive Streamlit web application
Dataset loading and viewing
Data preprocessing
Machine learning model training
MLP classification
KNN classification
Naive Bayes classification
K-Means clustering
PCA visualization
Confusion matrix display
Accuracy, precision, recall, and F1-score calculation
Simple live prediction demo
Modular project structure
Technologies Used
Python
Streamlit
Pandas
NumPy
Scikit-learn
Plotly
Matplotlib
Machine Learning Models Used
Multi-Layer Perceptron
MLP is the main neural network model used in this project. It learns patterns from the dataset through multiple hidden layers.

The hidden layer structure used is:

64 -> 32 -> 16 -> 8 -> 4

ReLU is used as the activation function and Adam is used as the optimizer.

K-Nearest Neighbors
KNN is used as a distance-based classification model. It classifies a new network connection by comparing it with nearby examples from the training data.

Naive Bayes
Naive Bayes is used as a probabilistic classification model. It predicts the class of a network connection based on probability calculations.

K-Means Clustering
K-Means is used for unsupervised clustering. It groups similar network traffic records together and helps show patterns in the data.

PCA
PCA is used for dimensionality reduction. It reduces many dataset features into fewer components so that the data can be visualized more easily.

Dataset
The project uses the NSL-KDD dataset for network intrusion detection.

The dataset file should be named:

intrusion_dataset.csv

Place this file inside the main project folder before running the application.

Project Structure
AI_IDS_Project/ | |-- app.py |-- intrusion_dataset.csv |-- requirements.txt |-- README.md |-- .gitignore | |-- data/ |-- models/ |-- preprocessing/ |-- visualizations/ |-- utils/

Installation
First, clone the repository:

git clone https://github.com/Hamza Yasir/AI-Based Network Instrusion Detection System.git

Then open the project folder:

cd AI-Based Network Instrusion Detection System

Install the required libraries:

pip install -r requirements.txt

Running the Project
Run the Streamlit application using:

streamlit run app.py

After running the command, Streamlit will open the project in your browser.

If the browser does not open automatically, copy the local URL from the terminal and paste it into your browser.

Example:

http://localhost:8501

Preprocessing Steps
The dataset is prepared before training the models. The preprocessing steps include:

Loading the dataset
Cleaning unnecessary values
Separating input features and target labels
Encoding categorical columns
Converting labels into numeric form
Scaling numerical features
Splitting the dataset into training and testing data
These steps make the dataset suitable for machine learning models.

Model Evaluation
The models are evaluated using the following metrics:

Accuracy
Precision
Recall
F1-score
Confusion matrix
These metrics help compare how well each model performs on the dataset.

Accuracy
Accuracy shows the percentage of total predictions that were correct.

Precision
Precision shows how many predicted attack records were actually attacks.

Recall
Recall shows how many actual attack records were correctly detected.

F1-Score
F1-score combines precision and recall into one balanced score.

Purpose of the Project
The purpose of this project is to show how artificial intelligence can be used in cybersecurity. The system demonstrates how machine learning models can detect suspicious network activity and classify network traffic as normal or attack.

Future Improvements
Add real-time network packet capture
Deploy the app online
Add more advanced deep learning models
Improve live prediction input
Add more attack category explanations
Add model saving and loading
Add explainable AI features
How to Use
Open the project in VS Code.
Make sure intrusion_dataset.csv is inside the project folder.
Open the terminal.
Run streamlit run app.py.
Use the sidebar to move between dashboard, dataset, training, clustering, PCA, and prediction sections.
Train the models and compare their results.
Use the live demo to test predictions.
Author
Iqra Ahmad

License
This project is created for educational and academic purposes.
