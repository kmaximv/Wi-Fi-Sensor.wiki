### Arduino библиотеки
- [EspSoftwareSerial](https://github.com/plerup/espsoftwareserial)
- [PZEM004T](https://github.com/olehs/PZEM004T)

### Web-интерфейс
[![Status](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/web/pzem_status.png)](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/web/pzem_status.png)

## Общаемся с PZEM004T по UART

Добавляем доступ на UART
```bash
sudo chmod 666 /dev/ttyACM0
```

Прописываем адрес устройства
```bash
echo -e "\xB4\x00\x00\x00\x00\x00\xB4" > /dev/ttyACM0
```

Посылаем запрос на значение напряжения
```bash
echo -e "\xB0\x00\x00\x00\x00\x00\xB0" > /dev/ttyACM0
```

Ток
```bash
echo -e "\xB1\x00\x00\x00\x00\x00\xB1" > /dev/ttyACM0
```

Активная мощность
```bash
echo -e "\xB2\x00\x00\x00\x00\x00\xB2" > /dev/ttyACM0
```

Wh
```bash
echo -e "\xB3\x00\x00\x00\x00\x00\xB3" > /dev/ttyACM0
```
Для сброса показаний необходимо нажать и удерживать 5 секунд кнопку на плате, затем отпустить и еще раз нажать.


Также посылать и получать данные в HEX формате можно программой CuteCom

![CuteCom](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/CuteCom.png)
