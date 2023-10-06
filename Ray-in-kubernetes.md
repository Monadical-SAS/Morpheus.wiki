To deploy a ray cluster in Kubernetes we have created a custom Helm chart [here](https://github.com/Monadical-SAS/Morpheus/tree/main/morpheus-worker/helm/charts/morpheus-worker-ray).

This Helm chart creates a Kubernetes resource [RayService](https://github.com/Monadical-SAS/Morpheus/blob/main/morpheus-worker/helm/charts/morpheus-worker-ray/templates/ray-service.yaml). It is the main ray configuration file in the project.

Below, we are going to explain the main parts of the configuration:

These settings enable the cluster to check everything is working well before starting to run any task. It evaluates after 180 seconds, in another case it re-deploy the cluster head node.
```yaml
  serviceUnhealthySecondThreshold: 180
  deploymentUnhealthySecondThreshold: 180
```