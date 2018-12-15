# Backend

Note: The following setup is for Unix / OSX environments. Windows users should set up WSL (Windows Subsystem For Linux) or use a Linux VM.

### Tools

You'll need a JavaScript editor. This team prefers VS Code. We have automatic linting support in the repository set up.

You'll also need:
- NodeJS v8+
- NPM
- Angular CLI
- Unix diff command (used for import)
- BCrypt libraries

The following is also **highly** recommended:
- PostgreSQL (for more production-like local testing)
    - See [this setup guide.](https://github.com/tair/toastdos-back/wiki/Setting-up-local-PostgreSQL)
- A SQLite3/Postgres database viewer (We recommend DBeaver)

### ORCID setup
Running your own local version of the system (front end and back end) will require an [ORCID](https://orcid.org/) account with a redirect added. This is because we do user logins through ORCID.
- (if you have access to the project Google Drive, the data for this is stored in the ORCID/AmazonSES Auth Info file, and you only need to create your ORCID account and then move to the next section)
- Create / sign into your account
- Near the top of the page click "Developer Tools"
- Add a new redirect URI
  - Set application name to `ToastDos-back`
  - Set website URL to `http://localhost:3000`
  - Add a redirect URI for `http://localhost:8080/login`
- Copy down your client ID and secret. You'll need this in a later setup step

### Setup

1. Install all of the above tools
1. Set up ORCID account from https://orcid.org/ or use supplied credentials
1. Clone the repository to your local machine
1. Above the project root, create a folder named "resources"
1. Run `export RESOURCEROOT=dirpath` where dirpath is the path to the resources folder
1. Run `export NODE_ENV=staging` if using PostgreSQL *(recommended)*
    - You should add these to a script or in your shell's startup profile. (eg `.bashrc`)
1. Enter the project root directory
1. Run `npm install` to download all of the project's dependencies
1. Run `node scripts/generate_orcid_file.js`.
1. Edit the created `resources/orcid_app_info.json` with the client and secret information from your ORCID account (or the Drive file)
    - Set "client_id": to the “Client ID” that is found on the ORCID site
    - Set “client_secret:” to the “Client Secret” that is found on the ORCID site
1. Run `node scripts/generate_aws_config.js`.
1. Edit the created `resources/aws_ses_config.json` with the client and secret information from your AWS SES account (or the Drive file)
    - Set "accessKeyId": to the AWS Access Key provided
    - Set "secretAccessKey": to the AWS Secret Access Key provided
1. Run `node scripts/gen_jwt_keys.js` to generate your own public / private key pair for JSON Web Token encryption
1. Run `npm run migrate` to create the SQLite3 database file
1. Run `npm run seed` to add some required values to the database
1. Run the initial OBO imports found [here](https://github.com/tair/toastdos-back/wiki/OBO-Import-CLI)
1. Your local server should be set up now. Run `npm start` to verify your server starts without errors.

Note: The entirety of the `resources` directory should be outside the project directory, as it is shared with the front end.

**You should never commit anything from the `resources` directory!**

# Frontend

### Setting Up Your Environment

Before getting started you must have NodeJS and NPM installed. (They usually come packaged together).  You will also need Angular CLI.

After cloning the repo, cd into the project directory and run `npm install`. This will install all required dependencies for the project to run, the first install might take a few minutes.

If you peek inside the `package.json` file you'll see the list of dependencies. This is where the npm install command reads from to resolve what dependencies to install.

This is pretty much everything needed to start developing for the client locally.

### Generate Orcid App Config

GOAT uses OAuth with ORCID for authentication. In order for users to authenticate with your app, you'll need to set some configuration options.

Running `node ./scripts/generate_orcid_file.js` will generate a boilerplate orcid config file in your `resources/` directory called `orcid_public_info.json`. If you open this file up you can edit it with the appropriate details. The client config only needs the redirect URL. See backend docs for setting up an orcid App [here](https://github.com/tair/toastdos-back/wiki/Setting-Up-Your-Environment).
- Set "authUrl": to the url provided by the “Authorize URL” information on the ORCID site

### Starting the Development Server

Once you've installed all the dependencies, simply run `ng serve` in the project root and the development server will start.

Once your frontend is done compiling you'll be able to browse it at [http://localhost:4200](http://localhost:4200). As you save changes to your code, it should automatically refresh your browser to reflect your changes, you do not need to restart the development server each time you change your code.

**The default development expects the backend to also be running locally at port 3000. See the config folder for where this is set.**