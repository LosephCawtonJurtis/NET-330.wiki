### OSPF 
_This negates the need for manual path finding and allows the routers to dictate the paths the data will take by themselves_

first set up ip address and netmasks in config
make sure all vlans are correct and set to the right network addresses

_syntax_ `router(config)#router ospf _instance_number_` apparently 1 is fine, I should research this and find out what this number actually means

_syntax_ `router(config-router)#network _network-address_ _wildcard-mask_ area 0` _wildcard-mask_ is the inverted netmask

***

### BDG
_Just the worst thing in the world, this sucks. Hate it_

set up ip addresses and masks, along with the other perquisites for ospf

_syntax_ `router(config)#router bgp _AS-number_` this should be displayed or given to you somewhere

_syntax_ `router(config)#neighbor _next-ip-on-this-network_ remote-as _AS-number-of-that-circle_` I got really confused with this one, it will be the next ip on the network you're setting up but using the AS-number of the router that ip is assigned to

_syntax_ `router(config)#network _network-address_ mask _normal-subnetmask_` do this for each network connected to this router even one's that aren't just between routers

***