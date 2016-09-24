Добавляем доступ на UART
sudo chmod 666 /dev/ttyACM0

Прописываем адрес устройства
echo -e "\xB4\x00\x00\x00\x00\x00\xB4" > /dev/ttyACM0

Посылаем запрос на значение напряжения
echo -e "\xB0\x00\x00\x00\x00\x00\xB0" > /dev/ttyACM0

Ток
echo -e "\xB1\x00\x00\x00\x00\x00\xB1" > /dev/ttyACM0

Активная мощность
echo -e "\xB2\x00\x00\x00\x00\x00\xB2" > /dev/ttyACM0

Wh
echo -e "\xB3\x00\x00\x00\x00\x00\xB3" > /dev/ttyACM0
Для сброса показаний необходимо нажать и удерживать 5 секунд кнопку на плате.


Также посылать и получать данные в HEX формате можно программой CuteCom

Библиотека для Arduino IDE [скачать](https://github.com/olehs/PZEM004T)

