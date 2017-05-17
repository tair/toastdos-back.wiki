### Overview
Anything (re: most things) that changes based on environment is pulled out into a configuration file. Config files are located in `config` in the root project folder. There is one file for each environment setting. Typically this is used to change database settings.

There is also an `index.js` file, whose only purpose is to switch the loaded configuration file based on the value of the `NODE_ENV` environment variable.

### Usage
You should not include any configuration file directly. Instead, `require()` the config directory itself. Node will automatically load `index.js`, which in turn will automatically load the right config file. From the `app` folder, this looks like `const config = require('../config');`.

### `NODE_ENV` values
- production - Use Amazon's PostgreSQL server. This likely won't work properly when run on your local machine.
- staging - Use your local PostgreSQL instance. See [Setting up local PostgreSQL](https://github.com/tair/toastdos-back/wiki/Setting-up-local-PostgreSQL) for more info on this.
- test - Use a SQLite3 memory database.
- development - Use a SQLite3 database file.

If `NODE_ENV` is not set, the system defaults to `development`.

### Setting `NODE_ENV`
Simply prepend `NODE_ENV=<name>` to any command. For example, you can start your own server in production mode using `NODE_ENV=production npm start`.