SSL certificates for Sunbird Proxy service are configured via the variables `site.key` and `site.crt`, which are within the `swarm_secrets` list variable.

Steps to update SSL certificates in Sunbird Proxy service are below:
1. Update site.key value:
    - Locate the variable `site.key` in the configuration file.
    - Update the value with the contents of site.key file.
2. Update site.crt value:
    - Locate the variable `site.crt` in the configuration file.
    - Update the value with the contents of site.crt file.
3. Re-deploy the proxy service using `deploy-proxy.sh` script.

**Note:** Ensure that the indentation is maintained as per the sample configuration. If indentation is incorrect then deploy scripts will throw an error.