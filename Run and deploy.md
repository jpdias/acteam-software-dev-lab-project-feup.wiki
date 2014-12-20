### Local machine dependencies: ###
* Nodejs  (server)
* Npm (dependencies manager)
* Mocha (Unit Tests)
* Grunt-cli (JavaScript Task Runner)

### How to install and run ###

Since you already have *NodeJS* and *NPM* installed on your machine you need to:


```
#!shell

npm install -g grunt-cli

npm install -g mocha

```

And, as usual, on the project folder you need to run:


```
#!shell

npm install

```

Then to run and develop locally you can do on console:

```
#!shell

grunt

```
- This will run the *default* *grunt* configuration witch runs the *node* server and the *watch* module that is like *nodemon* but a little more powerful.

To deploy to the heroku app server:

```
#!shell

grunt deploy

```
- This will run the *deploy* *grunt* configuration witch runs the *node* server, then runs the unit tests and if everything is successfully pushes to the *deploy branch* and to the *heroku* app server.

## The server is running on: [https://acteam.herokuapp.com/](https://acteam.herokuapp.com/) ##