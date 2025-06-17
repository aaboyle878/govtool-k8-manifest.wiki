# [Proposal Discussion Pillar](https://github.com/IntersectMBO/govtool-proposal-pillar)
The Proposal Discussion Pillar backend when combined with the Core GovTool Frontend UI will enable viewing of Budget Proposals and Governance Actions -> Proposals areas 

# Prerequisites
* As the proposal discussion pillar was designed for off-chain discussion it will require a Postgres DB to store any user discussion information 

# Notice
* As stated above because this service covers off chain discussions when initially launched the DB will be empty and so there will be nothing to load when the respective pages are accessed from the frontend UI 

# Setting Up the Proposal Discussion Pillar 
* Review the pdf -> pdf-db-connect.yaml and the pdf -> pdf-env-vars.yaml files and add your custom env vars
* Review pdf -> pdf-db.yaml, pdf -> pdf.yaml ensuring to update the Deployment Containers Image Spec with the associated image for the service (these can be custom or the images referenced in the current deployments) and metadata -> namespace if not using the default govtool namespace
* Create the Kubernetes Secrets which will house the env vars using kubectl apply and kubectl create secret in your chosen namespace
* Use kubectl apply to first create the pdf db and then pdf service in the same namespace as your secrets

### ▶️ [Up Next Outcomes Pillar](https://github.com/aaboyle878/govtool-k8-manifest/wiki/Outcomes-Pillar)