# Future work

Here you will find details of future possible work, split into "core" and "features".

## Core
### Finish out signup/login
Attempted implementation of Passport to handle user authentication and sessions.  More on Passport can be found here: http://passportjs.org/.  Current code can be iterated on to fully implement, or another user log in and authentication method can be used.

### Based on login, make user posting dynamic
Currently, we have a hardcoded user posting suggestions and messages. When signup/login is fully implemented, these suggestions and messages should be associated with the logged-in user.

## Features

### To-do list aspect
When a new trip is created, the trip could display default "tasks". Users could remove default tasks that do not pertain to them, and create new tasks that do pertain to them.

As "decisions" are made (see below), these items could be marked complete, leaving the users with a complete vision of their progress in planning the trip. 

### Voting and decision-making

We envision that in concert with the "suggestions", future functionality could be implemented to allow users to vote on the suggestions, and ultimately come to decisions/group consensus. This could be based on majority rule, or unanimity, etc.

**For example**: The group is discussing the task "Restaurants". They need to choose two. They have added six suggestions altogether. At some point any group member could call a vote (or voting could happen on a rolling basis, depending on the implementation choice), and depending on how consensus is reached (majority, unanimous, etc), "locked" decisions would then be finalized.

### Beyond trips

The concept could be used for consensus making of many types, beyond trip planning. Upon creating a new event, the user could choose what type of event it is -- travel, a night out locally, deciding on a group project idea... ;) Each category could have individualized default tasks provided. There could also be a "free" category, to build an event from scratch.

## Special branch for diving into React

This uses a different package.json than the master, so delete the node_modules folder if you have one, switch to newBranch4Seiter and npm install, then npm start

I would recommend cloning two repos and have one on **master** and the other on branch **newBranch4Seiter** 

Uses localhost:3000

"**git branch -a**" to list all active repo branches.

"**git checkout newBranch4Seiter**" to access a refactored version of our project using es6 along with redux, flux, react-router, bcrypt, material-ui, and appcache(which means use hard reload and clear cache often). 
* Webpage is updated real-time on every sublime save.

This branch is very easy to follow along. It is well documented, intuitive, and simple to use react. Every component is separated into separate {name}.react.js file and the css is split into separate files as well for ease of use. Working auth and skeleton provided by **login-flow**.
+ (+) Has a working signup/login but is stored locally
+ (+) Has working routes

Have at it. 
- (-) Know that backend is not hooked up and this refactored webpage is using local storage. 
- (-) Have tasks map out their own chatrooms, it's not set up like that yet. 
- (-) Chatroom was still in development on last commit, it still requires a suggestion box.
- (-) This was still in development so original features are not implemented.