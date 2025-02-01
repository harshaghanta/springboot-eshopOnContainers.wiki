> **CONTENT**

- [Install Helm](#install-helm)
- [Install NGINX Ingress Controller](#Install-NGINX-Ingress-Controller)
- [Install springboot-eshopOnContainers Using Helm](#Install-eShopOnContainers-Using-Helm)

## Install Helm

[Helm](https://helm.sh/) is the package manager for Kubernetes.

- For detailed installation steps, please refer [official documentation page](https://helm.sh/docs/intro/install/).

- After successful installation, `helm` version can be seen as per below :
![image](https://github.com/user-attachments/assets/2b4077b3-5dc3-42fc-91a8-510d66fe5212)

Please note, `helm 3` onwards **Tiller Server** component has been removed. So you wouldn't need to install client and server separately.

## Install NGINX Ingress Controller
**If you have Helm,** you can deploy the ingress controller with the following command:

```yml
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace
```
It will install the controller in the `ingress-nginx` namespace, creating that namespace if it doesn't already exist.

!!! info This command is idempotent:
```
- if the ingress controller is not installed, it will install it,
- if the ingress controller is already installed, it will upgrade it.
```
## Install eShopOnContainers Using Helm

Go to the deploy/k8s/helm folder in your local copy of the springboot-eshopOnContainers repo.

To install all of the services use the wrapper chart `eshop` and run the below command. 

```
helm install eshop-release --create-namespace --namespace eshopns --set "ingress.hosts=localhost" \
--values app.yaml --values inf.yaml --set app.name=eshopapp --set inf.k8s.dns=localhost eshop
```

For uninstallation run the below command.
```
helm uninstall eshop-release -n eshopns
```