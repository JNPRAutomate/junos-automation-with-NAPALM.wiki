### Need help with Ansible? 
For help with Ansible you can refer to [this repo](https://github.com/ksator/ansible-training-for-junos-automation)  

### napalm-ansible source code 
[Napalm-ansible source code](https://github.com/napalm-automation/napalm-ansible)

### napalm-ansible doc 
http://napalm.readthedocs.io/en/latest/tutorials/ansible-napalm.html 

### napalm-ansible installation
```
pip install napalm-ansible
```
### Update your ansible.cfg file
You also need to update your [ansible configuration file](https://github.com/ksator/junos-automation-with-NAPALM/blob/master/ansible.cfg)   
Run this command:  
```
# napalm-ansible
To make sure ansible can make use of the napalm modules you will have
to add the following configurtion to your ansible configureation
file, i.e. `./ansible.cfg`:

    [defaults]
    library = /usr/local/lib/python2.7/dist-packages/napalm_ansible

For more details on ansible's configuration file visit:
https://docs.ansible.com/ansible/latest/intro_configuration.html
root@ubuntu:~/junos-automation-with-NAPALM#
```

Edit the ansible configuration file 
```
nano ansible.cfg
```
and add this section
```
[defaults]
library = /usr/local/lib/python2.7/dist-packages/napalm_ansible
```

