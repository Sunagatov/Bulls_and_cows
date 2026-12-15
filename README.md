<div align="center">
  <h1>Bulls and Cows</h1>
  <p><strong>🔢 Guess a four-digit code and use the score from each attempt to narrow the search.</strong></p>
  <p>
    <a href="#how-it-works">🎮 Scoring</a> ·
    <a href="#local-setup">🚀 Local setup</a> ·
    <a href="#code-map">🗂️ Code map</a> ·
    <a href="https://github.com/Sunagatov/Bulls_and_cows/issues">🐛 Issues</a>
  </p>
  <p>
    <a href="pom.xml"><img alt="Java Servlets" src="https://img.shields.io/badge/Java_Servlets-B45309?style=flat-square"></a>
    <a href="pom.xml"><img alt="MySQL" src="https://img.shields.io/badge/MySQL-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://github.com/Sunagatov/Bulls_and_cows/releases/latest"><img src="https://img.shields.io/github/v/release/Sunagatov/Bulls_and_cows?style=flat-square&amp;logo=github&amp;label=Release" alt="Latest release"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

> 🕰️ **2018 project.** The instructions use the original toolchain. Use an isolated local environment.

<a name="release-files"></a>

## 📦 Release downloads

[Download the WAR](https://github.com/Sunagatov/Bulls_and_cows/releases/download/v2026.12.15/Bulls_and_cows-2026.12.15.war) · [Release notes](https://github.com/Sunagatov/Bulls_and_cows/releases/latest) · [SHA256SUMS](https://github.com/Sunagatov/Bulls_and_cows/releases/download/v2026.12.15/SHA256SUMS)

Prepare a local MySQL database using `mysqlDatabaseScript.txt`. This release reads `JDBC_URL`, `JDBC_USER` and `JDBC_PASSWORD` at runtime. Rename the archive to `Bulls_and_cows.war` and deploy to a javax.servlet server such as Tomcat 9.

## 🎯 Score a guess

Suppose the secret is `4271` and the guess is `4719`.

| Digit | Result | Reason |
| --- | --- | --- |
| 4 | 🟢 Bull | Correct digit in the first position |
| 7 and 1 | 🟡 Two cows | Both occur elsewhere in the code |
| 9 | No point | The code contains no 9 |

That gives **1 bull and 2 cows**. [The game logic](src/main/java/main/models/Game.java) calculates both counts and stores them in an [attempt](src/main/java/main/models/Attempt.java). Four bulls win the round.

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
