[![King of Tokyo Banner](https://i.imgur.com/uGHNVfR.png)](https://en.boardgamearena.com/gamepanel?game=kingoftokyo)
<br>
<sub>Click on the banner to go to the King of Tokyo Board Game Arena website</sub>
1. <a href="#workflow">Workflow</a>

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