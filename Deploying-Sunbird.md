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
- Clone the sunbird-devops repo using `git clone https://github.com/project-sunbird/sunbird-devops.git`
- We need to generate configuration(from sample config) for the environment before starting deployment
- Run `./sunbird-devops/deploy/generate-config.sh <implementation-name> <environment-name>`. Example `./sunbird-devops/deploy/generate-config.sh ntp staging`. This creates `<implementation-devops-dir>` directory with sample configurations using [ansible directory structure](http://docs.ansible.com/ansible/latest/playbooks_best_practices.html#alternative-directory-layout)
- [5 mins] Modify all the configurations under `# DB CONFIGURATION` block in `<implementation-devops-dir>/ansible/inventories/<environment-name>/group_vars/<environment-name>`
- Run `cd sunbird-devops/deploy`
- [5 mins] Run `sudo ./install-dbs.sh <implementation-devops-dir>/ansible/inventories/<environment-name>`. This script takes roughly 10-15 mins (in an environment with fast internet) and will install the databases.
- [1 min] Run `sudo ./init-dbs.sh <implementation-devops-dir>/ansible/inventories/<environment-name>` to initialize the DB.

#### application-server setup
- SSH into `application-server`.
- Clone the sunbird-devops repo using `git clone https://github.com/project-sunbird/sunbird-devops.git`
- Copy over the configuration directory (`<implementation-devops-dir>`) to this machine
- [5 mins] Modify all the configurations under `# APPLICATION CONFIGURATION` block
- Sunbird proxy service will require SSL certificates. Details of the certificates have to added in the configuration, please see [this wiki](https://github.com/project-sunbird/sunbird-commons/wiki/Updating-SSL-certificates-in-Sunbird-Proxy-service) for details on how to do this. Note: If you don't have SSL certificates and want to get started you could generate and use [self-signed certificates](https://en.wikipedia.org/wiki/Self-signed_certificate), steps for this are detailed in [this wiki](https://github.com/project-sunbird/sunbird-commons/wiki/Generating-a-self-signed-certificate)
- Run `cd sunbird-devops/deploy`
- Run `sudo ./install-deps.sh`. This will install dependencies.
- Run `sudo ./deploy-apis.sh <implementation-devops-dir>/ansible/inventories/<environment-name>`. This will onboard various APIs and consumer groups.

**Note:** Next 2 steps are necessary only when the application is being deployed for the first time and could be skipped for subsequent deploys.

- deploy-apis.sh script will print a JWT token that needs to be updated in the application configuration. To find the token search the script output to look for "JWT token for player is :", copy the corresponding token. Example output below, token is highlighted in italics:

  > changed: [localhost] => {"changed": true, "cmd": "python /tmp/kong-api-scripts/kong_consumers.py 
  /tmp/kong_consumers.json ....... "**JWT token for player is :**
  *eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJlMzU3YWZlOTRmMjA0YjQxODZjNzNmYzQyMTZmZDExZSJ9.L1nIxwur1a6xVmoJZT7Yc0Ywzlo4v-pBVmrdWhJaZro*", "Updating rate_limit for consumer player for API cr......"]}

- Update `sunbird_api_auth_token` in your configuration with the above copied token. 
- Obtain API token from Ekstep platform by following steps listed [here](https://github.com/project-sunbird/sunbird-commons/wiki/Obtaining-API-token-for-accessing-ekstep-APIs)
- Update `sunbird_ekstep_api_key` in your configuration with the API token obtained from ekstep portal. 
- Run `sudo ./deploy-core.sh <implementation-devops-dir>/ansible/inventories/<environment-name>`. This will setup all the sunbird core services. 
- Run `sudo ./deploy-proxy.sh <implementation-devops-dir>/ansible/inventories/<environment-name>`. This will setup sunbird proxy services. 

### Instructions for testing the simple setup
- Browse Sunbird Portal by accessing https://{proxy_server_name}/ (publicly accessible URL, it could be the load balancer URL or the actual domain name for production).

### Instructions for updating/redeploying the simple setup
To update/redeploy sunbird please follow these steps:
- Update the Sunbird image versions to latest gold version (e.g. [player version](https://github.com/project-sunbird/sunbird-devops/blob/master/deploy/deploy-core.sh#L15)).
- Update the configuration as per Sunbird release notes.
- Run cd sunbird-devops/deploy
- Run sudo ./deploy-apis.sh <implementation-devops-dir>/ansible/inventories/<environment-name>. This will onboard various APIs and consumer groups.
- Run sudo ./deploy-core.sh <implementation-devops-dir>/ansible/inventories/<environment-name>. This will setup all the sunbird core services.
Run sudo ./deploy-proxy.sh <implementation-devops-dir>/ansible/inventories/<environment-name>. This will setup sunbird proxy services.