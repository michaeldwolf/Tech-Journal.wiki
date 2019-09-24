mount the flash

    flash_init

rename the flash files and boot the switch

    rename flash:config flash:config.old
    boot

Power on the switch

    rename flash:config.old flash:config.text

Copy the former config into memory

    Switch#copy flash:config.text system:running-config
    Destination filename [running-config]?

    !--- Press Return or Enter.

With the configuration file reloaded you can reset the password.

    
    !--- To overwrite existing secret password

    Sw1(config)#enable secret <new_secret_password>

    !--- To overwrite existing console password
    Sw1(config-line)#line con 0
    Sw1(config-line)#password <new_console_password>