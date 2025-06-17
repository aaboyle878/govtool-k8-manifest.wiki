# [Core GovTool](https://github.com/IntersectMBO/govtool)
Core Govtool is comprised of the frontend, backend and metadata services which will allow you to view 
* Home, 
* Governance Actions Live Voting, 
* Drep Directory, 
* Guides 
* FAQs

with or without a wallet connected 

# Prerequisites
To run Core GovTool you will need access to a **DB-Sync Instance**, this can be run locally or via a third party e.g. Demeter.
This is a dependency of the backend service which will query the information stored in DB-Sync to retrieve and populate the respective pages with information checking for any issues using the Metadata Validation service

# Notice
As the instance of [Cardano GovTool](https://gov.tools) uses a DB-Sync with which leverages some of the input options available in the config file everything may not display identically when running locally e.g. 3rd party providers may not have access to the pool stat table meaning SPO voting may not show/be accurate 

# Setting up Core GovTool
1. Review the frontend -> fe-env-vars.yaml and the backend -> config.json files and add your custom env vars 
2. Review frontend -> frontend.yaml, backend -> backend.yaml and metadata -> metadata.yaml ensuring to update the Deployment Containers Image Spec with the associated image for the service (these can be custom or the images referenced in the current deployments) and metadata -> namespace if not using the default govtool namespace
3. Create the Kubernetes Secrets which will house the env vars using `kubectl apply` and `kubectl create secret` in your chosen namespace
4. Use `kubectl apply` to launch the frontend backend and metadata services in the same namespace as your secrets 
