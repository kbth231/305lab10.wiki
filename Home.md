# Laboratory Report for Lab 10 of BAE305 Spring 2024
# Lab 10-Python and AI: Surrender your Data to out future AI Helpers
* By: Kynady Thomas and Natalie Cupples
* Date Submitted: April 23, 2025

# Summary DONE
In this lab, we used AI to create various Python functions to search for a water quality database. Our goal was to use AI to develop user-friendly code to efficiently locate specific information within an unorganized database, organize the data, and display the results.

# Materials DONE 
* A Computer (must have internet access)
* A python compiler and IDE (Anaconda Cloud, Microsoft Copilot

# Assembly/Test Procedures DONE
**Part 1-Map it**
1. Understand the station database downloaded from USGS.
   a. Download the file named station.csv from Canvas.
   b. Open the file in excel to examine the data.
   c. Take note of the headings and types of information found in the database.
   d. If using a cloud service, upload the files to the cloud environment.
2. Use your preferred LLM AI to generate a Python function that accesses the database, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition. 
3. Use your preferred LLM AI to create a map that pinpoints the location of each station in the database.

**Part 2-What's normal**
1. Understand the results database downloaded from USGS. 
   a. Downloaded named narrowresult.csv from Canvas.
   b. Open the file in excel to examine the data.
   c. Take note of the headings and types of information found in the database.
   d. If using a cloud service, upload the files to the cloud environment.
2. Use your preferred LLM AI to generate a Python function that accesses the databases, filters for a desired water quality characteristic, and plots the results. Each site should be represented as a separate line with a different color, where the Y-axis represents the measured values and the X-axis represents time.
3. Ask the LLM AI to modify the code such that you can ask for two characteristics at the same time.

**Part 3- Streamlit**
1. Set up your Streamlit environment.
   a. Open your GitHub account and make sure to keep the tab open.
   b. Go to streamlit.io. Look around the website to learn about app generation and deployment framework. 
   c. Click the Free link in the top right corner of the website to access the sign-in page.
   d. Sign in with GitHub.
   e. Authorize Streamlit Community Cloud to access your GitHub account and verify your email account.
   f. Authorize streamlit's access again and finish setting up your account.
2. Start creating the app.
   a. Switch to the tab of your GitHub account and create a new public repository to store your app code.
   b. In the new repository, add/create a new empty file within the main branch. Name it streamlit_appy.py. Commit the changes.
   c. In the Streamlit portal, click create app at the top right corner of the website. 
   d. Select the Deploy a public app from GitHub when asked.
   e. In the Repository field, select or type the name of the Repository created for your app.
   f. Choose the main branch and select the file that was just created as the Main file path.
   g. In the App URL field, you can modify the name URL of your future app. Change it to something easy to remember. 
   h. Click the Deploy button. You will get a blank page when it finishes creating the app. Make sure that the URL has the correct name.
3. Edit your app to add the functionalities required.
   a. Click the edit button (pencil icon) and wait for the GitHub Codespaces environment to be created.
   b. Ask your preferred LLM AI to help generate the app for Streamlit and copy and paste the result under the streamlit_app.py file. You will be able to run the app as soon as it is saved.
4. Debug.
   a. Use the Simple Browser window to test your app. 
   b. Install the libraries you want to use every time you open this Codespaces environment.
5. After you have successfully tested your app, add a file named "requirements.txt" to the repository. This file should contain a list of the libraries you need to install. Type each library in a separate line, and commit the file.

# Results
**Part 1**

**First AI Prompt**
|Goal|Model|Prompt|
|----------|----------|----------|
|Generate a python function that accesses the station.csv database, filters for  the names of water quality measurement sites, and displays the location information for all sites|Microsoft Copilot|Use the attached spreadsheet and generate a Python function that accesses a database called station.csv, filters for the names of water quality measurement sites, and displays the location information for all sites without repetition using the headers from the uploaded file|

**Second AI Prompt**
|Goal|Model|Prompt|
|----------|----------|----------|
|Create an interactive map that displays all of the water quality sites with names of each station|Anaconda Assistant 4.15.0|Create a map that pinpoints the location of every station in the database and install folium|

**Part 2**

**Third AI Prompt**
|Goal|Model|Prompt|
|----------|----------|----------|
|Generate a python function that accesses the station.csv database, filters for the names of water quality measurement sites, and displays the location information for all sites|Anaconda Assistant 4.15.0|Use the attached spreadsheet and generate a Python function that accesses a database called narrowresult.csv, filters for a desired water quality characteristic, and plots the results|

**Fourth AI Prompt**
|Goal|Model|Prompt|
|----------|----------|----------|
|Modify the previous code to show two graphs at once|Anaconda Assistant 4.15.0|Use the code from before and modify it such that you can ask for two characteristics at the same time|

**Part 3**

**Fifth AI Prompt**
|Goal|Model|Prompt|
|----------|----------|----------|
|Develop an app that meets all requirements of the lab|Anaconda Assistant 4.15.0|Generate a Streamlit app that allows the user to upload databases. Once a contaminant has been selected you should be able to define the range of values and dates that you want to show. After modifying the ranges, update the map showing the location of the stations with the contaminant within that range and measured during the time frame. It should also show you a trend over time of the contaminant in all the stations shown.|

Repositories Created: 
https://github.com/kbth231/Lab10-appcode.git

App URL: [Streamlit App](https://friendly-fortnight-695w55xj6vr9cr4pr-8501.app.github.dev/)

We were successful in using AI prompts to generate code and other functions. We found that using a mix of AI models (Copilot and Anaconda Assistant) was most helpful for completing the steps in the lab. The prompts listed above gave us the correct responses on the first attempt.

# Discussion
The goal of the lab was to learn how to use LLM AI to run various Python functions. For each function, we noted the prompt used to generate the code. We found that the code generated by the various LLM AI models did not complete the tasks initially. However, we were able to fix all problems by following up with the AI model. 

We had no issues completing part 3 of the lab. However, we noticed that the app was not able to be opened on other devices unless it was open on the original device. Now, the app will open on the original device, but it is not launching on any other device. We also were able to change the URL in the app settings, but that change did not transfer to the app's actual URL. 

# Conclusion
In this lab, we learned how to use AI tools to help write Python code that works with water quality data. We used different AI models to generate functions that organized the data, made graphs, and created an interactive map. While the AI didn’t always give us perfect code at first, we were able to fix the problems by asking follow-up questions and testing the results. In the end, we built a working Streamlit app that lets users explore water quality data by selecting contaminants, dates, and value ranges. This lab helped us better understand how AI can generate coding and data analysis.
