Welcome to the Census+ wiki!

# How to contribute to census+ project

### Stage 1:
Making a separated project.<br>

Please refer to [How to contribute to census+ project](http://codesydney.blogspot.com.au/) for details.<br>

### Stage 2:
Add your code to the separate project into this repository (Census+) as a module of Blueprint. <br>

Please visit [this url](http://www.censusplus.com.au/population/details/Sydney) to see an example of the population subproject. There are several subprojects embedded in Census+ which return information in JSON format.<br>

The suggested steps are as follows: <br>
1. Create a new branch from Census+. <br>
First, clone the whole [censusplus repository](https://github.com/codesydney/censusplus.git) from Github to the new directory to a local machine. Second, create a new branch for yourself and switch to the new branch. The command is:
git checkout -b name_of_your_new_branch. <br>
2. Add a new directory, named, say, employment, under the directory app. There are already two subprojects, i.e., population and birthrate. <br>
3. Copy scripts in the separate project built in stage 1, for example, censusplus_nsw_employmentrate, to this directory.<br>
4. Modify "__init__.py" under directory employment according to the file "__init__.py" in directory population or birthrate. This is the creation of a Blueprint module.<br>
5. Modify "__init__.py" under directory app. Add statements "from employment import ..." and "app.register_blueprint(...)" to register your Blueprint module into the app.<br>
6. Run Census+ on your computer. Your part could be visited through a URL that looks like http://127.0.0.1:5000/employment/details/Sydney. If there are errors, please refer to the program under the directory population or birthrate to fix them, or ask in the Slack group, if you have any problems. <br>
7. Submit your branch to GitHub and create a pull requirement. The command is:<br>
"git push origin name_of_your_new_branch",<br>
then please send a message to [the Slack group](https://codesydney.slack.com/messages/C92UPETU1/).<br>

### Stage 3:
Adding more panels with tables and charts into the result page of Census+. <br>

(Before starting coding, please create a new branch from Census+ and work on the new branch. The new branch could be pushed and create pull request regularly, rather than submitting after all functions are realized. After a pull request is merged, please create a new branch from new master version and continue to work on the new branch again.)<br>

1. Go through the metadata file "metadata_stats_g.csv" in [here](https://github.com/codesydney/censusplus/tree/master/doc) to pick up the data you are interested in. We could discuss in Slack to make sure that the required data is ready in Heroku database.<br>

The metadata file includes the following fields:<br>
sequential_id, (This is the field name for this data item)<br>
short_id, (This is a short description of this data item) <br>
long_id, (This is a long description of this data item and shown in panel heads on the result page)<br>
table_number, (This the table name, which includes this data item)<br>
profile_table, <br>
column_heading_description (Another brief description of the data item)<br>

For example the row:<br>

G3,Tot_P_P,Total_Persons_Persons,G01,G01a,Persons<br>

means that: <br>
Populations (described as Total Persons) of suburbs are in the field G3 of table census_2016_data.ssc_g01.<br>

Until now, the data items G1 to G36 have already been shown on the result page. <br>

The data in ssc_g01, ssc_g02 and ssc_g03 has already been uploaded to Heroku, so I suggest you to pick up some data from these three tables first. In the future, we plan to combine all data items (from G1 to G8616) into ssc_g01.<br>

2. Read the script censusplus/app/main/getpopulationdata.py. <br>

The script retrieves some census data regarding population and returns a list (response2_list), which includes the information of tables and charts shown on the result page. The returned list is used by censusplus/app/main/view.py. See the following line in function index():<br>
result_data = get_population_data(input_ssc, input_suburb);<br>
And the list will be put into censusplus/app/main/template/result.html and become tables and charts. See the code after "{% for item in result_data %}" in the result.html<br>

The data structure returned from get_population_data is as follows. <br>
```
[
    {
            no=1,
            maptype=values,
            description=Total Persons Persons,
            id=g3,
            type=Persons,
            numoftable=1,
            table=[
                    [suburb, year, value],
                    [Summer Hill, 2016, 7311.0]
                    ]
            numofchart=1,
            chart=chart_g3_01.png,
    },
    {
             no=2,
              ...
    }
]
```
Now the data structure only support one table and one chart for each panel. The image chart_g3_01.png is created by create_population_chart_g3 in getpopulationdata.py based on related census data.<br>

3. Add new script.<br>

Create a new script, for example, "censusplus/app/main/getlanguagedata.py", to add more item to the above data structure with no=4, no=5 and so on. Thus, more census data items (for example, the data item G61-G66 regarding langauge in the metadata file) can be shown on the result page. After the new code is uploaded to Heroku, the work in this stage can be seen under [censusplus.com.au](http://www.censusplus.com.au/).<br>


### Stage 4:
To be determined.<br>