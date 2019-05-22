# Quick Start Guide

## 1. Install Strapi globally

Please make sure Node.js and npm are properly installed on your machine.

`npm install strapi@alpha -g`

## 2. Create a database

We will run into a problem in the next step if we don't have a database created already, create a database and take note of the db name.

## 3. Create a new project

`strapi new cms`

Go through the cli setup, I would advise seleceting the following options for local development:
* Installation type = Custom
* Main database = MySQL

Provide other info being asked like host and port and db name.

## 4. Create an admin user

Navigate to [http://localhost:1337/admin]( http://localhost:1337/admin)
* Fill in the form.
* Click **Ready to start**
