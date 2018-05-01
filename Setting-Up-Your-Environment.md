Note: The following setup is for Unix / OSX environments. None of the team members (at time of writing) use Windows, so these steps may differ (or not apply at all) to Windows users. We recommend Windows users dual boot into some Linux distribution (like Ubuntu) for development.

### Tools

You'll need a JavaScript editor. This team prefers WebStorm from JetBrains.

You'll also need:
- NodeJS
- NPM
- BCrypt libraries
- Unix `diff` utility

The following is also recommended:
- PostgreSQL (for more production-like local testing)
- A SQLite3 database viewer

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
1. Set up ORCID account from https://orcid.org/
1. Clone the repository to your local machine
1. Still in the folder you cloned to, create a folder named "resources"
1. Run `export RESOURCEROOT=dirpath` where dirpath is the path to the resources folder
1. Enter the project root directory
1. Run `npm install` to download all of the project's dependencies
1. Run `node scripts/generate_orcid_file.js`.
1. Edit the created `resources/orcid_app_info.json` with the client and secret information from your ORCID account (or the Drive file)
- Set "authUrl": to the url provided by the “Authorize URL” information on the ORCID site
- Set "client_id": to the “Client ID” that is found on the ORCID site
- Set “client_secret:” to the “Client Secret” that is found on the ORCID site

1. Run `node scripts/generate_aws_config.js`.
1. Edit the created `resources/aws_ses_config.json` with the client and secret information from your AWS SES account (or the Drive file)
- Set "accessKeyId": to the AWS Access Key provided
- Set "secretAccessKey": to the AWS Secret Access Key provided

1. Run `node scripts/gen_jwt_keys.js` to generate your own public / private key pair for JSON Web Token encryption
1. Run `npm run migrate` to create the SQLite3 database file
1. Run `npm run seed` to add some required values to the database
1. Your local server should be set up now. Run `npm start` to verify your server starts without errors.

Note: The entirety of the `resources` directory is ignored by git.  
**You should never commit anything from the `resources` directory!**
