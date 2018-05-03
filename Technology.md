This page discusses how we use these technologies. For more information, dig into the documentation of the technologies themselves.

# Tools
### Node [http://nodejs.org](http://nodejs.org)

Our system is written pretty much entirely in ES6 JavaScript. We use NodeJS to run the server.

### NPM [https://www.npmjs.com](https://www.npmjs.com)

NPM handles downloading the dependencies for the system. It also allows us to define custom tasks for the server.

### SQLite3 [https://www.sqlite.org/](https://www.sqlite.org/)

We use SQLite3 for our development environment because it's easy to set up and clear. It also supports storing databases in-memory, which we make use of in our automated tests.

### PostgreSQL [https://www.postgresql.org/](https://www.postgresql.org/)

We use PostgreSQL (v9.3) in our production and (local) staging environments.

# Libraries

### Express [https://expressjs.com/](https://expressjs.com/)

Toastdos is a RESTful web application, and thus express is the web framework backbone it's built on.

### Knex.js [http://knexjs.org/](http://knexjs.org/)

Knex.js is a SQL query builder that abstracts (most) database specific stuff into a unified interface. This is useful since we use two different databases in our system. Knex requires the Node drivers for the databases it will interact with. For us, that includes the `pg` and the 'sqlite3' packages.

### Bookshelf.js [http://bookshelfjs.org/](http://bookshelfjs.org/)

Bookshelf is a further level of database abstraction on top of Knex. It gives us a clean and concise interface for making complex queries and doing table joins. It also handles table relations for us.

### Mocha [https://mochajs.org/](https://mochajs.org/)

We use Mocha for our testing framework. It gives us hooks for running tasks before and after tests, and allows us to group related tests together. Test names also support tags, which allow us to run a subset of the tests (for example, ignore tests that make use of an external API). Mocha supports returning promises from tests, which is a feature we make good use of.

### Winston [https://www.npmjs.com/package/winston](https://www.npmjs.com/package/winston)
Winston is our the logging library for our system. It gives us the option for logging on the console and on a file that can be found in the `./logs` folder. The settings for the `logger` can be found in the `./configs`.

### Chai [http://chaijs.com/](http://chaijs.com/)

Chai (specifically, the `Expect` interface) is our test assertion framework. We also the `chai-http` and `chai-subset` plugins. `chai-http` lets us easily test our server REST endpoints from a client's perspective. It also returns a promise, which is useful for Mocha since tests can reject the moment an error happens with a clearer error (rather than failing on timeout). `chai-subset` lets us easily test the values of nested objects. This is useful since base Chai doesn't support the use of the `deep` operator for `contains()`.

### Promises

Promises are an alternative to callbacks for handling asynchronous operations. Our system makes heavy use of promises, so every maintainer should have a thorough understanding of how they work. For the most part we get by using the promise features offered in ES6 itself, but in a few places we make use of [Bluebird](http://bluebirdjs.com/docs/getting-started.html) for more advanced functionality.  
We found the following quite helpful:
 - [Promise MDN Page](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise)
 - [Understanding JavaScript Promises](https://spring.io/understanding/javascript-promises)
 - [We have a problem with promises](https://pouchdb.com/2015/05/18/we-have-a-problem-with-promises.html)
