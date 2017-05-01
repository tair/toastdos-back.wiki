Note: The following setup is for Unix / OSX environments. None of the team members (at time of writing) use Windows, so these steps may differ (or not apply at all) to Windows users. We recommend Windows users dual boot into some Linux distribution (like Ubuntu) for development.

### Tools

You'll need a JavaScript editor. This team prefers WebStorm from JetbBrains.

You'll also need:
- NodeJS
- NPM
- BCrypt libraries
- Unix `diff` utility

The following is also recommended:
- PostgreSQL (for more production-like local testing)
- A SQLite3 database viewer

Running your own local version of the system (front end and back end) will require an [ORCID](https://orcid.org/) account with a redirect setup. This is because we do user logins through ORCID.
- Create / sign into your account
- Near the top of the page click "Developer Tools"
- Add a new redirect URI
  - Set application name to `ToastDos-back`
  - Set website URL to `http://localhost:3000`
  - Add a redirect URI for `http://localhost:8080/login`
- Copy down your client ID and secret. You'll need this in a later setup step

### Setup

1. Install all of the above stuff
1. Set up ORCID account
  1. Create / sign into your account
  1. Near the top of the page click "Developer Tools"
  1. Add a new redirect URI
    1. Set application name to `ToastDos-back`
    1. Set website URL to `http://localhost:3000`
    1. Add a redirect URI for `http://localhost:8080/login`
  1. Copy down your client ID and secret. You'll need this in a later setup step
1. Clone the repository to your local machine
1. Enter the project root directory
1. Run `npm install` to download all of the project's dependencies
1. Run `node scripts/generate_orcid_file.js`.
1. Edit the created `resources/orcid_app_info.json` with the client and secret information from your ORCID account
1. Run `node scripts/gen_jwt_keys.js` to generate your own public / private key pair for JSON Web Token encryption
1. Run `npm run migrate` to create the SQLite3 database file
1. Run `npm run seed` to add some required values to the database
1. Your local server should be set up now. Run `npm start` to verify your server starts without errors.

Note: The entirety of the `resources` directory is ignored by git.  
**You should never commit anything from the `resources` directory!**
