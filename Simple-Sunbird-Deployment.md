### Pre-requisites for running the simple deployment
- Ubuntu 16.04 OS
- 4GB RAM
- Databases (there are ansible scripts provided below and you can either use them or set the DBs yourself)
  - Elasticsearch
  - Postgres
  - Cassandra

### Instructions for running the simple setup
- SSH into the Ubuntu server.
- Login as root.
- Clone the sunbird-devops repo using `git clone https://github.com/project-sunbird/sunbird-devops.git`.
- Run `cd {sunbird-devops}/deploy`.
- Run `install-deps.sh`. This will install docker, ansible and initialise docker swarm.
- (Insert configuration step)
- Run `install-dbs.sh`. This will install the databases, if needed. [WIP: Manoj]
- (Insert configuration step)
- Run `init-dbs.sh`. [Currently not there, its WIP]
- (Insert configuration step)
- Run `deploy-core.sh`. This will setup all the sunbird core services. [WIP: Manoj please add the ansible commands to add keycloak. Talk to Kiran when in doubt]
- (Insert configuration step)
- Run `deploy-apis.sh`. This will onboard various APIs and consumer groups [WIP: Kiran]
- (Is re-deploy required?)

### Instructions for testing the simple setup

### Instructions for updating/redeploying the simple setup

### Instructions for updating logo/assets/resource bundles/etc
