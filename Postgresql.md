# What is it and how does it work?
  * Magic
  * Heck if we know

## A little about POST_GRE_SQL
  Postgres (and databases in general) run just like your app! Except your back-end is now your front-end and the database is the back-end. Think of a database as an external API that you can query to store, retrieve, and change information but don't really have any control over how it does what it does. When you initialize your Postgres operation, a suite of files and processes are created that manage and keep track of database configuration, contents, history, and whatever else it feels like keeping track of. When a Postgres server is started up, via 'postgres -D <data directory>', a process is set up that listens for SQL statements sent to a configured port (default 5432) that will respond with the results of any query you send it.

  Our application uses [knex](http://knexjs.org/) to handle connections and queries with the database.

* [knexfile.js](https://github.com/travel-consensus/travel-consensus/blob/master/knexfile.js)
  * high-level knex configurations
* [lib/](https://github.com/travel-consensus/travel-consensus/tree/master/lib)
  * where we define the structure and sample data for our tables
* [models/](https://github.com/travel-consensus/travel-consensus/tree/master/models)
  * where the interface between our server and that database lives
* [test/](https://github.com/travel-consensus/travel-consensus/tree/master/test)
  * model functionality is briefly tested.

## Getting started
  A running server instance is _necessary_ to use the application with any of its **amazing** features. To get one up and running, check out the very explicit documentation at the top of the [knexfile.js](https://github.com/travel-consensus/travel-consensus/blob/master/knexfile.js) of the root project directory.

  There is a primary process you will always go through, 'initdb db/' -> 'node lib/schema.js', when initializing a fresh database. The steps then diverge based on whether you are working on **test** or **development** (you can have both). Make sure to check out those sections of the knexfile when setting it up.