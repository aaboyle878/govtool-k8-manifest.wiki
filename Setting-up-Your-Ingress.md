# Prerequisites 
To expose your Minikube cluster and test your deployment of the services works as expected you will need to ensure that you have the Minikube ingress service enabled and that when running the tunnel command you are exposing the cluster via a ClusterIP

# Setting up Your Ingress
If planning to run everything via localhost as is currently done in the example ingress provided there are some additional considerations required:
1. Edit your /etc/hosts file to ensure that your localhost (127.0.0.1) can resolve to the domains you plan to use e.g. be.localhost, oc.localhost, pdf.localhost
2. Install a root CA for you system to avoid any network certificate errors as the different services attempt to communicate with each other and create a tls certificate and key file for use with the cluster
3. The name space you will deploy your ingress service to (testing on multiple different Minikube images has proven that the default namespace is not suitable to have deploy the ingress and so may lead to issues) in the example file we have choose the govtool namespace which has been referenced in the yaml files for the other services
4. Make any desired modifications for the services and domains you which to test with
5. Use kubectl apply to start your ingress service 

### ▶️ [Up Next Core GovTool](https://github.com/aaboyle878/govtool-k8-manifest/wiki/Core-GovTool)

