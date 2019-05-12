# ModelKB DB - DeepData

***

### Team Members
**Brett Recker** - Class ID: 22 <br>
**Redwan Al Badawi** -  Class ID: 1

## A Database System for Deep Learning 
Deep learning experiments provide a rich set of artifacts which include the model’s architecture, the weights of the models, a set of hyperparameters, and several other files.  We were tasked with building a database system that can handle storing these artifacts, query and retrieve these artifacts in a team manner, and provide the capability to compare two or more versions in the database.


## Project Goal
Our objective was to create a user friendly web application for uploading Deep Learning experiments and also provide users with the ability to view existing experiments from all projects.  We also tried to implement functionality for comparing artifacts between two or more experiments.

## Technologies and Applications

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/final_report/Technologies_and_Applications.PNG)

## Architecture

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/final_report/Architecture.PNG)


### Login/Register UI 
Below is our Login page UI : 
![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Diagrams/header-login.png)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Diagrams/register-page.png)

## The Upload and Display for model file 

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/modelkb_page_multiple_uploads.png)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/upload_route_12_files.png)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/display_selected_files.png)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/mongodb_files_uploaded.png)

Also added two drop downs to the page for searching/selecting experiments and displaying their associated artifacts:

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/modelkb_html.png)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/modelkb_typescript.png)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/project_experiment_select.png)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/hyperlinks_display.png)

This required a new get route to be added to the app.js file for returning all collections in MongoDB:

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/new_route_to_display_all_collection.png)

Clicking these links will open the artifacts in a separate window:

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/links_open.png)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/metadata_displays.png)

Clicking the hyperlink for a .h5 file automatically downloads it:

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/Increment%204/h5_file_downloads.png)

##Search Part

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/final_report/search.PNG)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/final_report/search2.PNG)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/final_report/code.PNG)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/final_report/code2.PNG)

##Chart For Compare part

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/final_report/chart.PNG)

![](https://github.com/RedwanAlbadawi/CS5551Project/blob/master/final_report/chart2.PNG)


## Outcome

This project was a lot of work but helped me learn so much.  While I did not have time to deploy my app using Heroku, I still plan to complete this before the final project submission.  Also, I was not able to implement the compare functionality but since my project features a simple API, it allows for easily adding more functionality in the future.


