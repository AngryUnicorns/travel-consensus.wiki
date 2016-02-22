# Miscellaneous Tools & Notes

## Requirements

- Node v 5.6.0
- react v 0.14.7
- react-dom v 0.14.7
- react-router v 2.0.0
- reactify v 1.1.1

### Installing Dependencies

From within the root directory:

```sh
npm install
npm i --save react react-dom react-router reactify
npm start
```

## [Travis CI](https://travis-ci.org/)
We are using Travis CI to test code before merging/deploying (depending on your workflow). In our workflow, each time a Pull Request is created, a build is triggered. You are able to see on the particular pull request whether the build failed or succeeded. You can also integrate your custom tests to run along with the build.

## [Fetch](https://www.npmjs.com/package/whatwg-fetch)

This is a window.fetch JavaScript polyfill. The global fetch function is an easier way to make web requests and handle responses than using an XMLHttpRequest.


## [Nodemon](https://www.npmjs.com/package/nodemon)

To monitor file changes during development.

## [Knex](http://knexjs.org/)

An SQL query builder. See more on the [Postgresql page](https://github.com/travel-consensus/travel-consensus/wiki/Postgresql).



