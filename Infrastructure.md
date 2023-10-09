## Deployment diagram

![Infrastructure](https://raw.githubusercontent.com/wiki/Monadical-SAS/Morpheus/images/infra-diagram.png)

The production Morpheus infrastructure is designed to run in a Kubernetes cluster, really Kubernetes is the current standard to deploy applications on the Internet. One of the main reasons for that is the portability, ultimately you can choose to run your cluster in on-premise infrastructure or in different cloud providers like AWS, Azure, and Google Cloud.

Talking about infrastructure we could classify the different nodes into 3 types and add one s3-type service and a database engine.

### Web nodes

The web nodes are responsible for running the Morpheus architecture's web components in this case, Kubernetes pods. These components are:

* API/Backend: This component has been built using the [FastAPI](https://fastapi.tiangolo.com/) framework and it covered all the interactions between the frontend and the Ray cluster to generate the images.

* Client/Frontend: This component has been built using the [NextJS](https://nextjs.org/) framework and it processes the interactions with the application user directly.

* Collaborative: This component uses [Excalidraw](https://github.com/excalidraw/excalidraw) to collaborate and create images using an online whiteboard.

## Simple generation flow

![A simple image request](https://raw.githubusercontent.com/wiki/Monadical-SAS/Morpheus/images/happy-flow.png)