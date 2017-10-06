Sunbird uses Keycloak as the identity and authentication provider. Once the sunbird services are set up, navigate to https://sunbird.example.com/auth/admin (Assuming you've set up sunbird on sunbird.example.com) to access the Keycloak administration.

## Setting the Admin password 
1. Log into the docker container which is running your keycloak service by following below commands

```sh
# Find where the container is running
docker service ps keycloak1
# If you are running all services on single server no need to SSH
# If you are in a different server, SSH into node running keycloak
ssh <node-running-keycloak-container>
# Find the keycloak container ID
docker ps | grep keycloak
# Login to container
docker exec -uroot -it <container-ID> sh
```
2. Change to the keycloak root directory (most likely `/opt/jboss/keycloak`)
3. Run the following script to set the administrative user and password

    `$ ./bin/add-user-keycloak.sh -u <admin> -p <yourpassword>`

The script will run and create the admin user and password. You can now log into the administration console using these credentials.

Once you are in the administration console, follow the steps below to set up the clients and the secrets.

## Import Realm
To simplify configuration, sunbird provides a ready realm that you can import and start using. Download the realm [from here](https://raw.githubusercontent.com/project-sunbird/sunbird-commons/master/files/keycloak-realm.json). To import the realm, use the 'Add realm' button (check screenshots below). On the import screen, choose the json file and then click 'Create'.

![Add Realm](https://github.com/project-sunbird/sunbird-commons/blob/master/files/keycloack-add-realm.png?raw=true)
![Choose JSON](https://github.com/project-sunbird/sunbird-commons/blob/master/files/keycloak-choose-json.png?raw=true)
![Import Realm](https://github.com/project-sunbird/sunbird-commons/blob/master/files/keycloak-import-realm.png?raw=true)

Once the realm is imported ensure the realm is chosen as the active realm before proceeding with the rest of the configuration

## SMTP Configuration
Email configuration is needed to ensure password reset and user management flows work smoothly. Navigate to `Realm Settings > Email`. Fill up the SMTP credentials and use the Test Connection button to verify the SMTP connection is working.

## Update Client & Secrets
Navigate to `Clients` and make the changes listed below to each of the clients. Only change the clients listed below. Settings for other clients need not be changed.

### account, broker, realm-management
Go to the `Credentials` tab and regenerate the Secret and Registration Access Token. Note both, you will need them in a later step.

### android
- Change the Root URL to `https://sunbird.example.com`
- Add a Valid Redirect URI `https://sunbird.example.com/oauth2callback`

### portal
- Change the Root URL to `https://sunbird.example.com`
- Add Valid Redirect URIs `https://sunbird.example.com/private/*` and `https://sunbird.example.com/`

### trampoline
- Change the Root URL to `https://sunbird.example.com`
- Go to the `Credentials` tab and regenerate the Secret and Registration Access Token. Note both, you will need them in a later step


## Update sunbird config which uses keycloak.    
                              
**sunbird_sso_client_id**: keycloak client id           (used by actor service)

**sunbird_sso_url**: url for keycloak server            (used by actor service)

**sunbird_sso_realm**: keycloak realm name              (used by actor service)

**sunbird_sso_username**: keycloak user name            (used by actor service)

**sunbird_sso_password**: keycloak password             (used by actor service)

**sunbird_sso_client_secret** : client secret (not mandatory)

**sunbird_portal_auth_server_url**: authserver url      (used by player service)   
 
**sunbird_portal_auth_server_client**:(string Eg)       (used by player service)

**sunbird_trampoline_client_id**:                       (used by player service)  

**sunbird_trampoline_secret**:                          (used by player service)         
      
**sunbird_keycloak_authServerUrl**: auth server url     (used by content service)  
  
**sunbird_keycloak_realm**:   keycloak realm            (used by content service)   
  
**sunbird_keycloak_clientId**:  keycloak client id      (used by content service)      

**sunbird_keycloak_public**: sunbird keycloak public    (used by content service)      

