### Замена подстроичного резистора на SMD резисторы

Для того чтобы преобразователь выдавал 3,3V нам нужен резистор на 26кОм.

Если нужного номинала не оказалось, подбираем из двух параллельно подключенных.

Формула расчета:

`(R1 * R2) / (R1 + R2)`

`(30k * 200k) / (30k + 200k) = 26,09 кОм`

[![Schema_LED](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/Schema_LED.png)](/kmaximv/Wi-Fi-Sensor/blob/master/screenshots/Schema_LED.png)