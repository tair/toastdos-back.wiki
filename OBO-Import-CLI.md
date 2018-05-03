We wrote a CLI(Command Line Interface) tool to make manually importing OBO files more manageable. The CLI tool is located at `app/services/obo_import/cli.js`. You can either use the npm task (recommended), or run this file directly (by doing `node app/services/obo_import/cli.js <...>` from the project root, not recommended).

### Usage
Shortcuts for downloading and running keyword import with the go, po, and eco OBO files.  
`npm run import go`  <= this may take a while (~20mins).  
`npm run import po`  
`npm run import eco`  
`npm run import ecomap`  

Import the specified OBO file. Note that since we're only providing a single file here, we can only run the import / update, not a deleted terms check (which requires another OBO file to diff against).  
`npm run import <filepath>`

Download / update database using OBO file at the given URL  
`npm run import <url>`