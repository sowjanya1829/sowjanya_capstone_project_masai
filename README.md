Zepto Data and AI Platform.
An end to end AL/ML project.

Consits of three modules.

1. The data_pipeline module shows scraping of the "books.toscrape.com" website and storing the books details into pandas dataframe.
Libraries to be installed for scraping :
  1.requests
  2.beautifulsoup4
  These are present in "requirements.txt" file
Cleaned the data frame according to requirements and created a SQLite schema "Books_info.db" to store the details.
Created two tables inside the schema:
  1.books
  2.categories
  "category_id"as the foreign key for both tables.
Performed some queries on the tables using SELECT/WHERE, ORDER BY, LIMIT, DISTINCT, and (IN or BETWEEN)  and JOIN.
uploaded the db file inside the data_pipeline.
Checked the outputs of some queries with pandas merge and boolean masking.
Code is contained in the "scraping.ipynb" file.

##################################################################################################################
2. The analytics module shows the "titanic" dataset - loading, cleaning and preprocessing and predicting using the ML models.
this pipeline consists of two ipynb files "01_eda" and "02_modeling".

"01_eda" file consists of dataset loading and cleaning,imputing missing values and deleting duplicates.
the data set is loaded using seaborn and uploaded here.
Also made some box plots and histogram plots for "age" and "fare" column and uploaded inside the pipeline.
performed some Univariate, Bivariate and Multivariate analysis on the data and uploaded the plots inside the pipeline with written demonstration in readme files.
Constructed correlation heat map for particular columns and reported the top2 absolute scores.
finally as an exploratory check done scaling using StandardScaler() to show before and after behavior of mean and standard deviation.
the cleaned dataset is saved for modeling purposeand that is uploaded inside the analytics pipeline

"02_modeling" file 
Loading of cleaned titanic dataset.
Classification models:
  1.Logistic Regression
  2.Decision Tree
  3.Random forest.
Regression models.
 1.Linear Regression.

The three classification models are wrapped inside Pipeline() and the preprocessing steps are wrapped inside ColumnTransfer().
printed the metrics (accuracy,precision,recall,f1score,roc_aucand confusion matrix) for the three models target="survived".

Checked the outputs of three strategies of imbalance handling for Decision Tree and plotted the tree using plot_tree.
 strategies: 1.Baseline
             2.class_weight="balanced"
             3.SMOTE
Outputs are reported in the readme files inside the analytics pipeline.

Gridsearch is run on the random forest classifier using 135 fits (27 combinations * 5 folds) and reported the best parameters and estimators scores and oob_score.

Regression model is predicted on target="fare" of "titanic" dataset.
reported the metrics (mae,rmse,r2,adjusted_r2) for the model.
Plotted the residual plot to check the heteroscadasticity and reported the result inside readme file of analytics.

Created table of comparision of classification and regression metrics of titanic data set.
and is uploaded inside the pipeline.

The Pipeline is saved as pkl file using joblib library.
The pkl file is uploaded and also checked whether it is working or not and reported inside the readme file.

######################################################################################################################################################
3. GEN AI service for Zepto.
support_assistant module 
This module contains the RAG pipeline without using any API calls but fully offline mock mode using MOCK_LLM that is set to 1 for all API calls.

8 documents are loaded inside the documents folder.
"task1.py" file contains the code for chunking and get embeddings using "all-MiniLM-L6-v2" model using sentence-transformers.
I have done the per document chunking because of less size of the documents.
Stored the document embeddings with document_id, embeddings inside chromadb collection "my_documents".
"prompts.py" contains the prompt for llm using the structute role->context->task->format->length with a few shot prompting and a negetive constraint.

"main.py" contains the main code of the pipeline.
Built a langgraph StateGraph with a TypedDict state and 3 nodes.
 nodes: 1.classify_intent
        2.retrieve_and_answer
        3.direct_answer
applied conditional routing and everything is demonstered inside the readme file of support assistant.

CreatedJSON output schema on the final answer via a Pydantic model with fields answer (string), 
sources (list of chunk/document IDs used, empty for general_question answers), and confidence (float 0–1).
Wrapped the graph inside FastAPI and /post endpoint and run it locally using "uvicorn" the endpoint accepts a pyantic request model 
and returns the validated Pydantic response model inside the swagger website.
created a Dockerfile and .dockerignore file for the FastAPI app that builds successfully and, on docker run, serves the POST /ask endpoint locally 
(via CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "7860"] .

##############################################################################################################################################################








