# Big Data Analytics of Steam Games and Player Reviews Using PySpark

**Apache Spark | PySpark | Spark SQL | Machine Learning | NLP | Data Engineering**

## 1. Project Overview

This project implements an end-to-end big data analytics workflow using Apache Spark and PySpark to analyse Steam games, player reviews, gaming trends, pricing, player engagement, and recommendation behaviour.

The project integrates multiple datasets, data engineering, exploratory data analysis, natural language processing, statistical analysis, performance optimisation, and machine learning.

Developed as part of the MSc Artificial Intelligence programme at the University of East London.

| Project Information | Details |
|---|---|
| University | University of East London |
| Programme | MSc Artificial Intelligence |
| Module | CN7031 – Big Data Analytics |
| Completed | December 2026 |
| Project Type | Collaborative Academic Project |
| Development Environment | Google Colab |
| Processing Framework | Apache Spark (PySpark) |
| Review Records | 672,970 |
| Review Period | 2023–2024 |

## 2. Project Objectives

- Process and analyse large-scale gaming datasets using Apache Spark.
- Develop reliable data cleaning and transformation pipelines.
- Integrate multiple datasets while maintaining data integrity.
- Investigate gaming trends, pricing, player engagement, and recommendation behaviour.
- Apply NLP techniques to unstructured player reviews.
- Develop and optimise machine learning models for recommendation prediction.
- Evaluate Spark processing and performance optimisation techniques.

## 3. Dataset

The project uses the publicly available Steam dataset hosted on Hugging Face.

**Dataset source:** [Steam Dataset – Hugging Face](https://huggingface.co/datasets/frankjc2022/steam-dataset)

Three primary dataset components were used:

| Dataset | Description |
|---|---|
| Games | Game metadata, pricing, and characteristics |
| Reviews | Player reviews and recommendation labels |
| SteamSpy | Game popularity and player statistics |

The datasets were integrated using the common Steam application identifier (`appid`).

## 4. End-to-End Project Workflow

1. Dataset acquisition from Hugging Face
2. Apache Spark environment configuration
3. Data cleaning and quality validation
4. Data transformation and integration
5. Exploratory data analysis
6. Natural language processing
7. Statistical and relationship analysis
8. Spark performance optimisation experiments
9. Machine learning model development
10. Model evaluation and visualisation

## 5. Individual Contributions

**Mohammad Imtiaz Nakib**

My individual responsibilities focused on data integration, text processing, statistical analytics, and machine learning.

### Data Engineering and Integration (O1)

- Integrated Games, Reviews, and SteamSpy datasets using PySpark.
- Applied duplicate detection and identifier validation before joining datasets.
- Implemented left joins to preserve review records.
- Successfully retained all 672,970 review records without introducing join-related row multiplication.

### Natural Language Processing (A5)

- Implemented regular expression-based text cleaning.
- Extracted structured information from unstructured player reviews.
- Preserved original review text for comparison and traceability.
- Investigated the limitations of rule-based text extraction.

### Statistical and Relationship Analysis (A2)

- Investigated relationships between game pricing, playtime, and player recommendations.
- Applied game-level aggregation and correlation analysis.
- Evaluated relationships between commercial characteristics and player behaviour.
- Interpreted statistical findings while considering data quality and potential bias.

### Machine Learning and Recommendation Prediction (X6)

Developed a text classification pipeline using Spark ML to predict whether a player recommends a game based on their review.

The workflow included:

- English-language review selection
- Duplicate text and contradictory-label filtering
- Game-based training, validation, and test separation
- Text tokenisation and feature engineering
- Unigram and bigram feature extraction
- Logistic Regression classification
- Hyperparameter selection
- Model evaluation and confusion matrix analysis

## 6. Machine Learning Results

The experiment used 142,657 training examples and 37,091 test examples.

| Model | Accuracy | Macro F1 |
|---|---:|---:|
| Majority-Class Baseline | 74.74% | — |
| Initial Logistic Regression | 82.50% | 0.7093 |
| Optimised Logistic Regression | **86.36%** | **0.8078** |

### Key Achievements

- Achieved 86.36% classification accuracy.
- Improved accuracy by 11.62 percentage points over the majority-class baseline.
- Improved Macro F1 from 0.7093 to 0.8078.
- Increased minority-class recall from 38.43% to 64.33%.
- Correctly classified 32,031 out of 37,091 test examples.

The selected pipeline incorporated unigram and bigram features, improved text preprocessing, and validation-based regularisation selection.

These results demonstrate improved predictive performance rather than faster computational execution.

## 7. Technologies and Tools

| Category | Technologies |
|---|---|
| Programming | Python |
| Big Data Processing | Apache Spark, PySpark |
| Data Engineering | Spark DataFrames, Spark SQL, Parquet |
| Machine Learning | Spark ML, Logistic Regression |
| NLP | REGEX, Tokenisation, N-grams |
| Data Analysis | Statistical Analysis, Correlation Analysis |
| Visualisation | Matplotlib |
| Data Source | Hugging Face |
| Development | Google Colab, Jupyter Notebook |
| Version Control | GitHub |

## 8. Project Report

The exported HTML report contains the project implementation, source code, analytical outputs, visualisations, machine learning experiments, evaluation metrics, and individual contributions.

To explore the project, download the HTML report from this repository and open it in a web browser.

The HTML report provides a static record of the executed notebook rather than an interactive execution environment.

## 9. Limitations and Future Improvements

- The review analysis is restricted to 2023–2024.
- The machine learning experiment focuses on selected English-language reviews.
- Class imbalance affects recommendation prediction.
- An additional independent test dataset would strengthen model validation.
- Future work could explore transformer-based NLP models, multilingual classification, and cloud-based Spark deployment.

## 10. Project Contributors

This project was developed collaboratively by Group 29:

- Aftaab Ahmed Shaik
- Mohammad Imtiaz Nakib
- Suvi Shrestha
- Tanvir Ahmed Siddique

The individual contributions described in Section 5 specifically represent the work of Mohammad Imtiaz Nakib, building on the group's shared data preparation.

## 11. Acknowledgements

- University of East London
- CN7031 – Big Data Analytics
- Apache Spark and PySpark documentation
- Hugging Face and the original dataset provider
- All contributing group members

Generative AI tools supported planning, code development, debugging, and documentation, as acknowledged in the original academic report.

This repository presents academic work for educational and professional portfolio purposes.

---

**Mohammad Imtiaz Nakib**

MSc Artificial Intelligence | University of East London

[GitHub Profile](https://github.com/ImtiazNakib)
