# Generating CA, AM certificate and user certificate the openssl way
These instructions are difficult to keep up to date. If any fail, please refer to the puppet recipes in the repository. 

## Generating the CA
We will create a CA with backing files in /opt/localCA
```shell
    mkdir /opt/localCA
    mkdir /opt/localCA/private
    mkdir /opt/localCA/certs
    mkdir /opt/localCA/newcerts
    mkdir /opt/localCA/conf
    mkdir /opt/localCA/export
    mkdir /opt/localCA/csr
    chown -R 0755 /opt/localCA
    /bin/echo "01"> /opt/localCA/serial
    touch /opt/localCA/index.txt
     "Generate certificate authority
    cd /opt
    /usr/bin/openssl req -new -x509 -days 3650 -keyform PEM -keyout /opt/localCA/private/cakey.pem -outform PEM -out /opt/localCA/certs/ca.pem -passout file:/etc/ssl/secret -batch -subj "${x509_base_subj}/CN=local_ca/emailAddress=${am_staff_mail}"
    #x509_base_subj is in the form /C=FR/ST=Bretagne/L=Rennes/O=Inria/OU=<my_testbed>
    #am_staff_mail
```


## Generating the AM certificate
Default certificate generation scripts for openssl are not able to generate certificates with 
- 'X509v3 Subject Alternative Name'   
- 'X509v3 Extended Key Usage'
You will need to change the default openssl configuration files to do so

## Generating the user certificate