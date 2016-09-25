### Операционные системы для Orange Pi [ссылка](http://piboard.io/topic/6/%D0%BE%D0%BF%D0%B5%D1%80%D0%B0%D1%86%D0%B8%D0%BE%D0%BD%D0%BD%D1%8B%D0%B5-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B-%D0%B4%D0%BB%D1%8F-orange-pi)

### Armbian

[http://www.armbian.com/orange-pi-pc/](http://www.armbian.com/orange-pi-pc/)

Скачать [Armbian_5.20_Orangepipc_Debian_jessie_3.4.112](http://image.armbian.com/Armbian_5.20_Orangepipc_Debian_jessie_3.4.112.7z)

Записываем на SD
```bash
# sudo dd if=Armbian_5.20_Orangepipc_Debian_jessie_3.4.112.img of=/dev/sdd bs=1M
```

### Стандартный пароль

    Login: root
    Pass: 1234


Static IP
```bash
# nano /etc/network/interfaces

allow-hotplug eth0

iface eth0 inet static
    address 192.168.2.144
    netmask 255.255.255.0
    gateway 192.168.2.1
```

Часовой пояс

    dpkg-reconfigure tzdata

Меняем частоту процессора min_speed и max_speed

    nano /etc/default/cpufrequtils
    service cpufrequtils restart


### Java 8

```bash
echo "deb http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | tee /etc/apt/sources.list.d/webupd8team-java.list
echo "deb-src http://ppa.launchpad.net/webupd8team/java/ubuntu xenial main" | tee -a /etc/apt/sources.list.d/webupd8team-java.list
apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-keys EEA14886
apt-get update
apt-get install oracle-java8-installer
```

Проверяем версию
```bash
# java -version

java version "1.8.0_101"
Java(TM) SE Runtime Environment (build 1.8.0_101-b13)
Java HotSpot(TM) Client VM (build 25.101-b13, mixed mode)
```

# OpenHab

    wget -qO - 'https://bintray.com/user/downloadSubjectPublicKey?username=openhab' | apt-key add -
    echo "deb http://dl.bintray.com/openhab/apt-repo stable main" | tee /etc/apt/sources.list.d/openhab.list
    apt-get update
    apt-get install openhab-runtime


### Автозагрузка 

```bash
/bin/systemctl daemon-reload
/bin/systemctl enable openhab.service
/bin/systemctl start openhab.service
```

### Addons

    apt-get install openhab-addon-binding-mpd
    apt-get install openhab-addon-binding-mqtt
    apt-get install openhab-addon-binding-zwave
    apt-get install openhab-addon-io-myopenhab
    apt-get install openhab-addon-persistence-rrd4j

# Mosquitto

    wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key
    apt-key add mosquitto-repo.gpg.key
 
    cd /etc/apt/sources.list.d/

    wget http://repo.mosquitto.org/debian/mosquitto-jessie.list

    apt-get update
    apt-get install mosquitto

Проверяем слушает ли mosquitto на порту 1883:

    netstat -anplt | grep 1883

### Смотрим температуру процессора

    cat /sys/devices/virtual/thermal/thermal_zone0/temp