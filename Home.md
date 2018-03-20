Welcome to the Census+ wiki!

# How to contribute to census+ project

### Stage 1:
Making a separated project according to the introduction in:
[How to contribute to census+ project](http://codesydney.blogspot.com.au/)

### Stage 2:
Add your code to the separate project into this repository (Census+) as a module of Blueprint. 

Please try [this url](http://www.censusplus.com.au/population/details/Sydney) to see an example of population subproject. There are several subprojects embedded in Census+ which return information in JSON format.

The suggested steps are as follows: 
(1) Create a new branch from Census+. 
(2) Add a new directory, named, say, employment, under directory app. There are already two subprojects, i.e., population and birthrate. 
(3) Copy your scripts in censusplus_nsw_employmentrate to this directory.
(4) Modify "__init__.py" under directory employment according to the file "__init__.py" in directory population or birthrate. This is a creation of Blueprint module.
(5) Modify "__init__.py" under directory app. Add statements "from employment import ..." and "app.register_blueprint(...)" to register your Blueprint module into the app.
(6) Run Census+ on your computer. Your part could be visited by URL like http://127.0.0.1:5000/employment/details/Sydney. If there are errors, please refer to the program under the directory population or birthrate to fix them. Or ask in the Slack group, if you have any problem. 
(7) Submit your branch to GitHub and create a pull requirement. Then please send a message here.

### Stage 3:
Adding more panels with tables and charts into result page of Census+. I will explain the used data structure and program structure later.

### Stage 4:
To be determined.