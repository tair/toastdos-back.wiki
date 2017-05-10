# Logger
We are using Winston as our logging library for our project. The logger can be found in `app/services/logger.js`. The logger has different configurations depending on what environment has been ran. These settings can be found in the `config` folder.

[Documentation for Winston can be found here](https://www.npmjs.com/package/winston).


# Log Levels
Our system's log level are set up as follows
- debug: 0
- info: 1
- warn: 2
- error: 3