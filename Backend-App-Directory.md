* controllers - contains the controller logic for different functionality of the website
* lib - contains logic that doesn't directly pertain to specific functionality but are helper files that controllers can call on
* middleware - logic that connects to outside sources, mostly authentication
* models - code representations of the data objects in the database
* routes - the API routes that are called by the frontend to access the controller logic
* services - scripts that deal with importing information that needs to exist into the database from outside sources, cli.js is the main script, and how to run these scripts can be found on homepage of the wiki
* views - (to be determined)
* index.js - file that calls the different sections of the server to set it up