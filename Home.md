# SLAMP Server

## NOTE: currently working on improving documentation

SLAMP is a set of ansible playbooks which can easily provision a LAMP server with a common configuration so you can get your new server up and running quickly. The S stands for Symfony, as I often use this repository for Symfony applications, but it works great for any PHP application.

The Ansible Playbook can provision a vagrant/virtual box or any other suitable hosting environment.

### Server Configuration

* CentOs 7.2
* PHP 5.6
* MySQL 5.6
* Apache 2.4
* Git 2
* GD 2.1
* ImageMagick (TODO)
* GhostScript (TODO)
* Memcache 1.4
* Composer
* Phing
* Xdebug (If requested)
* SSL (If requested)
* BasicAuth (If requested)

### Features

* Easily setup Git Deployment keys
* .....

### Symfony Specific Features

* When using Symcore Skeleton Application, the Symfony environment will be set automatically. (need for app_dev.php completely eliminated, and no need to pass they environment when running Symfony console commands)
* Terminal shortcut "symcon" for running Symfony console commands.

### Advantages of SLAMP

* Deploy a server in minutes with all common tools installed and avoid routine server configuration tasks
* Deploy a near identical dev, beta (Staging) and production server. Difference between servers can easily be configured.
* There is a record of the server configuration so you can easily deploy a new server at a later stage or deploy a server to a new hosting company.

 
### How to use this repository

* Fork repository and checkout to a location such as ````/work/{{ my-project }}/slamp````
* Search the code for ````[[EDIT]]```` and replace them with suitable values
* Feel free to change anything else in your fork to suit your needs.

#### Running the Ansible Playbook

* You must install Ansible on you local/host machine
* Machine must have ssh access to the machine you want to provision (via SSH keys). For the vagrant, consider using the "insecure_private_key"

````
ansible-playbook -i /work/{{ my-project }}/slamp/ansible/hosts /work/{{ my-project }}/slamp/ansible/all.yml
--extra-vars "root_password={{ root password }} mysql_password={{ mysql password }}" --skip-tags "ssl,git2,repo,basic_auth" --limit="{{ansible host name}}"
````
"ansible host name" can be either dev, beta or prod