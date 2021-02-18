# CloudHarness

<p align="center">
<img src="https://github.com/MetaCell/cloud-harness/blob/develop/cloudharness.png?raw=true" alt="drawing" width="200"/>
</p>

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


## Get Started 

The [Get Started](Get-Started) helps you to setup CloudHarness.

Below, we provide examples to guide you through specific scenarios that you might face in the beginning.

The [Helm Chart Configuration](Helm-Chart-Configuration) page lists all parameters that you can overwrite to personalize your setup.


## Examples

* [How to create an application](How-to-create-an-Application)
* [How to add a custom application](How-to-add-a-custom-Application)
* [How to add an external application](How-to-add-an-external-Application)


## Further Reading

* [Extend CloudHarness](Extend-CloudHarness)
* [Application Configuration](Application-Configuration)
* [Securing RESTful APIs with Keycloak](https://github.com/MetaCell/cloud-harness/wiki/Secure-RESTful-API-with-Keycloak-implementation-details)
* [Kafka Configuration](Kafka-Configuration)
* [Databases](Databases)


## Missing Topics

* Configuration of `values.yaml` inside an application + table of available parameters
* Example of overwriting global yaml configuration + table of available parameters
* Configuration per Environment (dev, stage, prod)
* Existing applications
  * Argo, workflows, common, jupyterhub, samples, sentry, volumemanager
  * What is their purpose? Which of these are just POC and which do I definitely need? Not clear to a new user
