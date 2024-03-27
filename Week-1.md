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
* After snapshot change the 2nd Network Adapter to your new switch
```
delete interface ethernet eth0 address dhcp
set interfaces ethernet eth0 address <IP>/<Subnet Mask>
set protocols static route 0.0.0.0/0 next-hop 192.168.7.250
set interfaces ethernet eth0 description CYBERLAB
set interfaces ethernet eth0 description 480-WAN
set interfaces ethernet eth1 address 10.0.17.2
set system name-server 192.168.4.4
set system name-server 192.168.4.5
set service dns forwarding listen-address 10.0.17.2
set service dns forwarding allow-from 10.0.17.0/24
set service dns forwarding system
set nat source rule 10 source address 10.0.17.0/24
set nat source rule 10 outbound-interface eth0
set nat source rule 10 translation address masquerade
set system host-name 480-fw
```
* Ping google.com to test
* XUbuntuWan
> * Create VM > Linux | Ubuntu 64 > Storage > CPU 2 | RAM 3 GB | Hard Disk 30 GB | Disk Provisioning Thin | Network Adapter VM Network | Set ISO and connects on power on
# Script for VM setup:
```
#!/bin/sh
#script to prepare ubuntu desktop vm for linked cloning
apt-get update
apt-get upgrade
#chrome remote desktop
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install --assume-yes ./google-chrome-stable_current_amd64.deb

wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb
sudo apt install --assume-yes ./chrome-remote-desktop_current_amd64.deb

#open ssh
apt-get install -y open-vm-tools-desktop openssh-server
cat /dev/null > /var/log/wtmp 
cat /dev/null > /var/log/lastlog 
rm -rf /tmp/*
rm -rf /var/tmp/*
rm -f /etc/ssh/ssh_host*
rm -f /etc/udev/rules.d/70-persistent-net.rules
cat <<EOL | sudo tee /etc/rc.local
#!/bin/sh -e
test -f /etc/ssh/ssh_host_dsa_key || dpkg-reconfigure openssh-server
exit 0
EOL
echo xubuntu > /etc/hostname
apt-get clean
chmod +x /etc/rc.local
systemctl stop apt-daily-upgrade.timer
systemctl disable apt-daily-upgrade.timer
systemctl stop apt-daily.timer
systemctl disable apt-daily.timer
sudo apt autoremove -y
#truncate the machine id to avoid duplicate dhcp
#OM fixes
echo -n > /etc/machine-id
rm /var/lib/dbus/machine-id
ln -s /etc/machine-id /var/lib/dbus/machine-id
```
* To pull script wget from the github page
* After you run the script reboot
* CDROM aka CD/DVD change to host device > base snapshot > Network adapter 480-wan > power on
* Set up new sudo user & hostname > change to that user
* Set up static IP
> * Manual > IP 10.0.17.100/24 | gateway 10.0.17.2 | dns 10.0.17.2 | 480.local