### Переделка на 3.3V

Чтобы модуль работал от 3.3V на PZEM 004T меняем резистор _R17_ **1 kOm** на **510 Om**

### Web-интерфейс
![Status](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/PZEM/pzem_status.png)

### OpenHab

Файлы настроек [Ссылка](https://github.com/kmaximv/Wi-Fi-Sensor/tree/master/OpenHab/PZEM/configurations)

Иконки [Ссылка](https://github.com/kmaximv/Wi-Fi-Sensor/tree/master/OpenHab/PZEM/icons)

![Home](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/PZEM/OpenHab_home.png)
![Energy](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/PZEM/OpenHab_energy.png)

### Тестовый образец

![EnergyMon](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/PZEM/test_sample.jpg)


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

![CuteCom](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/PZEM/CuteCom.png)
