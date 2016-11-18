## Пересылка логов с ESP на syslog server

В качестве **syslog** сервера будем использовать **rsyslog** на линуксе. Проверялось на **Linix Mint 18**.

Раскомментируем две строчки в файле конфигурации, чтобы разрешить принимать логи с других устройств:

`sudo nano /etc/rsyslog.conf`

    module(load="imudp")
    input(type="imudp" port="514")


Создаем файл настроек, для того чтобы логи с определенных ip попадали в отдельные файлы:

`sudo nano /etc/rsyslog.d/60-esp.conf`

    :fromhost-ip,isequal,"192.168.2.121" /var/log/esp/energyMon2.log
    :fromhost-ip,isequal,"192.168.2.1" /var/log/esp/2.log

Создаем папку для логов:

    sudo mkdir /var/log/esp

Выставляем владельца и права:

    sudo chown root:syslog /var/log/esp/
    sudo chmod -R 775 /var/log/esp/

Перезапускаем сервис rsyslog:

    sudo service rsyslog restart

Смотрим в реальном времени как сыпятся логи с наших устройств:

    sudo tail -f -n 10 /var/log/esp/energyMon2.log