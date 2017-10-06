Sunbird uses Keycloak as the identity and authentication provider. Once the sunbird services are set up, navigate to https://sunbird.example.com/auth/admin (Assuming you've set up sunbird on sunbird.example.com) to access the Keycloak administration. 

Once you are in the administration console, follow the steps below to set up the clients and the secrets.

## Import Realm
To simplify configuration, sunbird provides a ready realm that you can import and start using. Download the realm [from here](https://raw.githubusercontent.com/project-sunbird/sunbird-commons/master/files/keycloak-realm.json). To import the realm, use the 'Add realm' button (check screenshot). On the import screen, choose the json file and then click 'Create'.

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
- Go to the `Credentials` tab and regenerate the Secret and Registration Access Token. Note both, you will need them in a later step.

## Add Secrets to Sunbird configuration



