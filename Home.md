[![King of Tokyo Banner](https://i.imgur.com/uGHNVfR.png)](https://en.boardgamearena.com/gamepanel?game=kingoftokyo)
<br>
<sub>Click on the banner to go to the King of Tokyo Board Game Arena website</sub>
1. <a href="#what">What is King of Tokyo?</a>
1. <a href="#about">What is KOT WebAPI for?</a>
1. <a href="#develop">Technologies used</a>
1. <a href="#ci">Continuous Integration</a>
1. <a href="#workflow">Workflow</a>
1. <a href="#runners">Runners</a>

<a name="what" />
<br>

## What Is King of Tokyo?
King of Tokyo is a tabletop game for 2 to 6 players, designed by Richard Garfield and published by Iello. It is a fast-paced, dice-rolling game in which players take on the role of giant monsters, battling it out to become the supreme ruler of Tokyo.

In the game, players roll dice to determine the actions they can take on their turn. These actions include attacking other players, healing themselves, or gaining energy cubes, which can be used to purchase powerful cards that give the player special abilities. The first player to reach 20 victory points or be the last monster standing wins the game.

[Click here](https://cdn.shopify.com/s/files/1/0049/3351/7425/files/KOT2-rulebook_EN.pdf?1387) to go to the rulebook.

<a name="about" />
<br>

## What is KOT WebAPI for?
The KOT project is a REST API service that contains among other things, `models`, `services`, and `controllers` that allows to setup and configure a King of Tokyo board game based on the pre existing rules.
The REST API contains 'Monster', 'Player', 'Game', and more, where it's possible to retrieve, post, update, or delete data from the cloud hosted database through the endpoints we put in place.

[Click here](https://github.com/BC-LT-AT-FS-02/king-of-tokyo-webapi-team1) to check the API implementation and Team 1's CI workflow.

<a name="develop" />
<br>

## Technologies

### Development
[![C#](https://img.shields.io/badge/-C%23-5C2D91?logo=c-sharp&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![.Net](https://img.shields.io/badge/-.NET-yellow?logo=.net&logoColor=white)](https://dotnet.microsoft.com/en-us/learn)
[![VsCode](https://img.shields.io/badge/-VS%20Code-5C2D91?logo=visual%20studio&logoColor=white)](https://code.visualstudio.com)
[![xUnit](https://img.shields.io/badge/-xUnit-black?logo=Proxmox&logoColor=white)](https://xunit.net)
[![Moq](https://img.shields.io/badge/-Moq-black?logo=makerbot&logoColor=yellow)](https://github.com/moq/moq4)
[![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/docs/)
[![Swagger](https://img.shields.io/badge/-Swagger-85EA2D?logo=swagger&logoColor=black)](https://swagger.io)
[![Postman](https://img.shields.io/badge/-Postman-FF6C37?logo=postman&logoColor=white)](https://www.postman.com)

### Operations
[![Git](https://img.shields.io/badge/-Git-F05032?logo=git&logoColor=white)](https://git-scm.com)
[![Github](https://img.shields.io/badge/-Github-181717?logo=Github&logoColor=white)](https://github.com)
[![GitHub Actions](https://img.shields.io/badge/-Github%20Actions-2088FF?logo=Github%20Actions&logoColor=white)](https://github.com/features/actions)
[![UBUNTU](https://img.shields.io/badge/-Ubuntu-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com)
[![Virtual Box](https://img.shields.io/badge/-VirtualBox-183A61?logo=VirtualBox&logoColor=white)](https://www.virtualbox.org)
[![Vagrant](https://img.shields.io/badge/-Vagrant-1868F2?logo=Vagrant&logoColor=white)](https://www.vagrantup.com)
[![Docker](https://img.shields.io/badge/-docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com)
[![SonarCloud](https://img.shields.io/badge/-Sonar%20Cloud-FD3456?logo=Sonar&logoColor=white)](https://www.sonarsource.com/products/sonarcloud/)
[![NuGet](https://img.shields.io/badge/-nuget-004880?logo=nuget&logoColor=white)](https://www.nuget.org)
[![AWS](https://img.shields.io/badge/-Amazon%20AWS-232F3E?logo=amazon%20aws&logoColor=white)](https://aws.amazon.com)

<a name="ci" />
<br>

## Continuous Integration
Continuous integration (CI) is a software development practice where developers regularly merge their code changes into a central repository, and automated builds and tests are run on the resulting changes. In a game project using C#, you can use CI to ensure that code changes don't break the build and that the game continues to work as intended.
