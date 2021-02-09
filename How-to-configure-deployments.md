

## Development/test pipelines
The dev pipeline builds all images, deploys the helm chart, publishes the images with a given tag.

![CloudHarness - Dev Deployment Workflow](https://user-images.githubusercontent.com/46561561/107386264-f8e0a080-6af3-11eb-9cd2-e8045b273012.png)

## Staging/production pipelines
Production deployment pipelines reuses the images build on a previous dev pipeline and allows to publish with a definitive tag.

![CloudHarness - Production Deployment Workflow](https://user-images.githubusercontent.com/46561561/107386271-fa11cd80-6af3-11eb-8e1e-241fb6f00e36.png)


## Codefresh configuration
Using Codefresh is a handy option to run deployment pipelines remotely.
The advantage of using codefresh is the simple visual interface and the capability to configure build and deploy easily.

The command `harness-deployment` generate codefresh pipeline specifications together with the helm chart.
* deployment/codefresh-dev.yaml
* deployment/codefresh-prod.yaml

### Dev/test pipeline variables
- CLOUDHARNESS_BRANCH: Cloudharness branch to use (only multi-step application)
- NAMESPACE: kubernetes namespace
- CLUSTER_NAME: name of the kubernetes cluster (previously [configured](https://codefresh.io/docs/docs/deploy-to-kubernetes/add-kubernetes-cluster/) on Codefresh
- REGISTRY: Docker registry url where images are built
- CODEFRESH_REGISTRY: Docker registry name as configured inside codefresh. See also [here](https://codefresh.io/docs/docs/docker-registries/codefresh-registry/#:~:text=Use%20Codefresh%20Registry%20in%20Codefresh,-To%20integrate%20with&text=On%20the%20first%20section%20called,unique%20name%20for%20this%20configuration.)
- DOMAIN: base application domain. All applications will be available from *.DOMAIN
- REGISTRY_SECRET: registry pullsecret, if any (set to '' if registry does not need pull secrets)
- DEPLOYMENT_PUBLISH_TAG: target publish tag for all images. This same tag is meant to be reused on staging and production pipeline (e.g. 1.0-RC)
- REGISTRY_PUBLISH_URL: base url for image publish (may differ from build registry)

### Staging/prod pipeline variables
In addition to the dev variables those variables are used on staging/production:
- DEPLOYMENT_TAG: source image tag, where images were previously pushed by a dev pipeline.
- REPO_TOKEN: github repo token. If specified, the github repo tag is pushed after approval.
