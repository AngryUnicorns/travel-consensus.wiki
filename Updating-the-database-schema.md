1. Make sure the node server isn't running
2. Make sure you're in the root of the repo
3. Make sure postgres is running
3. dropdb development
5. createdb development
6. node lib/schema.js
7. knex --env development seed:run
8. Profit