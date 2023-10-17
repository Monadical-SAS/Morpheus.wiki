# Morpheus general overview

![CleanShot 2023-10-17 at 12 13 37](https://github.com/Monadical-SAS/Morpheus/assets/1589267/fed5271a-dc7c-4646-b179-0e360159c240)

Morpheus is made up of a set of services that communicate with each other in order to generate images using AI. It was designed to be used locally on a server and deployed in a cloud cluster to scale the service. In addition, it contains the necessary IaC tools to create the infrastructure required for scaling. Also, whether at the local server or cluster level, Morpheus uses ray.io to handle scaling, high demand, and resource optimization in image generation. 

We will look at each of these features in more detail below.


## Morpheus ecosystem/microservices

![CleanShot 2023-10-13 at 17 37 12](https://github.com/Monadical-SAS/Morpheus/assets/1589267/c3eeb8a8-78b5-4b1a-8854-967617ded648)

Morpheus is made up of a set of microservices:

* **morpheus-client**. It's a FrontEnd client created with NextJS. It is the interface with which the user can interact and use all the features of morpheus.
* **morpheus-server**. It's the API created with fastAPI
* **morpheus-collaborative**. It's a websocket server of the Excalidraw app
* **morpheus-worker**. It's the ray.io integration to process and generate images with AI. Internally this service consists of a ray server that redirects the tasks to the respective ray actors.
* **morpheus-data**. It's a library to handle all related data in morpheus such as S3/ bucket integrations, and database repositories. This is very useful because this library could be used crosswise for all other morpheus services. 
* **morpheus-admin**. It's to manage all models used in Morpheus. It allows you to create, update, remove and, activate/deactivate AI models for generating images, prompts, manipulate, and process images for ControlNet.

There is also an additional component that does not appear in the diagram, which we could call `morpheus-admin-cli`. This is because it can be considered as a service of morpheus-admin itself. This CLI allows the same operations as `morpheus-admin` but from a console. Like admin, the CLI requires `morpheus-server` to be running as it uses the API for database interactions.

## Morpheus environments and infra

Morpheus can currently be run in two ways:

1. **On a server**. You can run morpheus on your local computer or on a remote server with an available GPU. This makes use of *docker compose*, which launches the various morpheus services. This is useful for test environments.
2. **On a cluster in the cloud**. You can run morpheus on a Kubernetes cluster using Helm. Currently using AWS but can be adapted to any other provider. This form is useful for production environments where you need high availability, and scalability, and to support high demand.

Therefore, Morpheus offers you the possibility to run it on your own computer or server, as well as using a cluster if you want to scale it up.


It should be noted that due to the nature of each environment, there are certain processes that run differently:

* In a cluster, models are stored in an S3 that is synchronized with the cluster storage. On a server, models are stored on a docker volume.
* To update the service images, you can do it with docker compose build or docker build. However, for cluster deployment, you need those images to be stored in a repository. In our case, we use dockerhub as the image repository. If you are running morpheus on a server, you can also use the remote repository, but usually, the images are stored in the docker's local repository.
* To deploy changes on the server, it is not always required to create a new image as the services use a bind mount in docker compose. In the case of a cluster, it is required to create new images to run the new containers with the changes.

It should be noted that, regardless of whether Morpheus is running on a server or a cluster, both will need an S3 bucket to store the image results. This is set by default, but you can easily integrate another way of storing the results.

Morpheus also offers a set of terraform templates for deploying and managing infrastructure on AWS.

## Morpheus CI/CD

![CleanShot 2023-10-17 at 12 14 08](https://github.com/Monadical-SAS/Morpheus/assets/1589267/4ea2d6c2-2775-46b7-b915-5eca5fd5e974)


Additionally, we have defined Morpheus as a monorepo as it is composed of several interrelated services. Because of this, we have created our own scripts and actions that function as a build system for the monorepo.

When a developer creates a Pull Request and pushes changes over that branch, the monorepo build system checks the files changed in the last commit to trigger the respective Github Action according to the morpheus service changed, and therefore it checks only that service. For example, if a PR only contains changes made to morpheus-client, GitHub will only run the actions related to the client. Additionally, in a PR, only the CI pipelines will executed.

When a PR is merged to the main branch, the monorepo build system will trigger only the respective actions related to the service changes and execute the CI and CD pipelines. In the CD pipeline, the actions build and push the new images to the container registry service (Dockerhub in our case) and using helm commands, deploy new changes in the cluster or production environment.

## Morpheus flow

The following diagram illustrates the process for generating an image using AI models.

![CleanShot 2023-10-12 at 12 25 18](https://github.com/Monadical-SAS/Morpheus/assets/1589267/5e7b176b-cf57-4e46-9bd9-e66818a6c786)


