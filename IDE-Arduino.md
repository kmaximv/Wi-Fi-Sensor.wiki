### Прошиваем с помощью IDE Arduino
   - Устанавливаем IDE Arduino 1.6.13
   - Устанавливаем Arduino core for ESP8266 Stable version  [Ссылка](https://github.com/esp8266/Arduino#stable-version-)
   - Устанавливаем Arduino ESP8266 filesystem uploader 3.0  [Ссылка](https://github.com/esp8266/arduino-esp8266fs-plugin)
   - Устанавливаем библиотеки Arduino, перечисленные [ниже] (https://github.com/kmaximv/Wi-Fi-Sensor/wiki/Библиотеки-arduino)
   - Скачиваем файлы по [ссылке](https://github.com/kmaximv/Wi-Fi-Sensor/tree/master/esp_sensor)
   - Открываем файл с расширением *.ino в программе IDE Arduino
   - Выбираем наш модуль в настройках 

  [![arduino-ide](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/thumbs/arduino-ide.png)](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/arduino-ide.png)

   - Переводим модуль в режим прошивки 
   - Прошиваем, нажав кнопку "Загрузка"
   - Перезагружаем еще раз в режим прошивки и записываем файлы с папки **data** во **flash** ESP