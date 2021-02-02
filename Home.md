<p align="center">
<img src="https://github.com/MetaCell/cloud-harness/blob/develop/cloudharness.png?raw=true" alt="drawing" width="200"/>
</p>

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

### Local Development

For local development you need to run your own Kubernetes cluster, we recommend to use [minikube](https://minikube.sigs.k8s.io/docs/) and follow their [Get Started](https://minikube.sigs.k8s.io/docs/start/) guide.

Additionally, you need to install the CLI tool [`kubectl`](https://kubernetes.io/docs/tasks/tools/install-kubectl/) to interact with the cluster.

Further reading: [Working with Minikube](Working-with-Minikube)

### Generate deployment

To generate a deployment, run `harness-deployment`. See [Deployment](Deployment) to know more.

### Create new REST application

* To create a new REST application, run `harness-application` from the root.
* [Application Templates](Application-Templates) gives a detailed overview of currently supported templates.

### Generate server and client code from openapi
To (re)generate the code for your applications, run `harness-generate` from the root.
The script will look for all openapi applications, and regenerate the Flask server code and documentation.
Note: the script will eventually override any manually modified file. To avoid that, define a file openapi-generator-ignore.

### Examples

* [How to create a new application](How-to-Create-an-Application) - Create a new application consisting of a frontend, backend and database.


## Extend CloudHarness
CloudHarness is born to be extended. In order to extend CloudHarness you just need to mirror the folder structure:
* **applications**: place here your custom applications, or override default ones
* **deployment-configuration**: override the helm chart default values and templates
* **infrastructure**: define base images to use in your application

or simply copy the *blueprint* folder
* `harness-deployment` - generate the helm chart to deploy on Kubernetes. 
* `harness-application` - create a new CloudHarness REST application.
* `harness-generate` - generates server and client code for all CloudHarness REST applications.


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


