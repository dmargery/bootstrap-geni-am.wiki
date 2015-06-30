# Overview
This documentation is aimed at developers needing to expose a testbed using the open-multinet (aka. SFA) Aggregate Manager API, as defined in https://github.com/open-multinet/federation-am-api. 

We will first discuss general considerations, to help developers evaluate whether the approach explained here is well suited to their use-case.

We will then guide developers into creating a working development environment for code available here, including information about where to look to for support.

## Chosen Approach
In the open-multinet (aka. SFA) world, user and testbed management are decoupled activities. It is possible to implement the testbed specific part of the API, the aggregate manager API, without bothering with user management. This is what this documentation is about.

Of course, at some point, user management APIs and aggregate managers must cooperate. In open-multinet, this happens happens through x509 certificates issued to users through the user management API. Therefore, aggregate managers must be configured to recognize some x509 certificates as valid. 

This tutorial will guide you through the steps required to build an aggregate manager (AM) using the Reference implementation written in the context of the GENI project, and available at https://github.com/GENI-NSF/geni-tools. It will do so by explaining how to use the delegate mechanism built into that code base to write an AM essentially as a plugin of the reference code base. The work to do is therefore two-fold : 


- write the code of the plugin,
- configure the reference code base for your plugin and the x509 certificates it expects 

The alternatives are:

- use a software stack to run your testbed that already implements the aggregate manager API, such a FITeagle or Emulab. 
- write a plugin for SFAWrap (python) or for AMsoil. 
- (not recommended) write your own modified XML-RPC stack to handle client authentication over https in a way the client certificate passed to the functions called is verified with the client https certificate, and handle geni certificate verification.  


The aim of this approach is to be able to benefit from functionalities and updates to geni-tools (start up scripts, configuration options, changes and bug fixes in the low-level parts of the open-multinet protocol), while keeping the codebase for testbed specific parts of your aggregate manager separate.  

The geni-tools code base also includes code to handle one implementation of the user management part of the API (the clearing house or slice auhtority). If you wish to also implement those at your testbed, the instructions provided here are probably not the best, in particular for all instructions about configuring certificates and certificate authorities. 

Morevover, we have chosen in this tutorial to run all code inside a VM, and more specifically a vagrant VM provided over virtual box. This has the benefit of being able to run development versions of your aggregate manager code in a setting close to the one of a deployed service, without adding too many software dependencies to your workstation. It has the drawback of requiring access to your testbed from a VM on your development machine. This might not always be simple, and will be discussed later.

Finally, little effort has been directed towards providing means to update your implementation if the reference code of this tutorial is updated. You could fork this repo, clone it or copy the main files. It is up to you to devise a way of keeping track of updates in the bootstrap code while still being able to commit your work in a possibly private git repository. The tutorial will suggest cloning this repo, and working in a branch that is pushed to an other repo, but this should not be understood as a canonical or even a recommended way of working. 

## Tutorial
### Pre-requisites
In this tutorial, we will suppose you have a working installation of vagrant and virtualbox. It is perfectly possible to benefit from instructions here if you prefer working from a python installation on your workstation, that you will customize to support geni-tools code. Here are teh 2 main arguments for the vagrant approach.

+ It limits the amount of changes require on developper workstations. This is very useful if you have more than one development project, that might have conflicting requirements.
+ It eases the transition from the development version of your work to a version running on your tesbed, as the development VM can be made very close to the VM used to deploy. Of course, this only applies if you expect to deploy the result of your work on a VM.

### Getting a copy of the reference code
In this tutorial, we will suppose you created a copy of the bootstrap code using the clone-branch model

```shell
    git clone https://github.com/dmargery/bootstrap-geni-am.git
    git branch <my_testbed>    # create a branch for your testbed
    git checkout <my_testbed>  # move into that branch
    git remote add downstream <repo_for_your_code> #link this repo to the repo where you'll be pushing the code of your Aggregate Manager
    git branch -u downstream/master # link the branch we checked out to to our repo
```

If you are going to host the code of your Aggregate Manager on github, you'll probably be better of forking the repo and setting https://github.com/dmargery/bootstrap-geni-am.git as upstream. A word of warning though about hosting on github : your aggregate manager will probably need to carry some secrets (certificates, ssh keys or login/password) to be able to interact with your testbed. Avoid pushing those to github.

### Getting ready
This first part of the tutorial will guide to the point you have a working dummy AM delegate that runs code under your control and is configured with names and certificates for your testbed. The main steps required here are:

