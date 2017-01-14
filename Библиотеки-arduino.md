### Библиотеки Arduino:

С версии выше 1.12 все используемые библиотеки будут включены в состав проекта. 

Находятся они в папке esp_sensor/libraries

#### Базовые библиотеки

- ArduinoJson   [Ссылка](https://github.com/bblanchon/ArduinoJson)
- Adafruit MQTT [Ссылка](https://github.com/adafruit/Adafruit_MQTT_Library)
- SimpleTimer   [Ссылка](https://github.com/schinken/SimpleTimer)

#### Опциональные библиотеки

- BH1750 (_forked_)    [Ссылка](https://github.com/kmaximv/BH1750/archive/master.zip)
- BME280               [Ссылка](https://github.com/sparkfun/SparkFun_BME280_Arduino_Library)
- HTU21D               [Ссылка](https://github.com/enjoyneering/HTU21D)
- Adafruit Adafruit-Sensor [Ссылка](https://github.com/adafruit/Adafruit_Sensor)
- Adafruit DHT-sensor-library  [Ссылка](https://github.com/adafruit/DHT-sensor-library)
- NTPClient (_forked_) [Ссылка](https://github.com/kmaximv/NTPClient/archive/master.zip)
- PZEM004T (_forked_)  [Ссылка](https://github.com/kmaximv/PZEM004T/archive/master.zip)
- OneWire              [Ссылка](https://github.com/PaulStoffregen/OneWire)


Использование опциональных библиотек можно включать/выключать в файле **user_config.h**

```
// --------------- Supported Sensors (Uncomment for Enable) -------------------
//#define DHT_ON
//#define BME280_ON
//#define SHT21_ON
//#define BH1750_ON
//#define PZEM_ON
//-----------------------------------------------------------------------------
```
_Раскомментируйте строку, чтобы включить функционал библиотеки_


### Библиотека NTPClient

NTP сервер желательно указать ip-адресом а не DNS именем.
В родной библиотеке Arduino IDE **wifi_drv.cpp** очень криво преобразование имени в ip-адрес. Если он не находит имя в DNS, то вешает ESP на 10 секунд, после чего до неё уже не достучаться. С ip-адресом таких проблем нет.