# How does our view work?

The client keeps track of two pieces of information (global state): the unique id of the trip we are currently looking at and the unique id of the task of that trip we are looking at. These pieces of information (global state) are updated via user behavior (clicking) and effect which information we request from the server. That alone is how the view is changed.

Every 2 seconds (make it faster if you want), the client asks the server for the tasks, trips, and messages related to the current global state (trip and task id). The server responds with a bunch of data, React virtually renders a new DOM with the new data and only if it detects differences does it re-render those changes. i.e., clicking a different task will update the global state task id, cause the app to send a request for that information, the server will respond with the relevant suggestions and messages, then the view re-renders based on the new data.

We want to leave this a bit open because it will be super helpful to get in and follow the flow of code and data.

Some key points:
* Server polling is initialized at the bottom of [app.js](https://github.com/travel-consensus/travel-consensus/blob/master/client/app.js)
* Server-interacting methods are held in the request/ directory and passed from the top through react components to where their event handling begins. (very debatable if this is proper)
