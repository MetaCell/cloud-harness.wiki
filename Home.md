# CloudHarness
CloudHarness is a base infrastructure facilitator for micro-service based applications deployed on Kubernetes.

What building your cluster application with CloudHarness gives to you:
* Common framework and utilities to develop and deploy micro-service application
  * REST-API scaffolding building based on OpenApi (Python-Flask)
  * Helm chart automatic generation
  * Automatic build and push of images
  * Continuous deployment script generation (Codefresh)
* Prebuilt support applications and shared library to:
  * Log in and user management - based on Keycloak
  * Submit batch and asynchronous workflows - based on Argo
  * Orchestrate Micro-services - based on Kafka

## Command line tools

CloudHarness provides the following command line tools to help application scaffolding and deployment.

* `harness-deployment` - generate the helm chart to deploy on Kubernetes. 
* `harness-application` - create a new CloudHarness REST application.
* `harness-generate` - generates server and client code for all CloudHarness REST applications.

## Get started

### Prerequisites

Python 3.7+ must be installed.

It is recommended to setup a virtual environment.
With conda: 
 ```bash
 conda create --name ch python=3.7
 conda activate ch
 ```

Install requirements:

```bash
pip install -r requirements.txt
```
### Generate deployment

To generate a deployment, run `harness-deployment`. See [below](#Deployment) to know more.

### Create new REST application
To create a new REST application, run `harness-application` from the root.

### Generate server and client code from openapi
To (re)generate the code for your applications, run `harness-generate` from the root.
The script will look for all openapi applications, and regenerate the Flask server code and documentation.
Note: the script will eventually override any manually modified file. To avoid that, define a file openapi-generator-ignore.


## Extend CloudHarness
CloudHarness is born to be extended. In order to extend CloudHarness you just need to mirror the folder structure:
* **applications**: place here your custom applications, or override default ones
* **deployment-configuration**: override the helm chart default values and templates
* **infrastructure**: define base images to use in your application

or simply copy the *blueprint* folder
* `harness-deployment` - generate the helm chart to deploy on Kubernetes. 
* `harness-application` - create a new CloudHarness REST application.
* `harness-generate` - generates server and client code for all CloudHarness REST applications.



## Deployment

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


## How to add a new CloudHarness custom application

1. Add the application inside `applications/[APPLICATION_NAME]` with a Dockerfile in it
1. Define *deploy/values.yaml* inside the file in order to specify custom values for the application
1. (optional) define specific helm templates on *deploy/values.yaml*
1. Run `harness-deployment`
1. Define the helm templates for the application inside `deploy/templates`. In the helm template, it is recommended to use the automatically generated values `helm/ch/values.yaml`

See more about the Helm chart installation in the specific [README](utilities/cloudharness-deploy/README.md).


## How to add an external application

A CloudHarness application can specify a Kubernetes deployment also using externally defined public images.
Create a new CloudHarness application with the helm templates inside the *deploy* subdirectory


