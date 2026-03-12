# PDS 2024 Capstone Design I – Applied Project 🚀

## 👩‍💻 Team Members
2021111691 NaHyun Bae  
2023111774 DaWon Kong  
2023111777 SuJi Kim  
2023111802 Seohyun Yun  


---

## 📖 Project Overview
This project aims to propose strategic insights to improve the adoption rate of abandoned dogs by utilizing data analysis and machine learning techniques.

---

## 🐾 Background
The issue of abandoned animals is not only an ethical dilemma but also a complex social problem that causes financial costs and inefficient use of resources.

To increase adoption rates and improve the efficiency of animal protection systems, in-depth analysis and predictive modeling based on data are required.

This project aims to derive meaningful insights about adoption characteristics through:

- Data Crawling
- Data Preprocessing
- Data Analysis
- Data Visualization
- Machine Learning Modeling

These results can serve as a foundation for developing efficient solutions in the future.

---

## 🌟 Expected Outcomes

1. **Increase Adoption Rate**  
   Improve adoption outcomes by analyzing adoption-related characteristics using data.

2. **Cost Reduction**  
   Improve operational efficiency of animal shelters.

3. **Problem Mitigation**  
   Contribute to solving the abandoned animal issue and improving ethical awareness.

4. **Data-driven Decision Making**  
   Propose a data-based adoption management system.

---

## ✅ Capstone I Progress

### 1. Data Crawling
Collected data including:

- Age
- Weight
- Gender
- Neutering status
- Dog breed

### 2. Data Preprocessing

- Converted birthdate → age
- Normalized and cleaned weight data
- Processed gender and neutering status
- Organized breed data

### 3. Data Visualization

Completed visualization of:

- Age distribution
- Gender ratio
- Breed distribution

---

## 🔄 Additional Development and Improvements

### 1. Crawling Code Improvements  
*ver. 2024 data*

- Automated crawling process
- Applied parallel processing
- Updated according to the latest API and website structure changes


### 2. Data Preprocessing Optimization  
*ver. 2023 data*

- Optimized dataset merging and duplicate removal
- Converted preprocessing pipeline into reusable functions
- Additional feature preprocessing (e.g., text data tokenization)

Enhancements include:

- Text cleaning and feature extraction using **GPT API**
- Korean text quality improvement using **Konlpy** and **Hanspell**

---

### 3. Visualization Improvements  
*ver. 2023 data*

Added insight-oriented visualizations.

Implemented:

- **Bar charts** – distribution of gender and neutering status
- **Histograms** – age and weight distributions
- **Pie charts** – color data distribution
- **Word cloud** – word frequency visualization based on feature data and species data

---

### 4. Model Implementation  
*ver. 2023 data*

Implemented machine learning and NLP models:

- **Sentiment Analysis Model (koBERT)**  
  Classifies sentiment into positive, negative, and neutral.

- **Adoption Classification Model (Decision Tree)**  
  Predicts adoption status using two dataset versions to compare performance and identify important features.

---

## 🛠 Tech Stack

### 🚀 Data Crawling
- pandas
- selenium
- BeautifulSoup
- requests
- re
- concurrent.futures

### 🔧 Data Preprocessing
- pandas
- numpy
- Konlpy (Okt)
- Hanspell
- tqdm
- multiprocessing
- datetime
- OpenAI API
- subprocess

### 📈 Data Visualization
- pandas
- matplotlib
- wordCloud
- random
- csv
- collections.Counter

### 🧠 Model Training
- pandas
- sklearn
- transformers (koBERT)
- torch

---

## 📂 Project Structure

### data_crawling
Code for crawling data from:
- Naver Cafe
- Ministry of Agriculture API
- Seoul Welfare Support Center API

📄 crawlingNote  
https://github.com/stoney109/PDS_2024_01/blob/main/data_crawling/crawlingNote.md


### data_preprocessing
Handling missing values and cleaning datasets.

📄 preprocessingNote  
https://github.com/stoney109/PDS_2024_01/blob/main/data_preprocessing/preprocessingNote.md


### visualization
Scripts and results for data visualization.

📄 visualizationNote  
https://github.com/stoney109/PDS_2024_01/blob/main/visualization/visualizationNote.md


### models
Decision Tree model training results and koBERT usage results.

📄 modelsNote  
https://github.com/stoney109/PDS_2024_01/blob/main/models/modelsNote.md


### resource
Datasets and additional resources used in the project.

📄 resourceNote  
https://github.com/stoney109/PDS_2024_01/blob/main/resource/resourceNote.md

---

## 📌 Note

This project was developed as part of the **PDS 2024 Capstone Design I course**.
