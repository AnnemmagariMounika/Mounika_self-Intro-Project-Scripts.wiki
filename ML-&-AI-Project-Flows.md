# Project: Customer Churn Prediction for Walgreens

## Problem Statement
Walgreens faced a significant issue with customer churn over the last three months. They wanted to predict which customers were likely to churn in the next quarter so they could take preemptive actions to retain them.

## Solution Overview
The project involved building a machine learning pipeline for churn prediction. The steps included:

1. **Data Collection**:
   - Connected to Oracle databases using Python and the `cx_Oracle` package.
   - Extracted relevant columns into the Python environment.

2. **Data Preprocessing**:
   - Conducted memory optimization, null value treatment, outlier treatment, scaling (Min-Max, Standard), and encoding (dummy variables, label encoding).
   - Automated the preprocessing pipeline for reuse across multiple projects.

3. **Model Building**:
   - Determined the linear and non-linear nature of the data.
   - Built models using Decision Tree, Random Forest, and XGBoost algorithms.
   - Baseline model (Decision Tree) achieved 71% accuracy.
   - Random Forest improved accuracy to 80-85%.
   - XGBoost provided the highest accuracy of 87%.
   - Used metrics like Precision, Recall, F1 Score, and Accuracy to evaluate the models.
   - Addressed data imbalance using SMOTE analysis.

4. **Model Validation and Deployment**:
   - Performed K-fold cross-validation, achieving an average accuracy of 86%.
   - Saved the model as a pickle file for inference.
   - Deployed the model using Flask and built a basic UI using Streamlit.

---

# Project: AI Document Retrieval Chatbot

## Problem Statement
Develop a chatbot capable of answering user queries based on company details stored in PDF documents.

## Solution Overview
The project involved creating a simple AI-powered chatbot capable of document retrieval and query response. The steps included:

1. **Data Extraction**:
   - Extracted text data from PDF files using Python libraries: `PyPDF2`, `pdfplumber`, and `pdfminer`.

2. **Data Preprocessing**:
   - Removed stop words, HTML tags, and other noisy data using NLP techniques to clean the text.

3. **Chunking**:
   - Divided the cleaned data into smaller chunks for better processing.
   - Used LangChain to create the chunks.

4. **Embedding**:
   - Converted text data into numerical representations (embeddings).
   - Stored embeddings in **ChromaDB** for its efficiency and advantages over other databases.

5. **Query Answering**:
   - Implemented the Retrieval-Augmented Generation (RAG) framework.
   - Used GPT-3.5 Turbo as the model and ChromaDB for retrieval.

## Outcome
The chatbot successfully retrieves relevant answers based on user queries, leveraging preprocessed document embeddings and the RAG framework.


