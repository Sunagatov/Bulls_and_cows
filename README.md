# Bulls and Cows

A Java web version of the code-breaking game, built with Servlets, JSP and MySQL.

<p>
  <a href="https://buymeacoffee.com/lucky_1uck">
    <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
  </a>
</p>

## How it works

Players submit guesses for a secret code and receive feedback about matching
digits. The application includes sign-in, registration, game pages and models
for attempts and game statistics.

## Stack

Java 8 · Java Servlets · JSP · MySQL 8 · Maven

## Local setup

1. Install JDK 8, Maven, MySQL 8 and a `javax.servlet`-compatible servlet container, such as Tomcat 9.
2. Create the local `bulls_and_cows` database and apply [mysqlDatabaseScript.txt](mysqlDatabaseScript.txt).
3. Configure the local JDBC connection in [ConnectionManager.java](src/main/java/main/dao/ConnectionManager.java).
4. Build the WAR:

   ```bash
   mvn package
   ```

5. Deploy `target/Bulls_and_cows.war` to the container and open `/Bulls_and_cows/` on its HTTP port.

The project uses the older `javax.servlet` API; Jakarta-only containers require
a migration rather than a direct WAR deployment.

## Code map

| Location | Responsibility |
| --- | --- |
| [models](src/main/java/main/models) | Game, guesses, users and statistics |
| [servlets](src/main/java/main/servlets) | Game and authentication requests |
| [dao](src/main/java/main/dao) | MySQL connections and user persistence |
| [webapp](src/main/webapp) | JSP screens and servlet configuration |

## ☕ Support the project

If this project helps you learn or build, you can support its development.

<p>
  <a href="https://buymeacoffee.com/lucky_1uck">
    <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
  </a>
</p>
