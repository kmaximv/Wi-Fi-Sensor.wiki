### Библиотеки Arduino:

#### Базовые библиотеки

- ArduinoJson   [Ссылка](https://github.com/bblanchon/ArduinoJson)
- Pubsubclient  [Ссылка](https://github.com/knolleary/pubsubclient)
- SimpleTimer   [Ссылка](https://github.com/schinken/SimpleTimer)

#### Опциональные библиотеки

- BH1750        [Ссылка](https://github.com/kmaximv/BH1750/archive/master.zip)
- BME280        [Ссылка](https://github.com/sparkfun/SparkFun_BME280_Arduino_Library)
- HTU21D        [Ссылка](https://github.com/enjoyneering/HTU21D)
- NTPClient     [Ссылка](https://github.com/kmaximv/NTPClient/archive/master.zip)
- EspSoftwareSerial [Ссылка](https://github.com/plerup/espsoftwareserial) (используется с PZEM004T)
- PZEM004T          [Ссылка](https://github.com/olehs/PZEM004T)


Использование опциональных библиотек можно включать/выключать в файле **json_config.h**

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