# Predicting-Clinical-Significance-of-Human-Genetic-Variants
This project focuses on using Big Data technologies and Machine Learning to predict whether human genetic variants are **Pathogenic or Benign**.

We used data from ClinVar, a public database provided by the National Center for Biotechnology Information (NCBI), which contains information about genetic variants and their clinical significance.

The project was completed in three main phases, using MongoDB, PySpark, SparkSQL, and a Random Forest classification model.

##  Project Overview

The main goal of this project is to explore how big data tools can help process large genomic datasets and how machine learning can be used to predict the clinical significance of genetic variants.

We used different features, including gene information, variant type, chromosome, review status, and submission details, to build our prediction model.

##  Project Objectives

- Store ClinVar data in MongoDB using Python.
- Explore the dataset using PyMongo aggregation queries.
- Clean and prepare the data using PySpark.
- Perform data transformations and analysis using SparkSQL.
- Combine additional gene-level and submission-level information with the main dataset.
- Build a Random Forest model to classify variants as Pathogenic or Benign.
- Evaluate the model using different performance metrics.

##  Dataset

We used the **[ClinVar dataset]**, which is maintained by NCBI.

The main dataset, `variant_summary.txt.gz`, contains more than 2.5 million records. We also used two additional datasets:

- `submission_summary.txt.gz`
- `gene_specific_summary.txt`

These datasets provided additional information that helped us enrich the main dataset.

##  Tools and Technologies

- **Python:** Used to read and load the original dataset.
- **MongoDB:** Used to store the ClinVar records.
- **PyMongo:** Used to perform database queries and analysis.
- **PySpark:** Used for data cleaning and processing.
- **SparkSQL:** Used to perform analytical queries.
- **Spark MLlib:** Used to build and evaluate the machine learning model.
- **Random Forest:** Used to predict whether a variant is Pathogenic or Benign.

##  Project Phases

### Phase 1: MongoDB Ingestion and Analysis

In the first phase, we loaded the ClinVar data into MongoDB using Python.

We read the TSV file, selected the columns needed for our analysis, and inserted the records into MongoDB in batches of 10,000 documents.

After loading the data, we used PyMongo aggregation pipelines to explore the dataset.

The main queries focused on:

1. Finding the total number of variant records.
2. Finding the most common variant types.
3. Counting the number of variants in each chromosome.

### Phase 2: PySpark ETL and Data Analysis

In this phase, we used PySpark to clean, transform, and prepare the data for analysis and machine learning.

Some of the main tasks included:

- Loading data from MongoDB into a Spark DataFrame.
- Handling missing values and correcting data types.
- Filtering the data to use only the GRCh38 genome assembly.
- Cleaning and standardizing clinical significance labels.
- Creating a new feature called `VariantLength` using the start and stop positions.
- Converting review status into a numerical score from 0 to 4.
- Creating a binary target variable called `is_pathogenic`.
- Removing records with ambiguous classifications.
- Cleaning and combining the gene-level and submission-level datasets.
- Aggregating submission information by `VariationID`.
- Joining all the datasets to create the final DataFrame, `df_final`.

We also used SparkSQL and PySpark to answer several analytical questions:

1. Which genes have the highest number of pathogenic variants?
2. How are pathogenic and benign variants distributed across variant types?
3. Which genes have higher conflict resolution rates?
4. What is the proportion of pathogenic variants for different diseases?

### Phase 3: Machine Learning

In the final phase, we built a Random Forest classification model using Spark MLlib.

The goal was to predict whether a genetic variant is Pathogenic or Benign based on the features prepared in the previous phase.

**Features used in the model:**

- `NumberSubmitters`
- `VariantLength`
- `review_score`
- `Total_submissions`
- `Total_alleles`
- `unique_submitters`

We first performed correlation analysis to examine the relationship between the selected features and the target variable.

Then, we used `VectorAssembler` to combine the features into one feature vector and divided the dataset into:

- 70% Training data
- 30% Testing data

We created a machine learning pipeline containing VectorAssembler and a Random Forest classifier.

To find better model settings, we used `ParamGridBuilder` and `CrossValidator` with 2-fold cross-validation.

The model was tested using the following hyperparameters:

| Parameter | Values |
|---|---|
| maxDepth | 5, 10 |
| numTrees | 20, 50 |

Finally, we evaluated the model using:

- **Accuracy**
- **AUC-ROC**
- **Precision**
- **Recall**
- **F1-score**

We also extracted feature importance to understand which features contributed most to the model's predictions.

##  Model Evaluation

We used several metrics to get a better understanding of the model's performance instead of relying only on accuracy.

- **Accuracy:** Measures how many predictions were correct.
- **AUC-ROC:** Measures how well the model distinguishes between the two classes.
- **Precision:** Measures how many predicted pathogenic cases were actually pathogenic.
- **Recall:** Measures how many actual pathogenic cases were correctly identified.
- **F1-score:** Provides a balance between precision and recall.

##  Conclusion

Through this project, we gained practical experience working with large datasets and using different big data technologies together.

We used MongoDB for storing and exploring the data, PySpark and SparkSQL for cleaning and analyzing it, and Random Forest to build a model that predicts the clinical significance of genetic variants.

Overall, the project gave us the opportunity to apply Big Data concepts and Machine Learning techniques to a real-world bioinformatics problem.

