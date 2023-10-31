## Configuring BGP
* enable and config t in command line
* router bgp (AS number) 
Ex. router bhp 1010
* neighbor (IP address) remote-as (AS number of the neighbor) 
Ex. neighbor 192.168.2.2 remote-as 3033
* network (IP address) mask (subnet mask of the IP) 
Ex. network 192.168.2.0 mask 255.255.255.252
