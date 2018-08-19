# Repos:
We have two repositories for our client and server sides.
These are the links 🔥 : 
* [Client side](https://github.com/nancyyli/webdev-summer2-project)
* [Server side](https://github.com/thisismichaelsmithsgithub/cs4550-project-server)

Clone them each.

# Client side

Simply open the repo on Terminal and run `npm start`


# Server Side
Open on terminal and run a clean install and package:
* `mvn clean package`
* `mvn clean install`

Now open and run the Jar file with the necessary profile properties.
* `java -jar -Dspring.profiles.active=develop target/project-DEVELOP.jar`

# Local DB Setup
This is the default application.properties profile we have set up:
* `spring:
  datasource:
    url: jdbc:mariadb://localhost:3306/cs4550
    username: cs4550
    password: cs4550
  jpa:
    hibernate:
      ddl-auto: none`

On MySQL Workbench set up a local database with the above username, password, host, and db schema.