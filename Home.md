# Autonomous News Classifier

**Member: Anjan Shrestha ,  Aashish Pandey**
<br/>
**Course: CSCE-5222 Feature Engineering**
<br/>
**Task: ICE1**
<br/>
<br/>

This task is intended to gather data from different newspapers regarding autonomous vehicle and use supervised machine learning classification model which predicts the category of a new article. 

<br/>

The task consists of the following steps:

0. [Raw Dataset Extraction using News Scraping](https://github.com/anjanshrestha123/Feature-Engineering/tree/main/ICE1/00.%20Raw%20dataset)
1. [Dataset Creation](https://github.com/anjanshrestha123/Feature-Engineering/tree/main/ICE1/01.%20Dataset%20Creation)
2. [Exploratory Data Analysis](https://github.com/anjanshrestha123/Feature-Engineering/tree/main/ICE1/02.%20Exploratory%20Data%20Analysis)
3. [Feature Engineering](https://github.com/anjanshrestha123/Feature-Engineering/tree/main/ICE1/03.%20Feature%20Engineering)
4. [Model Training](https://github.com/anjanshrestha123/Feature-Engineering/tree/main/ICE1/04.%20Model%20Training)

<br/>

**#Process and Observation of Steps:**
<br/>
<br/>
**0. Raw Dataset Extraction using News Scraping:**

**Steps:**
For raw dataset extraction, we have first categorized autonomous vehicle into challenges and opportunities category. After researching for a while, we came up with four different articles: two in each category.  And that, we scrapped the 4 different articles using beautifulSoup library using python and news scraping methodology and extracted it into text files in its respective directory.

**Observation:**
	After running the both of the news scraping python file, text files have been created into its respective category folders.

**Screenshots:**
<br/>
<p>
  <img src="https://user-images.githubusercontent.com/36919029/132144275-5fd1d2cd-334e-47da-a178-8b09fb5e1b96.png">
  <i>Opportunities Screenshot</i>
</p>
<br/>
<p>
  <img src="https://user-images.githubusercontent.com/36919029/132144276-ab248ef5-d03e-466d-9acf-a2a6107cf62d.png">
  <i>Challenges Screenshot</i>
</p>
<br/>

**1. Dataset Creation:**

**Steps:**
For this task, we have written a python script that reads folder named "autonomous" dynamically and fetch all the folders and reads all the files in those folders. From this data, we extracted four columns and output to a csv file i.e. folder name as **Category** column, file content as **Content** column, file name as **File_Name** column and Category column separated by File_Name with "-" as **Complete_Filename** column.

**Observation:**
	After running the data creation python file, csv file has been created having four columns File_Name, Content, Category and Complete_Filename.

**Screenshots:**
<p>
  <img src="https://user-images.githubusercontent.com/36919029/132144384-da52efd5-5870-4cbc-88a8-f2afebdfc89b.png">
  <i>News Dataset CSV Screenshot</i>
</p>
<br/>


**2. Exploratory Data Analysis:**

**Steps:**
Using the CSV file generated with previous step, we have done some exploratory Data Analysis using the jupyter file. Also, pickle file has been generated to store data for further processing.

**Observation:**
	After running the Exploratory data analysis python file, distribution bar and charts have been created for number of news articles in each category and its news length and pickle file has been created.

**Screenshots:**
<p>
  <img src="https://user-images.githubusercontent.com/36919029/132144489-9531e738-cf85-46f5-98dd-eb9835239527.png">
  <i>Bar Chart for News Length</i>
</p>
<br/>
<p>
  <img src="https://user-images.githubusercontent.com/36919029/132144490-11f88c76-7724-4d8c-9830-4ac8c9095d90.png">
  <i>News Length Distribution</i>
</p>
<br/>

**3. Feature Engineering:**

**Steps:**
Using the pickle file generated with previous step, we have ran the python file for doing feature processing. We have following 4 steps to perform this processing.
<br/>
a. Text Cleaning and Prepartion: For cleaning special characters, downcasing, punctuation signs. possessive pronouns and stop words removal and lemmatization.<br/>
b. Label coding: For creation of a dictionary to map each category to a code (0 for opportunities and 1 for challenges).<br/>
c. Train-test split: For testing the models on unseen data.<br/>
d. Text representation: For using of TF-IDF scores to represent text.<br/>

**Observation:**
	After running the Feature Engineering python file, text has been cleaned, categories have been coded, models have been trained/tested and texts have been represented. Also, pickle files have been generated for further processing.

**Screenshots:**
<p>
  <img src=https://user-images.githubusercontent.com/36919029/132144682-6a372a4f-82d7-419f-b885-0d57a9e91666.png>
  <i>Challenges Category</i>
</p>
<br/>

**3. Feature Engineering:**

**Steps:**
Using the pickle file generated with previous step, we have ran the python file for doing feature processing. We have following 4 steps to perform this processing.
<br/>
a. Text Cleaning and Prepartion: For cleaning special characters, downcasing, punctuation signs. possessive pronouns and stop words removal and lemmatization.<br/>
b. Label coding: For creation of a dictionary to map each category to a code (0 for opportunities and 1 for challenges).<br/>
c. Train-test split: For testing the models on unseen data.<br/>
d. Text representation: For using of TF-IDF scores to represent text.<br/>

**Observation:**
	After running the Feature Engineering python file, text has been cleaned, categories have been coded, models have been trained/tested and texts have been represented. Also, pickle files have been generated for further processing.

**Screenshots:**
<p>
  <img src=https://user-images.githubusercontent.com/36919029/132144682-6a372a4f-82d7-419f-b885-0d57a9e91666.png>
  <i>Challenges Category</i>
</p>
<br/>



