[![King of Tokyo Banner](https://i.imgur.com/uGHNVfR.png)](https://en.boardgamearena.com/gamepanel?game=kingoftokyo)
<br>
<sub>Click on the banner to go to the King of Tokyo Board Game Arena website</sub>
1. <a href="#what">What is King of Tokyo?</a>
1. <a href="#about">What is KOT WebAPI for?</a>
1. <a href="#develop">Technologies used</a>
1. <a href="#branching">Branching Strategies</a>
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

## Technologies used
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


<a name="branching" />
<br>

## Branching Strategies

[**Github Flow**](https://docs.github.com/en/get-started/quickstart/github-flow)

We decided to use the GitHub Flow branching strategy because we needed a simple workflow that allows a small team like ours to manage the work and our development process. As the application doesn't require to support multiple versions, this flow is a perfect fit for our need.

In this strategy, we started off with the main branch that contains our production code.

Our developers create feature branches that should contain work on new features or bug fixes and that will be merged back into the main branch when the work is finished and properly reviewed. Once they are merged, these features branches will be deleted from the repository.

The main idea behind this model is keeping the main code in a constant deployable state and support continuous integration and continuous delivery processes. 

<a name="ci" />
<br>

## Continuous Integration
Continuous integration (CI) is a software development practice where developers regularly merge their code changes into a central repository, and automated builds and tests are run on the resulting changes. In a game project using C#, you can use CI to ensure that code changes don't break the build and that the game continues to work as intended.

<a name="workflow" />
<br>

## Workflow
Since we're using GitHub as our versioning and hosting software, we are using GitHub Actions to run our workflow.
The project is relatively small and the workflow is not that lengthy, for this reason, Team 1 decide to split the workflow into two separate files that runs two separate actions.

One runs on GitHub's hosted runner and is triggered when a new pull request is opened or when code is pushed to the `main` branch. The workflow consists of a single job with a number of steps that are run on an Ubuntu machine.

The steps in the job perform the following tasks:

1. Check out the code from the repository.
2. Install .NET Core SDK 6.0.
3. Restore any tools specified in the `dotnet-tools.json` file.
4. Build the code.
5. Check for any formatting issues in the code.
6. Run tests and generate a code coverage report.
7. Upload the test results and code coverage report as artifacts.
8. Perform static code analysis using SonarQube.
9. Check the quality gate status of the code analysis.
10. Build, pack, and push a NuGet package for the code.
<br>
The other is much simpler, it runs on a self-hosted runner and is triggered when code is pushed to the `main` branch.
The workflow also consists of a single job with two important steps that are run on a machine belonging to one of Team 1 members.

The steps in the job perform the following tasks:

1. Set the `MASTER_VERSION` and `LESSER_VERSION` environment variables based on the value of the `GITHUB_RUN_NUMBER` variable. (This action will result in a version value similar to "v0.30" or "v1.01").
2. Build a Docker image using `docker-compose`, log in to Docker Hub using the provided Docker Hub username and token stored in a GitHub secret, tag the image, push the image to Docker Hub, remove the local copy of the image and log out. The image is given a version number based on the values of the `MASTER_VERSION` and `LESSER_VERSION` variables.

<a name="runners" />
<br>

## Runners
A runner is a piece of software that is active on a particular computer. Windows, macOS, and Linux are just a few of the systems on which a runner can be installed.

A runner can be used to execute tasks for any GitHub repository linked to a GitHub Actions workflow once it has been deployed and configured. The runner will be asked to do the actions listed in the workflow file when a workflow is activated. The tasks will then be carried out by the runner, who will also supply the input and output required for each stage of the workflow.

We used two types of runners:

**Self-hosted runner** - You can use a specific kind of runner called a self-hosted runner to perform your jobs on your own hardware. They allow you to use your own resources to run jobs rather than relying on the platform's common runner pool, expanding the functionality of a continuous integration and delivery (CI/CD) platform like GitHub Actions.
<br>

**GitHub runner** - Enables you to carry out operations like creating and testing code. As long as the repository is linked to a GitHub Actions workflow, you can use the GitHub runner to carry out actions for any GitHub repository to which you have access.

GitHub Runner supports performing tasks concurrently across several machines and is built to be highly scalable. With no need to set up and maintain your own build infrastructure, you can create and test code rapidly and effectively.