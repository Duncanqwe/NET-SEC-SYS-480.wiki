# SUPERMICRO
## ESXI Setup
* Use your IP as well as user name as password to log into your server (supermicro)
* Remote control > IKVM5
> * Power Control > System On >F11 for boot menu > UEFI: USB DISK 2.0 PMAP in the boot menu
> * Install on first HDD > Enter root password > reboot
> * After reboot screen will change to gray and yellow > F2 to configure interfaces
> * Configure Network Management > Network Adapters > Remove first one > only 2nd one should be checked > save > y to restart

## ESXI
* Enable SSH
* Uploading ISOs
> *  Download/find ISO > locate ISO download on system > Storage > select a datastore > Datastore browser > Make ISO Directory if needed > Upload ISO
* Setting up Networking
> * Networking > Virtual Switches > Add Standard Virtual Switch > Remove the uplink since VYOS handles it
* Add a port group
> * New Networking Switch we just made > Port Groups > choose the new switch you just made > Click on the port group (you should see the switch)
* Building a base VM
> * Create new vm > name > Storage > Network Adapter > VM Network | CD/DVD > select ISO
* Setting up VYOS Box
> * User/Passwd = Vyos
> * Install Image > partition=enter > image on sda=yes > image name=enter > Password for vyos > reboot > y
```
delete interfaces ethernet eth0 hw-id
delete interfaces ethernet eth1 hw-id
set interface ethernet eth0 address dhcp
set service ssh listen-address 0.0.0.0
```
* Remove the CDROM
> * CD/DVD > Host Device
* Snapshot (make sure the vm is off)
