*Note this will not attempt to harden your Docker or Minikube configuration in any way. These steps should only be used to develop and test the driver in an already secure isolated environment.*

### Purpose:
Quick start guide to setting up a development environment to work on and test the driver. 

### Prerequisites: 
* Ubuntu 22.04

### Steps:
* [Install Docker Engine](https://docs.docker.com/engine/install/ubuntu/)
* [Install Minikube](https://minikube.sigs.k8s.io/docs/start/)
* Add your user to the docker group: `sudo usermod -aG docker $USER && newgrp docker`
* Start Minikube: `minikube start`
* (optional) If required install kubectl and setup an symbolic link:
  * `minikube kubectl -- get pods -A`
  * `ln -s $(which minikube) /usr/local/bin/kubectl` (note simply setting up an alias doesn't work with the OLM setup script)
* Verify installation: `kubectl get pod -A`
* (optional) If you want to work on the operator:
  * Follow the Operator Developer docs steps to setup a [development environment](https://github.com/ThinkParQ/beegfs-csi-driver/blob/master/operator/docs/developer-docs.md#development-environment) in the Operator SDK developer docs.
  * Install the prerequisites to [Run Operator with OLM Integration Using kubectl](https://github.com/ThinkParQ/beegfs-csi-driver/blob/master/operator/docs/developer-docs.md#run-operator-with-olm-integration-using-kubectl). 

### Development Process 

* Often you will want to build a container image locally then test that image inside Minikube. To point your terminal to use the docker daemon inside minikube run `eval $(minikube docker-env)` ([reference](https://minikube.sigs.k8s.io/docs/handbook/pushing/#1-pushing-directly-to-the-in-cluster-docker-daemon-docker-env)).

