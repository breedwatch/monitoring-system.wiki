# OPTIONS
(all files must be in the directory with the name of the hive id)

## change config over USB
-- conf.ini <br>
the config on the system will be overwritten, except of the scale calibration data

## tare the scale
-- tara

## reset scale
-- reset

## wittypi schedule script
-- schedule.wpi

## change WLAN Network
-- wpa_supplicant.conf

`country=DE` <br>
`ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev` <br>
`update_config=1` <br>
`network={` <br>
        ``ssid="YOURSSID"`` <br>
        ``psk="SUPERPASSWORD"`` <br>
        ``key_mgmt=WPA-PSK`` <br> 
`}` <br>

# STOP COMMAND FROM SSH

`sudo supervisorctl stop all`


## Update system
-- update

