# What is it and how does it work?
  * Magic
  * Heck if we know

## Getting started with POST_GRE_SQL
  Postgres (and databases in general) run just like your app! Except your back-end is now your front-end and the database is the back-end. Think of a database as an external API that you can query to store, retrieve, and change information. When you initialize your Postgres operation, it creates a suite of files and processes that manage and keep track of database configuration, contents, history, and whatever else it feels like. When a Postgres server is started up, via postgres -D <data directory>, a process is set up that listens for PostGreSQL requests sent to a configured port (default 5432) that will respond with the results of its processing.

  Our application uses [knex](http://knexjs.org/) to handle connections and queries with the database. The connection between our server and the database is seen in:

* knexfile.js
  * high-level knex configurations
* lib/
  * where we define the structure and sample data for our tables
* models/
  * where the interface between our server and that database lives
* test/
  * model functionality is briefly tested.