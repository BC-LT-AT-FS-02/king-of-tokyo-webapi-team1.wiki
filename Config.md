[![King of Tokyo Banner](https://i.imgur.com/uGHNVfR.png)](https://en.boardgamearena.com/gamepanel?game=kingoftokyo)
<br>
<sub>Click on the banner to go to the King of Tokyo Board Game Arena website</sub>

1. <a href="#branching">Branching Strategies</a>
1. <a href="#about">Virtual Machine Setup</a>

<a name="branching" />


## Branching Strategies

[**Github Flow**](https://docs.github.com/en/get-started/quickstart/github-flow)

We decided to use the GitHub Flow branching strategy because we needed a simple workflow that allows a small team like ours to manage the work and our development process. As the application doesn't require to support multiple versions, this flow is a perfect fit for our need.

In this strategy, we started off with the main branch that contains our production code.

Our developers create feature branches that should contain work on new features or bug fixes and that will be merged back into the main branch when the work is finished and properly reviewed. Once they are merged, these features branches will be deleted from the repository.

The main idea behind this model is keeping the main code in a constant deployable state and support continuous integration and continuous delivery processes. 

<a name="about" />

## Virtual Machine Setup
<br>
Virtual machines allow a team to build, test, and deploy code within simulated environments without wasting computing resources. The benefits of virtualization include: More agility, flexibility, and scalability during development. For our project we are configuring Ubuntu in our VM.

- Prerequisites:
1. Download and install the latest version of [VirtualBox](https://www.virtualbox.org/). 
2. Download and install [Vagrant](http://www.vagrantup.com/).

- Create your VM
1. Create a directory on your host. It will hold files that are automatically shared between your host and VM.
2. Download the Vagrantfile used for this project [_here_](https://github.com/BC-LT-AT-FS-02/kot-gh-self-hosted-runner) and save it in this directory.
3. Open a new terminal and change into the directory with the Vagrant file. Then, type this command to create (and start) your VM:
```
vagrant up
```
The first time it runs it will create the VM from scratch, which takes some time. (The same command will be used to restart an existing VM that has been previously stopped; that will be much faster.)
4. To log into your VM run: 
```
vagrant ssh
```
5. To stop the VM:
```
vagrant halt
```