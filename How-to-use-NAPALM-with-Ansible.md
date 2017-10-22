### Need help with Ansible? 
For help with Ansible you can refer to [this repo](https://github.com/ksator/ansible-training-for-junos-automation)  

### napalm-ansible source code 
[Napalm-ansible source code](https://github.com/napalm-automation/napalm-ansible)

### napalm-ansible installation
```
pip install napalm-ansible
```
Then you also need to update your [ansible configuration file](https://github.com/ksator/junos-automation-with-NAPALM/blob/master/ansible.cfg)   
Run the command ```napalm-ansible```

edit the ansible configuration file 
```
nano ansible.cfg
```
and add this section
```
[defaults]
library = /usr/local/lib/python2.7/dist-packages/napalm_ansible
```

