# Setting Up SSL

### 1. Generate CSR

Generate this on the server that will be serving the SSL site (see also: http://tecadmin.net/simple-steps-to-generate-csr-on-centos/ )

````
openssl req -new -newkey rsa:2048 -nodes -keyout [[my_domain_name_com]].key  -out [[my_domain_name_com]].csr -sha256
````
Note: sha2 (sha256) is more suitable than sha1, that is why the ````-sha256```` option is been used.


You will be asked to enter additional details, use something similar to
````
Country Name (2 letter code) [XX]:AU
State or Province Name (full name) []:New South Wales
Locality Name (eg, city) [Default City]:Wollongong
Organization Name (eg, company) [Default Company Ltd]:Just Bathrooms
Organizational Unit Name (eg, section) []:.       
Common Name (eg, your name or your server's hostname) []:www.[[my_domain_name_com]]
Email Address []:sam_anthony99@hotmail.com

Please enter the following 'extra' attributes
to be sent with your certificate request
A challenge password []:
An optional company name []:
````

* Do not enter any value for the last 2 options ("A challenge password" and "An optional company name").
* You must enter a correct Common Name, including the exact domain name (eg. admin.mydomain.com, or www.mydomain.com)
* You can verify the CSR at https://cryptoreport.websecurity.symantec.com/checker/views/csrCheck.jsp

You should now have a valid CSR file.

### 2. Purchase SSL Cerfiticate with provider

* I used www.sslpoint.com to purchase a Comodo SSL Certificate
* You will need to input the CSR generated into the sslpoint web interface
* You will also need to verify you own the domain name, a number of options will be presented such as placing a particular file in the webroot, or via email verification.
* I believe a private key will be shown on the screen at this stage. You must save this private key for later (Ansible playbook ````certificate.private.key.j2````)
* Once everything is verified you should receive an email with a zip containing some .crt files (They should also be available to download from the sslpoint admin interface).

### 3. Generate Bundle file (ca-bundle)

Related Resources:

* https://gist.github.com/bradmontgomery/6487319
* https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/643/17/

From the Zip provided by sslpoint, you need to combine a number of files (the order is important!)

````
cat www_[[my_domain_name_com]].crt COMODORSADomainValidationSecureServerCA.crt COMODORSAAddTrustCA.crt  AddTrustExternalCARoot.crt > certificate.ca-bundle
````

### 4. Use Ansible to install Certificate on server

In the ansible playbook, there are files ````certificate.ca-bundle.j2```` and ````certificate.private.key.j2````. For ````certificate.ca-bundle.j2```` you should put the contents of the concatenated file you make just above. For ````certificate.private.key.j2```` you should use the contents of the generated private key from step 2.

You can then run the ansible play book. The SSL portion of the playbook is using the tag "ssl". Read hear on how to take advantage of ansible tags http://docs.ansible.com/ansible/playbooks_tags.html 

Once you have ran ansible, you can confirm the certificate is install correctly at https://cryptoreport.websecurity.symantec.com/checker/views/certCheck.jsp

Related Resources:

* https://support.comodo.com/index.php?/Default/Knowledgebase/Article/View/637/37/certificate-installation-apache--mod_ssl
* https://wiki.centos.org/HowTos/Https
* https://www.digitalocean.com/community/tutorials/how-to-create-a-ssl-certificate-on-apache-for-centos-6