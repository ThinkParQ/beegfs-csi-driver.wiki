*Note this will not attempt to harden your Docker or Minikube configuration in any way. These steps should only be used to develop and test the driver in an already secure isolated environment.*

Prerequisites: 
* Ubuntu 22.04

Steps:
* [Install Docker Engine](https://docs.docker.com/engine/install/ubuntu/)
* [Install Minikube](https://minikube.sigs.k8s.io/docs/start/)
* Add your user to the docker group: `sudo usermod -aG docker $USER && newgrp docker`
* Start Minikube: `minikube start`
* If required install kubectl and setup an alias:
  * `minikube kubectl -- get pods -A`
  * `echo 'alias kubectl="minikube kubectl --"' >> ~/.bashrc && source ~/.bashrc`
* Verify installation: `kubectl get pod -A`