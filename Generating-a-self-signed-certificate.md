### Pre-requisites
This document assumes the following pre-requisites:
- Operating System: Ubuntu 16.04

### Instructions for generating a self-signed certificate
1. Generate a root key.

  `openssl genrsa -out "root-ca.key" 4096`
2. Generate a CSR using the root key.
   `shell
    openssl req \
          -new -key "root-ca.key" \
          -out "root-ca.csr" -sha256 \
          -subj '/C=US/ST=CA/L=San Francisco/O=Docker/CN=Swarm Secret Example CA'`