+ Create a certificate authority for your testbed
+ Create a certificate for your aggregate manager
+ Create a user certificate to ease debuggin
+ configure geni-tools to

    + use your delegate
    + trust your certificate authority

The quick way of doing this is to customize the file named `Vagrantfile` with facts for your testbed, and to run
```shell
vagrant up --provision
```
The more complex way is also documented in the [Generating CA, AM certificate and user certificate using openssl](https://github.com/dmargery/bootstrap-geni-am/wiki/Generating-CA,-AM-certificate-and-user-certificate-using-openssl) page of this wiki. Parameters to configure geni-tools are well documented if you edit `/etc/geni-tools-delegate/gcf_config`.

You can now connect to the vagrant box to check a few key files:
```shell
   vagrant ssh
``` 

In `/etc/geni-tools-delegate/` you'll find

- the configuration file for geni-tools
- your aggregate manager cert (`am-cert.pem`), in `certs`
- the certificate authorities your aggregate manager will trust, in `certs/trusted_roots`. For now you should only find a copy of your local ca certificate. 
 
If generation of the vagrant box was successful, these will be tailored to your choices, as defined in the `Vagrantfile`. You can now start the empty Aggregate Manager

```shell
    gcf-am.py --api-version 3 -c /etc/geni-tools-delegate/gcf_config
```

In a second shell, we will check that everything is properly configured with
```shell
    vagrant ssh
    sudo apt-get install curl --yes
    curl -kni https://192.168.150.51:5001 -d '<?xml version="1.0" encoding="ISO-8859-1"?><methodCall><methodName>GetVersion</methodName><params></params></methodCall>' --cert /home/vagrant/usercert.pem:SomeDebugPassForJoe --key /home/vagrant/userkey.pem
```
You should get some xml back as a result, such as 
```xml
<?xml version='1.0'?>
<methodResponse>
<params>
<param>
<value><struct>
<member>
<name>output</name>
<value><string></string></value>
</member>
<member>
<name>geni_api</name>
<value><int>3</int></value>
</member>
<member>
<name>code</name>
<value><struct>
<member>
<name>am_type</name>
<value><string>gcf</string></value>  
</member>
<member>
<name>geni_code</name>
<value><int>0</int></value>
</member>
<member>
<name>am_code</name>
<value><int>0</int></value>
</member>
</struct></value>
</member>
<member>
<name>value</name>
<value><struct>
<member>
<name>geni_ad_rspec_versions</name>  
<value><array><data>
<value><struct>
<member>
<name>type</name>
<value><string>GENI</string></value> 
</member>
<member>
<name>version</name>
<value><string>3</string></value>
</member>
<member>
<name>namespace</name>
<value><string>http://www.geni.net/resources/rspec/3</string></value>
</member>
<member>
<name>extensions</name>
<value><array><data>
</data></array></value>
</member>
<member>
<name>schema</name>
<value><string>http://www.geni.net/resources/rspec/3/ad.xsd</string></value>
</member>
</struct></value>
</data></array></value>
</member>
<member>
<name>geni_request_rspec_versions</name>
<value><array><data>
<value><struct>
<member>
<name>type</name>
<value><string>GENI</string></value> 
</member>
<member>
<name>version</name>
<value><string>3</string></value>
</member>
<member>
<name>namespace</name>
<value><string>http://www.geni.net/resources/rspec/3</string></value>
</member>
<member>
<name>extensions</name>
<value><array><data>
</data></array></value>
</member>
<member>
<name>schema</name>
<value><string>http://www.geni.net/resources/rspec/3/request.xsd</string></value>
</member>
</struct></value>
</data></array></value>
</member>
<member>
<name>geni_am_type</name>
<value><string>gcf</string></value>  
</member>
<member>
<name>geni_api</name>
<value><int>3</int></value>
</member>
<member>
<name>geni_api_versions</name>
<value><struct>
<member>
<name>3</name>
<value><string>https://192.168.150.51:5001/</string></value>
</member>
</struct></value>
</member>
<member>
<name>geni_am_code</name>
<value><string>2.10</string></value> 
</member>
<member>
<name>geni_credential_types</name>   
<value><array><data>
<value><struct>
<member>
<name>geni_version</name>
<value><string>3</string></value>
</member>
<member>
<name>geni_type</name>
<value><string>geni_sfa</string></value>
</member>
</struct></value>
</data></array></value>
</member>
</struct></value>
</member>
</struct></value>
</param>
</params>
</methodResponse>
```

### Access to your testbed

### Giving access to others
### Unit tests