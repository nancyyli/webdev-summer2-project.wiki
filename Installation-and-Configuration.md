# Repos:
We have two repositories for our client and server sides.
These are the links 🔥 : 
* [Client side](https://github.com/nancyyli/webdev-summer2-project)
* [Server side](https://github.com/thisismichaelsmithsgithub/cs4550-project-server)

Clone them each.

# Client side

Simply open the repo on Terminal and run `npm start`


# Server Side

## Database
The backend expects a MySQL database. The default configuration for the develop profile in the repo expects a user called `cs4550` with password `cs4550`. Tables can be set up by executing the SQL scripts in `src/main/resources/sql` in the backend repo.

## Server

Open on terminal and run a clean install and package:
* `mvn clean package`
* `mvn clean install`

Now open and run the Jar file with the necessary profile properties.
* `java -jar -Dspring.profiles.active=develop target/project-DEVELOP.jar`

**Note:** In order for Facebook login to work, you must provide the Spring configuration properties `facebook.clientId` and `facebook.clientSecret` which are not committed in the repo, because they are the private key to our Facebook app.