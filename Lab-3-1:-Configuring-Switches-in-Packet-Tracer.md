#Configure the switch for ssh
#Enable password
    enable password <password>
    enable secret <secret>
#Remote user for ssh
    username <uzer> privilege 15 password password 0 <password>
    crypto key generate rsa
    line con 0
    password <password>
    login local
    exec-timeout 0 0
    logging synchronous
    line vty 0 15
Show mac address-table