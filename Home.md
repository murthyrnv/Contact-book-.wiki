Welcome to the Contact-book- wiki!

A Flask Application which provides CRUD APIs for a Contact Book application.
Key Features:
* Basic Authentication with credentials provided in users table. ( admin@gmail.com - adminpw1234 , user@gmail.com - userpw1234)
* Role based restrictions for Delete and Update operations, user must have admin privileges to perform Delete or Update.
* Ability to search for a contact with name or email.
* Additional optional input to view API returns records of that page if present.
* Config.py file to monitor/change key configuration parameters in one place.


Setup:
* Install Python, setup a virtual environment and install the prerequisites using the requirements.txt file provided.
* Install and setup a MySQL server and update DB_HOST,DB_ROOT_USER and DB_ROOT_PW values in config.py.
* Import the provided contacts.sql database into the mysql server.
* Hit <flask url>/getMetaDatato get all the available REST APIs information.

Scope of improvement:
* Authenticate against an LDAP or a better AD instead of a Database, which also enables using a Flask extension like Flask jwt to provide better security instead of exposing password.
* Higher level ad better way of variable validations throughout.
* Improve pagination and Search to handle cases with potential to get unwanted or unexpected data.
