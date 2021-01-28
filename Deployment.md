# Deployment

### Manually deploy on a kube cluster
The Kubernetes client `kubectl` must be set up and working on the local machine,
for instance with a Google Cloud cluster or a local Minikube.

1. Locally build the images with `harness-deployment -b -l
[--registry localhost:5000] [--tag 0.0.1]`
1. Create the namespace `kubectl create ns ch`
1. Create the namespace `kubectl create ns argo-workflows`
1. (Optional) Try the helm chart with `helm install helm --name ch --namespace ch --dry-run`
1. Install or upgrade the helm chart with `helm install ch deployment/helm  -n ch --dependency-update` on helm 3)

To upgrade an already existing chart, run
`helm upgrade ch deployment/helm -n ch --install --reset-values `


### Continuous deployment with Codefresh
The codefresh pipeline setup is provided in `codefresh/codefresh.yaml`.
The pipeline will take care of building the images from the source code and deploy the helm chart.
Log in to codefresh and run the pipeline associated to the repository.
To setup a new pipeline, simply indicate the remote yaml path `deployment/codefresh/codefresh.yaml`

In order to update the deployment, run
```
harness-deployment .
```
More information about how to run the script below


### Relevant files and directory structure
Deployment files are automatically generated with the script 
`harness-deployment`.

all the resources intended to install and deploy the platform on Kubernetes.
 - `codefresh`: codefresh build related files (automatically generated)
 - `deployment-configuration`: override deployment templates

What this script does is to go through all the defined applications and use templates to define all the required 
definitions and variables.

General templates are defined inside `deployment-configuration`.

Applications can override templates values by defining a file `values.yaml` in the same directory of the Docker file.

### Build

The script `harness-deployment` allows to optionally build the
 application's Docker images. Those Docker images are needed if we plan to deploy 
outside Codefresh, for instance for local testing with Minikube.

#### How to build

Run `harness-deployment -b -l` (all images are built unless `-i` option is provided).

For further information, run `harness-deployment --help`



#### Build conventions

The build script scans inside `./applications` for dockerfile definitions. It walks `application` folder recursively and creates a docker image for each dockerfile it finds.

Name convention for the images is as follows:

`./application/some-folder/anotherone/a-third-one/Dockerfile` -> `some-folder-anotherone-a-third-one`

The `src` folder is removed from the final image name.