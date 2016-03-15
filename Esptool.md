### Прошиваем с помощью утилиты Esptool
  - Скачиваем Esptool для своей ОС [ссылка](https://github.com/igrr/esptool-ck/releases)
  - Скачиваем прошивку по [ссылке](https://github.com/kmaximv/Wi-Fi-Sensor/releases)
  - Переводим модуль в режим прошивки 
  - В коммандной строке выполняем комманду:

```bash
Windows
C:\Soft/esptool.exe -vv -cd nodemcu -cb 115200 -cp COM6 -ca 0x00000 -cf C:\Soft/esp_sensor.ino.nodemcu.bin

Linux
./esptool -vv -cd nodemcu -cb 115200 -cp /dev/ttyUSB0 -ca 0x00000 -cf esp_sensor.ino.bin
```

  Пути и номер порта ставим свои.
