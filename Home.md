
![](https://github.com/pensactius/Wemos-D1-mini/blob/master/assets/Wemos_placa.png)

# Introducción a la Wemos D1 mini

La __Wemos D1 mini__  es la hermana pequeña de la familia de placas _WeMos_ basadas en el chip __ESP8266__. Al igual que su hermana mayor -la _Wemos D1_- incorpora un procesador central de 32 bits funcionando a 80 MHz (se puede doblar fácilmente a 160 MHz). Dispone de un completo stack IP + WIFI y además está montada en una placa con pines a la medida de las protoboard.

Muy sencillo de manejar y se programa directamente desde el pluggin IDE de Arduino sin mas complicaciones y con la comodidad de poder incluirlo directamente en la proto board o en las placas de prototipos.

# Pinout Wemos D1 mini

Aunque la Wemos D1 mini se puede programar directamente con Arduino usando prácticamente las mismas funciones que ya conocemos hay una diferencia importante: la nomenclatura de los pines. Es decir, el pin D7 de la Wemos D1 mini __NO__ corresponde al pin 7 de Arduino. Si escribes:

```C++
digitalWrite (7, HIGH)
```

No estarás activando el pin D7. Para saber qué pin hay que poner en el código deberás consultar la siguiente imagen:

<img src=https://github.com/pensactius/IOT-Wemos-D1-mini/blob/master/assets/esp8266/Wemos_Pinout.jpg width="100%" height="100%">

Como se puede ver en la figura el pin __D7__ corresponde al pin Arduino __13__. Por lo tanto, para activar el pin D7 deberás escribir:

```C++
digitalWrite (13, HIGH)
```

Sabiendo esto, ya estás listo para instalar el plugin ESP8266 de Arduino para realizar tus primeros programas.

[[Siguiente|Instalación]]
