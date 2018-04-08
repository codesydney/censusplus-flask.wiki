Welcome to the Census+ wiki!

# How to contribute to census+ project

### Stage 1:
Making a separated project.

Please refer to [How to contribute to census+ project](http://codesydney.blogspot.com.au/) for details.

### Stage 2:
Add your code to the separate project into this repository (Census+) as a module of Blueprint. 

Please try [this url](http://www.censusplus.com.au/population/details/Sydney) to see an example of population subproject. There are several subprojects embedded in Census+ which return information in JSON format.

The suggested steps are as follows: 
1. Create a new branch from Census+. 
First, clone the whole [censusplus repository](https://github.com/codesydney/censusplus.git) from Github to the new directory to a local machine. Second, create a new branch for yourself and switch to the new branch. The commands are:
git checkout -b name_of_your_new_branch.
2. Add a new directory, named, say, employment, under directory app. There are already two subprojects, i.e., population and birthrate. 
3. Copy scripts in the separate project built in stage 1, for example, censusplus_nsw_employmentrate, to this directory.
4. Modify "__init__.py" under directory employment according to the file "__init__.py" in directory population or birthrate. This is a creation of Blueprint module.
5. Modify "__init__.py" under directory app. Add statements "from employment import ..." and "app.register_blueprint(...)" to register your Blueprint module into the app.
6. Run Census+ on your computer. Your part could be visited by URL like http://127.0.0.1:5000/employment/details/Sydney. If there are errors, please refer to the program under the directory population or birthrate to fix them. Or ask in the Slack group, if you have any problem. 
7. Submit your branch to GitHub and create a pull requirement. The command is:
git push origin name_of_your_new_branch
Then please send a message to [the Slack group](https://codesydney.slack.com/messages/C92UPETU1/).

### Stage 3:
Adding more panels with tables and charts into result page of Census+. 
1. Go through [the metadata file](...) to pick up the data you are interested.

2. Read the script censusplus/app/main/getpopulationdata.py. This script retrieves some census data regarding population and build a list, which include the information of tables and charts shown on the result page. 

3. Create a new script, for example, censusplus/app/main/getemploymentdata.py to show more census data on the result page.

### Stage 4:
To be determined.