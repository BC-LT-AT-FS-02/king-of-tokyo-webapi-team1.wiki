## Branching Strategies

[**Github Flow**](https://docs.github.com/en/get-started/quickstart/github-flow)

We decided to use the GitHub Flow branching strategy because we needed a simple workflow that allows a small team like ours to manage the work and our development process. As the application doesn't require to support multiple versions, this flow is a perfect fit for our need.

In this strategy, we started off with the main branch that contains our production code.

Our developers create feature branches that should contain work on new features or bug fixes and that will be merged back into the main branch when the work is finished and properly reviewed. Once they are merged, these features branches will be deleted from the repository.

The main idea behind this model is keeping the main code in a constant deployable state and support continuous integration and continuous delivery processes. 