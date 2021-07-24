# Docker
i-on Integration comes ready to deploy inside a [Docker](https://www.docker.com/why-docker) container. Containerized deployment is used to improve flexibility and reduce inconsistent behavior or incompatibilities caused by differences in the host environments.

Docker images are built from a [Dockerfile](https://docs.docker.com/engine/reference/builder/) that contains the set of necessary steps for its creation. I-On Integration’s Dockerfile executes the following steps:

1. **Stage 1**: Run gradle script extractUberJar that:
   * Verifies code style using the project linter ktlint .
   *	Runs unit tests.
   *	Compiles the source code.
   *	Zips project dependency jars.
2.	**Stage 2**: Setup image
    *	Creates a user account to be used by the application.
    *	Creates required directories and gives ownership to the new user.
    *	Copies the generated files from Stage 1 into the container.

The image’s entry point is a single Java command that runs the app with the [UseContainerSupport](https://www.eclipse.org/openj9/docs/xxusecontainersupport/) flag enabled to optimize memory usage for containerized applications.

To reduce the physical size of the produced image a [multi-stage build strategy](https://docs.docker.com/develop/develop-images/multistage-build/)  was employed by creating a second stage which only copies the generated artifacts into the image, thus excluding source code from also being transferred.

## Deploying locally using Docker Compose
Integration relies on having both a working **PostgreSQL database** and a **Git server to submit files to** and these can not only be hard to configure for a first-time setup, but they can also slow regular development.

To tackle these difficulties and streamline the process of running and testing the application we decided to use [Docker Compose](https://docs.docker.com/compose/) which enables us to [configure our environment using a simple YAML file](https://docs.docker.com/compose/compose-file/) and **deploy it with a single command**.

The configured environment deploys the following containerized images:
* Integration **app** built from the local Dockerfile.
* Postgres **database**, built from the official Alpine-based  image.
* GitBucket **git server**, built from the main official image.

**Docker Compose** also allows the configuration of **dependencies between containers** to enforce a pre-determined **deployment order**. For this scenario, the a**pp container is configured to depend on the database container** being in started state, while the **git server container is expected to meet a health check** to confirm it is **ready to accept HTTP requests**.

To mirror the production environment more closely, the **git server** is expected to have an **initial repository**. This is accomplished by defining a fourth service in Docker Compose, labeled **git-setup**, that **waits for the git server’s healthy status** to then create the repository through the git server’s Web API. Git-setup **shuts down** after executing this task.

# Continuous Integration / Continuous Delivery pipelines
Integration’s deployment model relies on three distinct [GitHub Actions](https://docs.github.com/en/actions) pipelines. All pipelines test, compile, and build the code, producing a Docker image if successful. Each pipeline has different trigger conditions and specific behavior:
* The [Pull Request pipeline](https://github.com/i-on-project/integration/blob/master/.github/workflows/IOnIntegration_PR.yml), triggered whenever a Pull Request is opened or updated, simply tests, and builds the code.
* The [Staging Pipeline](https://github.com/i-on-project/integration/blob/master/.github/workflows/IOnIntegration_Staging.yml) runs when a push is made to the main branch and deploys the application into the Staging environment.
* The [Production Pipeline](https://github.com/i-on-project/integration/blob/master/.github/workflows/IOnIntegration_Production.yml) builds and deploys the application image into the GitHub Container Registry. 

Pipelines are configured via YAML files that are stored and versioned alongside the application’s source code under the [/.github/workflows/ directory](https://github.com/i-on-project/integration/tree/master/.github/workflows) on the main Git repository.

