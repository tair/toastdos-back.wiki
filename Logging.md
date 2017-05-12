# Logger
We are using Winston as our logging library for our project. The logger can be found in `app/services/logger.js`. The logger has different configurations depending on what environment has been ran. These settings can be found in the `config` folder. An example of the logger config is found below.
'''
	logger: {
		level: 'debug',
		levels: {
			'debug': 0,
			'info': 1,
			'warn': 2,
			'error': 3
		},
		name: 'developement-log',
		filename: './logs/development.log',
		json: false,
		timestamp: tsFormat
	}
'''
Our `logger` doesn't use the Winston's customization level. The customized setting can be found in `levels`. Above this there is `level`. That means this development environment will output any log that has a level of debug or blow. In this cause `debug, info, warn` and `error` will be logged. The `name` is to define this transport which is unique for Winston's setup. In this transport we have a `filename`. This defines where the logs would be found. `json` is set false so it doesn't output in a json format. `timestamp` places a time stamp for each log with `tsFormat` being defined as `const tsFormat = () => (new Date()).toLocaleTimeString()`. This time setting is received from the system.

[Documentation for Winston can be found here](https://www.npmjs.com/package/winston).

# Log Levels
Our system's log level are set up as follows (0: highest -> 3:lowest )
- debug: 0
- info: 1
- warn: 2
- error: 3

These levels are defined in each config file found in the `config` folder. The actual is done from the `log/responses.js`. In general any client error is defined with info and any server errors are reported at the error level.