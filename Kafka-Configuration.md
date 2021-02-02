# Configure & Use Kafka

## Notes

- The files used by MNP Helm Chart related to Kafka deployment were generated using https://github.com/Yolean/kubernetes-kafka. They use Kustomize to produce different YAML deployment file flavours. In our case, we decided to go with an economic deployment `kubectl apply -k variants/scale-1`. 
- We also deployed Yahoo Kafka Manager to have a UI access to the Kafka cluster. There is a Keycloak reverse proxy in front of Yahoo Kafka Manager, so proper credentials are required.

## Configuration (Outdated?)

### 1️⃣ Remember to set maxClientCnxns=100 in zookeeper.properties to avoid maxClient limit exceeded error.

### 2️⃣ These are the parameters required by Yahoo Kafka Manager to connect to the cluster
Zookeper hosts: `zookeeper.mnp.svc.cluster.local:2181`

<img width="807" alt="Screenshot 2019-09-23 at 3 54 47 PM" src="https://user-images.githubusercontent.com/32278395/65453949-8d246780-de1a-11e9-95ea-b99f3d8a8ad7.png">

### 3️⃣ Populate thread pool size with a value of 2 for all the related fields. At the time of writing this wiki, I have not figure out how this impacts Kafka / kafka-manager.

<img width="812" alt="Screenshot 2019-09-23 at 3 57 05 PM" src="https://user-images.githubusercontent.com/32278395/65454134-e1c7e280-de1a-11e9-98dd-643514238497.png">

## Usage

- We have created a simple pymnp_core module to create, produce, consume and delete topics: `libraries/pymnp_core/events/events.py`.
- The 🐍 Kafka client used is called `kafka-python`.