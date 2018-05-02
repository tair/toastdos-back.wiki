The following scripts can be run with `npm run <name>`. For example, `npm run migrate`.

You can also prepend `NODE_ENV=<name>` to run the command with a different environment config. For example `NODE_ENV=staging npm run migrate` will run the database migration on your local PostgreSQL server, instead of the SQLite database. See [Environment Configuration](https://github.com/tair/toastdos-back/wiki/Environment-Configuration) for more details.

- **start** - Start a local instance of the server. Also works with `npm start`.
- **test** - Run the automated tests, automatically using the `test` environment. Also works with `npm test`.
- **eslint** - Run the linting service. This cleans up formatting errors in the code. 
- **docs** - Run the documentation generation tool.
- **coverage** - Run the code coverage tool
- **migrate** - Run the database migration files. This is necessary for fresh databases.
- **seed** - Imports seed data into the database. In production, this just adds our enum table rows. In other environments, this also adds some sample data.
- **daemon** - Starts the OBO keyword import service. [More information](https://github.com/tair/toastdos-back/wiki/OBO-keyword-import-pipeline#daemon).
- **import** - Runs the OBO CLI tool. [More information](https://github.com/tair/toastdos-back/wiki/OBO-Import-CLI).
- **export** - Runs the data export tool. This runs nightly on the production server to update the export file.
- **assign-roles** - Runs the role assignment CLI tool. [More information](https://github.com/tair/toastdos-back/wiki/Role-assignment-CLI)