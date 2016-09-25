http://piboard.io/topic/6/%D0%BE%D0%BF%D0%B5%D1%80%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D0%B5-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B-%D0%B4%D0%BB%D1%8F-orange-pi

http://www.armbian.com/orange-pi-pc/

http://image.armbian.com/Armbian_5.20_Orangepipc_Debian_jessie_3.4.112.7z

sudo dd if=Armbian_5.20_Orangepipc_Debian_jessie_3.4.112.img of=/dev/sdd bs=1M

nano /etc/network/interfaces

allow-hotplug eth0

iface eth0 inet static
    address 192.168.2.144
    netmask 255.255.255.0
    gateway 192.168.2.1


Java 8

```bash
echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | tee /etc/apt/sources.list.d/webupd8team-java.list
echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
apt-get update
apt-get install oracle-java8-installer
```