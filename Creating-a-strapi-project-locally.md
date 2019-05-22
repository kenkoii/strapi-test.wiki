# Quick Start Guide

## 1. Install Strapi globally

Please make sure Node.js and npm are properly installed on your machine.

`npm install strapi@alpha -g`

## 2. Create a database

We will run into a problem in the next step if we don't have a database created already, create a database and take note of the db name.

## 3. Create a new project

`strapi new <project-name>`

Go through the cli setup, I would advise selecting the following options for local development:
* Installation type = Custom
* Main database = MySQL

Provide other info being asked like host, port, username, pw and db name.

This step takes a while to complete, so it's a good chance for you to grab some food or a cup of coffee  ☕️

## 4. Run the app

Navigate to the created directory for your project, it should be in ./<project-name>

`cd ./<project-name>`

There are two ways in running the app:
* `strapi start` (via Strapi CLI)
* `node server.js` (recommended as it does not require strapi cli)

Running the app for the first time should open a page that takes you to the admin registration page, if this did not happen please continue to the next step.

## 5. Create an admin user

Navigate to [http://localhost:1337/admin]( http://localhost:1337/admin)
* Fill in the form.
* Click **Ready to start**

Enjoy playing around with strapi 🎉
