# Prerequisites 
* To run the outcomes Pillar fully as intended it will also require running Proposal Discussion Pillar too as this service is able to link back to proposals that have been turned into Governance actions.
* This service will also need to access a db-sync instance to successfully retrieve any Governance Actions that have been raised in the past 
* A valid IPFS Gateway will also need to be passed as an env var to the service to ensure the metadata associated with the Governance Action can be displayed

# Setting Up the Outcomes Pillar
* Review outcomes -> oc-env-vars.yaml file and add your custom env vars
* Review outcomes -> outcomes.yaml ensuring to update the Deployment Containers Image Spec with the associated image for the service (these can be custom or the images referenced in the current deployments) and metadata -> namespace if not using the default govtool namespace
* Create the Kubernetes Secrets which will house the env vars using `kubectl create secret` and `kubectl apply` in your chosen namespace
* Use `kubectl apply` to launch the outcomes pillar in the same namespace as your secrets