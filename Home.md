![King of Tokyo Banner](https://i.imgur.com/uGHNVfR.png)
1. <a href="#what">What is King of Tokyo?</a>
1. <a href="#about">What is KOT WebAPI for?</a>
1. <a href="#develop">Development Technologies</a>
1. <a href="#branching">Branching Strategies</a>
1. <a href="#ci">Continuous Integration</a>
1. <a href="#workflow">Workflow</a>
1. <a href="#runners">Runners</a>

<a name="what" />
<br>

## What Is King of Tokyo?
King of Tokyo is a tabletop game for 2 to 6 players, designed by Richard Garfield and published by Iello. It is a fast-paced, dice-rolling game in which players take on the role of giant monsters, battling it out to become the supreme ruler of Tokyo.

In the game, players roll dice to determine the actions they can take on their turn. These actions include attacking other players, healing themselves, or gaining energy cubes, which can be used to purchase powerful cards that give the player special abilities. The first player to reach 20 victory points or be the last monster standing wins the game.

[Click here to go to the rulebook](https://cdn.shopify.com/s/files/1/0049/3351/7425/files/KOT2-rulebook_EN.pdf?1387)

<a name="about" />
<br>

## What is KOT WebAPI for?
* Rest API created with ASP.NET Web API.
* Implements initial services and controllers for the game.

<a name="develop" />
<br>

## Technologies used
### Development
[![C#](https://img.shields.io/badge/-C%23-5C2D91?logo=c-sharp&logoColor=white)](https://learn.microsoft.com/en-us/dotnet/csharp/)
[![.Net](https://img.shields.io/badge/-.NET-yellow?logo=.net&logoColor=white)](https://dotnet.microsoft.com/en-us/learn)
[![VsCode](https://img.shields.io/badge/-VS%20Code-5C2D91?logo=visual%20studio&logoColor=white)](https://code.visualstudio.com)
[![Swagger](https://img.shields.io/badge/-Swagger-85EA2D?logo=swagger&logoColor=black)](https://swagger.io)
[![Postman](https://img.shields.io/badge/-Postman-FF6C37?logo=postman&logoColor=white)](https://www.postman.com)
[![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/docs/)
[![xUnit](https://img.shields.io/badge/-xUnit-black?logo=Proxmox&logoColor=white)](https://xunit.net)

### Operations
[![SonarCloud](https://img.shields.io/badge/-Sonar%20Cloud-FD3456?logo=Sonar&logoColor=white)](https://www.sonarsource.com/products/sonarcloud/)
[![Github](https://img.shields.io/badge/-Github-181717?logo=Github&logoColor=white)](https://github.com)
[![GitHub Actions](https://img.shields.io/badge/-Github%20Actions-2088FF?logo=Github%20Actions&logoColor=white)](https://github.com/features/actions)
[![Virtual Box](https://img.shields.io/badge/-VirtualBox-183A61?logo=VirtualBox&logoColor=white)](https://www.virtualbox.org)
[![Vagrant](https://img.shields.io/badge/-Vagrant-1868F2?logo=Vagrant&logoColor=white)](https://www.vagrantup.com)
[![Docker](https://img.shields.io/badge/-docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com)
[![NuGet](https://img.shields.io/badge/-nuget-004880?logo=nuget&logoColor=white)](https://www.nuget.org)
[![AWS](https://img.shields.io/badge/-Amazon%20AWS-232F3E?logo=amazon%20aws&logoColor=white)](https://aws.amazon.com)
[![UBUNTU](https://img.shields.io/badge/-Ubuntu-E95420?logo=ubuntu&logoColor=white)](https://ubuntu.com)

<a name="branching" />
<br>

## Branching Strategies

Branching strategy: **Github Flow**

We decided to use the GitHub Flow branching strategy because we needed a simple workflow that allows a small team like ours to manage the work and our development process. As the application doesn't require to support multiple versions, this flow is a perfect fit for our need.

In this strategy, we started off with the main branch that contains our production code.

Our developers create feature branches that should contain work on new features or bug fixes and that will be merged back into the main branch when the work is finished and properly reviewed. Once they are merged, these features branches will be deleted from the repository.

The main idea behind this model is keeping the main code in a constant deployable state and support continuous integration and continuous delivery processes. 

<a name="ci" />
<br>

## Continuous Integration

<a name="workflow" />
<br>

## Workflow

<a name="runners" />
<br>

## Runners