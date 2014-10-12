# Technologies #

For this project we use the following technologies:

## Front end ##
   
* [Hogan.js](http://twitter.github.io/hogan.js/)
* [Bootstrap](http://getbootstrap.com/)

For the front end of the system, the technologies chosen are Hogan.js and Bootstrap. The reason for opting Bootstrap is because its like a standard in the web, with larger resources and community and it was developed by Twitter. On the other hand we chosen to use Hogan.js because it was created by Twitter too, and it works as a compiler for the [Mustache](http://mustache.github.io/) templating language that its characterize by being logic-less.

## Back end ##

* [MongoDB](https://www.mongodb.com/)
* [Node.js](http://nodejs.org/)
     * [Express](http://expressjs.com)
     * [Mongoose ODM](http://mongoosejs.com)
     * [Passport](http://passportjs.org/)
* [Mandrill](https://mandrillapp.com/)

In the back end, we opted to use Node.js due to everything being done asynchronously by default. Other point in favor of this technology is the fact that it's easy and is recommended because of the great integration with the MongoDB, a No-SQL database, that stores everything as JSON (JavaScript Object Notation). For managing the *routes*  we use Express, for the authentications we use Passport and for Node.js - MongoDB connection we use Mongoose, that give us the possibility to define data schematics.

For hosting the MongoDB database we use [MongoLab](http://mongolab.com/) with the objective of everyone in the team can work in the same DB. Additionally any conflicts are easily handled by MongoDB and easily corrected later by anyone in the team.

For sending emails, like account confirmation, we use [Mandrill API](http://help.mandrill.com/home).

## Version Control System ##

* [Git](http://git-scm.com/)

With Git its more easy to collaborate and work as a team due to the possibility of using different branch and later merge them into a single one.