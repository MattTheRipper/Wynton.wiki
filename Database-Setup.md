# Database Setup

The application uses a MySQL database.  You can download MySQL and the workbench from their [website](https://www.mysql.com/downloads/).

When creating the database, you can use the username/password combination root/root and the database should be named "sys".  If you decide to use something different, you'll need to change the username/password and database name in the database.js file (for creating the database connection).

## Schema

The tables for the database should be setup as follows (everything is case sensitive):

### Table: users

* (p) username - varchar(45)
* email - varchar(45)
* password - varchar(45)
* fname - varchar(45)
* lname - varchar(45)
* question - varchar(45)
* answer - varchar(45)
* locked - int [0 = unlocked, 1 = locked]
* reason - mediumtext [reason for being locked]

### Table: articles

* (p)(ai) id - int
* title - varchar(45)
* author - varchar(45)
* category - varchar(45)
* content - longtext
* views - int
* draft - int [0 = published, 1 = draft]

### Table: about

* (p) id - int [should always be 1, 2, and 3]
* title - varchar(45)
* name - varchar(45)
* bio - mediumtext
* image - mediumtext

### Other Info

You should start by adding the admin user.  There are a couple of rules around the admin to protect the account (and trigger some easter eggs).  The admin's email should be **SirWynton@Wynton.com** and the username should be **SirWyntonAdmin**.


(p) denotes primary key
(ai) denotes auto increment