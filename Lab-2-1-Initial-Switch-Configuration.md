Lab 2-1 Initial Switch Configuration
    Enable the switch with enable
Configure the switch with conf t
    running-config startup-config

Switch#configure terminal
Enter configuration commands, one per line.  End with CNTL/Z.
Switch(config)#interface Vlan2
Switch(config-if)#ip address 10.1.2.1 255.255.255.0
Switch(config-if)#no shutdown

Switch(config)#interface FastEthernet 0/1
Switch(config-if)#no switchport
Switch(config-if)#ip address 200.1.1.1 255.255.255.0
Switch(config-if)#no shutdown

Setting the managment ip
     set interface sc0 172.16.84.17 255.255.255.0 172.16.84.255 