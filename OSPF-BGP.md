### OSPF 
_This negates the need for manual path finding and allows the routers to dictate the paths the data will take by themselves_

first set up ip address and netmasks in config
make sure all vlans are correct and set to the right network addresses

_syntax_ `router(config)#router ospf _instance_number_` apparently 1 is fine, I should research this and find out what this number actually means

_syntax_ `router(config-router)#network _network-address_ _wildcard-mask_ area 0` _wildcard-mask_ is the inverted netmask

***

### BDG