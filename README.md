🎵 Music Listening Data Analysis using PySpark

A Big Data Analytics project built using PySpark in Google Colab to analyze large-scale music listening data. This project demonstrates distributed data processing, aggregation, filtering, and insight generation using Apache Spark.

🚀 Project Overview

This project analyzes a music listening dataset (listening.csv) using PySpark’s distributed computing capabilities.

The objective is to explore user listening behavior, identify top artists, tracks, and albums, and perform aggregations to extract meaningful insights from large datasets.

The project was developed and executed entirely in Google Colab, integrating Google Drive for dataset storage.

🎯 Objectives

Initialize and configure Spark Session in Google Colab

Load and process CSV data using PySpark

Perform data exploration and schema inference

Apply filtering operations on specific artists

Use groupBy and aggregation functions

Identify top tracks, artists, and albums

Generate insights from user listening behavior

🛠️ Technologies Used

Python

PySpark

Apache Spark

Google Colab

Google Drive Integration

Matplotlib (for visualization)

📂 Dataset

The dataset (listening.csv) contains music streaming data including:

User ID

Track Name

Artist Name

Album Name

Listen Count

🔍 Project Workflow
1️⃣ Environment Setup

Installed PySpark in Google Colab

Created SparkSession

Mounted Google Drive

Loaded CSV dataset with schema inference

2️⃣ Data Exploration

Displayed dataset using .show()

Checked dataset shape using .count()

Inspected columns and structure

3️⃣ Data Analysis & Transformations

Performed the following operations:

Selected specific columns (track_name, artist_name)

Filtered records for a specific artist (e.g., Justin Bieber)

Aggregated total listens per user

Identified top 10 users by listen count

Found most popular tracks by count

Found most popular albums by count

Sorted and limited results using orderBy() and limit()

4️⃣ Aggregation Functions Used

groupBy()

count()

sum()

orderBy()

filter()

select()

📊 Key Insights Generated

Most streamed artists

Most listened tracks

Most popular albums

Top users based on total listen count

Artist-specific listening behavior

📈 Skills Demonstrated

PySpark

Apache Spark

Big Data Processing

Spark DataFrame API

Data Cleaning & Transformation

Data Aggregation

Distributed Computing

Exploratory Data Analysis (EDA)

Google Colab Environment Setup

▶️ How to Run the Project
🔹 Option 1: Run in Google Colab (Recommended)

Open the notebook file in Google Colab

Mount Google Drive

Upload listening.csv to Drive

Update the dataset path if needed

Run all cells

🔹 Option 2: Run Locally
pip install pyspark
jupyter notebook

Then open the notebook and execute all cells.

📚 Learning Outcomes

Through this project, I gained hands-on experience in:

Working with distributed data using Spark

Performing large-scale data aggregations

Optimizing queries using Spark DataFrame API

Integrating Google Drive with Colab

Analyzing real-world structured datasets

👨‍💻 Author

Yudhvir
Aspiring Data Analyst & Machine Learning Enthusiast

🔗 GitHub: https://github.com/yudhvirr

💼 LinkedIn: https://www.linkedin.com/in/yudhvir-884aab3aa/

📧 Email: yudhvir.code@gmail.com

⭐ If you found this project helpful, consider giving it a star!
