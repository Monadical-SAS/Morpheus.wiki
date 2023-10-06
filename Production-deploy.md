Morpheus is a platform that uses Kubernetes to be deployed in production. It has different advantages including the portability among infrastructure and cloud providers.

The method to deploy the different components is [Helm](https://helm.sh/). This tool enables to deployment of different types of resources in the Kubernetes cluster and to use of parameters to configure the different settings.

Below we are going to explain better the different helm charts to deploy Morpheus in a production environment.

## Morpheus worker

The helm chart for this component is located [here](https://github.com/Monadical-SAS/Morpheus/tree/main/morpheus-worker/helm/charts/morpheus-worker-ray).