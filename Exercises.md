By doing the exercises on this page you will be able to better understand how to work with AngularJS, Composer, Git, Laravel, NPM, Webpack, etc. The repository contains branches relating to the exercises as a last resort if you can not solve the problem through other means.

## How to use the repository
To use the repository as a guide perform the following actions either using the command line or a Git UI such as SourceTree:
1. Clone the repository.
2. Fetch all branches and tags.
2. Check out the exercise problem tag
```
git clone git@github.com:the-paulus/webapp-tutorial.git
git fetch
git checkout -b 01-composer-work problem
```
----
### 01. Composer
Use composer to create a new project and set the following in **composer.json**. When done commit your changes and compare them with the **01-composer-solution** tag.
   1. Name of the project
   2. Description
   3. Keywords
   4. Add yourself as an author

### 02. User Authentication
Create a feature that allows a user to login, register, and reset their password. Controllers, models, routes, and templates are required for this to work.

### 03. User Groups and Permissions
Create a model and Controller for Groups and just a model for Permissions. Users should belong to groups and each group has different permissions both of which can be created and assigned by an administrator. Create a database seeder that will populate the users table with an admin account that belongs to the administrators group. Coding anything for the controllers can be skipped for now.

### 04. Settings and Group Settings
Just like users and user groups, create a model for settings and setting groups. Each setting should have a name, description, weight, and a value. Only one setting can be assigned to one setting group. The setting group should have a name, description, and weight.

### 05. Create Laravel Resource Controller
In the previous exercises you were asked to create models and controllers. For every model that was previously created you will need a resource controller for it. Each resource should have an index, create, store, show, edit, update, and destroy method that returns a JSON object. 

### 06. PHPUnit Tests
Write two unit tests that will test the functionality of the user group and the permission models. Things to test for are but not limited to:
- Creating a user
- Creating a user as an unauthenticated user
- Creating a user as a user a user that doesn't have permission to create users.
- Unauthenticated users cannot access the user

### 07. Add AngularJS2
Install the following packages using the `npm` command:
- @angular/cdk
- @angular/common
- @angular/core
- @angular/material
- angular-ui-bootstrap
- rxjs
- zone.js

### 08. Create Angular Views

