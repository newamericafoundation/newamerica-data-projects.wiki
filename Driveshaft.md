### Creating a New Project

To create a new project on Driveshaft, you must first create the google sheet for that project. Make sure that the project is published to the web (File > Publish to the Web) and that the sharing settings are set to "On - Public on the Web"

Then go to https://data-projects.herokuapp.com and click "Add File" on the home screen.  This will open the data projects index spreadsheet.

Add a new row to the list of projects in the spreadsheet, specifying the:
* project name,
* google drive key (found in the spreadsheet url after the /d/ - ex. https://docs.google.com/spreadsheets/d/**1r-b6R3sG05JG45YEfZZ8RqVnnfnXo8IgXM_qz0o4VLA**/)
* format (this should always be "spreadsheet"), 
* locations on s3 to publish (standard format: s3://na-data-projects/data/<PROGRAM>/<PROJECT_NAME>.json)

On the Driveshaft Home Screen click "Data Projects Index" and then "Publish to na-data-projects" to publish your changes to the project index.

You should now see your project on the Driveshaft Home Page.

### Publishing an Existing Project

An existing project can be published via the "publish to na-data-projects" button on the project page within Driveshaft.  This button then uploads a new version of the data to the relevant s3 endpoints and saves previous iterations with a hashed file name.

Alternatively, by clicking on the "Instructions" button in the top right corner of the Driveshaft homepage, a shortcut button can be added to the bookmarks bar on Chrome.  This button can then be used whenever on a google sheet to publish that sheet.



