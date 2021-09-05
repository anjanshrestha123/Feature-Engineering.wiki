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
**0. Raw Dataset Extraction using News Scraping:**

**Steps:**
For raw dataset extraction, we have first categorized autonomous vehicle into challenges and opportunities category. After researching for a while, we came up with four different articles: two in each category.  And that, we scrapped the 4 different articles using beautifulSoup library using python and news scraping methodology and extracted it into text files in its respective directory.

**Observation:**
	After running the both of the news scraping python file, text files have been created into its respective category folders.

<br/>

**1. Dataset Creation:**

**Steps:**
For this task, we have written a python script that reads folder named "autonomous" dynamically and fetch all the folders and reads all the files in those folders. From this data, we extracted four columns and output to a csv file i.e. folder name as **Category** column, file content as **Content** column, file name as **File_Name** column and Category column separated by File_Name with "-" as **Complete_Filename** column.

**Observation:**
	After running the data creation python file, csv file has been created having four columns File_Name, Content, Category and Complete_Filename.


**1. Dataset Creation:**

**Steps:**
For this task, we have written a python script that reads folder named "autonomous" dynamically and fetch all the folders and reads all the files in those folders. From this data, we extracted four columns and output to a csv file i.e. folder name as **Category** column, file content as **Content** column, file name as **File_Name** column and Category column separated by File_Name with "-" as **Complete_Filename** column.

**Observation:**
	After running the data creation python file, csv file has been created having four columns File_Name, Content, Category and Complete_Filename.



