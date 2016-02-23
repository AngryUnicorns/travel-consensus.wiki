There are tests covering the most basic functions of the model, and no endpoint testing.

Take a look at them and see what other tests you can come up with! There's plenty of room for more.

TravisCI does not like the 'npm test' script in package.json. Use the below line to make npm test work as expected.

"test": "./test/run.sh"