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

To generate a deployment, run `harness-deployment`.

Further reading: [Deployment](Deployment)

### Create new REST application

To create a new REST application, run `harness-application` from the root.

Further reading: [Application Templates](Application-Templates)

### Generate server and client code from openapi
To (re)generate the code for your applications, run `harness-generate` from the root.
The script will look for all openapi applications, and regenerate the Flask server code and documentation.

**Note:** the script will eventually override any manually modified file. To avoid that, define a `.openapi-generator-ignore` file.
