### Pre-requisites

You will need 2 servers with the following minimum system requirements:
- Operating System: Ubuntu 16.04
- RAM: 4GB
- CPU: 2 core, >2 GHz
- root access (should be able to sudo)

You will be running applications and services on 1 server and the DBs on the other. Thus, the following deployment steps assume that you have 2 servers ready (let us refer to them as `application-server` and `db-server`) and it is assumed that you have followed the best practices to secure your servers.

### Setup
We will be setting up the `db-server` first and then configure and setup the `application-server`.
#### db-server setup
- SSH into the `db-server`.
- Clone the sunbird-devops repo using `git clone https://github.com/project-sunbird/sunbird-devops.git`.
- [5 mins] Modify all the configurations under `# DB CONFIGURATION` block
- Run `cd {sunbird-devops}/deploy`.
- [5 mins] Run `sudo ./install-dbs.sh`. This script takes roughly and will install the databases.
#### application-server setup
- SSH into `application-server`.
- Clone the sunbird-devops repo using `git clone https://github.com/project-sunbird/sunbird-devops.git`.
- Copy over the configuration and modify the `# APPLICATION CONFIGURATION` block
- [5 mins] Modify all the configurations under `# DB CONFIGURATION` block
- Run `install-deps.sh`. This will install docker, ansible and initialise docker swarm.
- (Insert configuration step)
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
