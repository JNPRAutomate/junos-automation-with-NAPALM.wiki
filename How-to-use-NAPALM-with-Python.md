### Need help with Python? 
For help with Python programming, you can refer to [this repo](https://github.com/JNPRAutomate/python-training-for-network-engineers) 

### NAPALM Installation:  
```
sudo pip install napalm
sudo pip install napalm-yang
```

### Open a connection to the device
```
>>> import napalm
>>> from pprint import pprint as pp
>>> driver = napalm.get_network_driver('junos')
>>> device = driver(hostname='172.30.179.107', username='pytraining', password='Poclab123', optional_args={'port': 830})
>>> device.open()
>>> device.username
'pytraining'
>>> device.is_alive()
{u'is_alive': True}
>>>
```
### Load a configuration to the device 
```
# more hostname_config.txt
system {
    host-name newhostname;
}
```
```
>>> device.load_merge_candidate(filename='hostname_config.txt')
>>> device.compare_config()
'[edit system]\n-  host-name ex4200-7;\n+  host-name newhostname;'
>>> print device.compare_config()
[edit system]
-  host-name ex4200-7;
+  host-name newhostname;
>>> device.rollback()
```
### Use a getter:
```
>>> pp(device.get_facts())
{u'fqdn': u'newhostname.poc-nl.jnpr.net',
 u'hostname': u'newhostname',
 u'interface_list': ['ge-0/0/0',
                     'ge-0/0/1',
                     'ge-0/0/2',
                     'ge-0/0/3',
                     'ge-0/0/4',
                     'ge-0/0/5',
                     'ge-0/0/6',
                     'ge-0/0/7',
                     'ge-0/0/8',
                     'ge-0/0/9',
                     'ge-0/0/10',
                     'ge-0/0/11',
                     'ge-0/0/12',
                     'ge-0/0/13',
                     'ge-0/0/14',
                     'ge-0/0/15',
                     'ge-0/0/16',
                     'ge-0/0/17',
                     'ge-0/0/18',
                     'ge-0/0/19',
                     'ge-0/0/20',
                     'ge-0/0/21',
                     'ge-0/0/22',
                     'ge-0/0/23',
                     'ge-0/0/24',
                     'ge-0/0/25',
                     'ge-0/0/26',
                     'ge-0/0/27',
                     'ge-0/0/28',
                     'ge-0/0/29',
                     'ge-0/0/30',
                     'ge-0/0/31',
                     'ge-0/0/32',
                     'ge-0/0/33',
                     'ge-0/0/34',
                     'ge-0/0/35',
                     'ge-0/0/36',
                     'ge-0/0/37',
                     'ge-0/0/38',
                     'ge-0/0/39',
                     'ge-0/0/40',
                     'ge-0/0/41',
                     'ge-0/0/42',
                     'ge-0/0/43',
                     'ge-0/0/44',
                     'ge-0/0/45',
                     'ge-0/0/46',
                     'ge-0/0/47',
                     '.local.',
                     'vcp-0',
                     'vcp-1',
                     'bme0',
                     'dsc',
                     'gre',
                     'ipip',
                     'lo0',
                     'lsi',
                     'me0',
                     'mtun',
                     'pimd',
                     'pime',
                     'tap',
                     'vlan',
                     'vme'],
 u'model': u'EX4200-48T',
 u'os_version': u'12.3R11.2',
 u'serial_number': u'BP0208111225',
 u'uptime': 4527600,
 u'vendor': u'Juniper'}
```
```
>>> print device.get_facts()['hostname']
newhostname

```
### Close the connection to the device
```
>>> device.is_alive()
{u'is_alive': True}
>>> device.close()
>>> device.is_alive()
{u'is_alive': False}
>>> exit()
```

### More examples
For more examples, you can look at the python scripts at the [root of the repository](https://github.com/JNPRAutomate/junos-automation-with-NAPALM). 
- [junos_get_config.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/junos_get_config.py)
- [junos_get_config_topology.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/junos_get_config_topology.py)
- [junos_get_bgp_config.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/junos_get_bgp_config.py)
- [junos_get_bgp_neighbors.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/junos_get_bgp_neighbors.py)
- [junos_get_bgp_neighbors_details.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/junos_get_bgp_neighbors_details.py)
- [junos_get_facts.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/junos_get_facts.py)
- [junos_get_interfaces.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/junos_get_interfaces.py)
- [junos_get_lldp_neighbors.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/junos_get_lldp_neighbors.py)
- [configure_hostname.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/configure_hostname.py)
- [configure_bgp.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/configure_bgp.py)
- [configure_bgp_topology.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/configure_bgp_topology.py)
- [validator.py](https://github.com/JNPRAutomate/junos-automation-with-NAPALM/blob/master/validator.py)
