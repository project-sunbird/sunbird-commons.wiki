### Pre-requisites for running the simple deployment
- Ubuntu 16.04 OS
- 4GB RAM
- Databases
  - ES
  - Postgres
  - Cassandra
  - Keycloak

### Instructions for running the simple setup
- SSH into the Ubuntu server.
- Login as root.
- Clone the sunbird-devops repo using `git clone https://github.com/project-sunbird/sunbird-devops.git`.
- Run `cd {sunbird-devops}/deploy`.
- Run `install-deps.sh`. This will install docker, ansible and initialise docker swarm.
- Run `db-init.sh`. [Currently not there, its WIP]
- Run `deploy-ansible.sh`. This will setup all the sunbird core services.
- Verify the installation by running `docker service ls`.