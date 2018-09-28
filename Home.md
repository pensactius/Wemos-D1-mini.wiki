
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

<img src="https://github.com/pensactius/IOT-Wemos-D1-mini/blob/master/assets/esp8266/Wemos_Pinout.jpg" width="950">

Como se puede ver en la figura el pin __D7__ corresponde al pin Arduino __13__. Por lo tanto, para activar el pin D7 deberás escribir:

```C++
digitalWrite (13, HIGH)
```

Información Complementaria (fuente: [https://steve.fi/Hardware/d1-pins/](https://steve.fi/Hardware/d1-pins/))
## I2C
I2C can be used to connect up to 127 nodes via a bus that only requires two data wires, known as SDA and SCL.

SDA => D2.
SCL => D1
# SPI
SPI is much simpler than I2C. Master and slave are linked by three data wires, usually called MISO, (Master in, Slave out), MOSI (Master out, Slave in) and M-CLK.

M-CLK => D5
MISO => D6
MOSI => D7
(SPI Bus SS (CS)is D8.)

## Complete Pinout

|Pin    |Function                      |ESP-8266 Pin|
|-------|------------------------------|------------|
|TX     |TXD                           |TXD         |
|RX     |RXD                           |RXD         |
|A0     |Analog input, max 3.3V input  |A0          |
|D0     |IO                            |GPIO16      |
|D1     |IO, SCL                       |GPIO5       |
|D2     |IO, SDA                       |GPIO4       |
|D3     |IO, 10k Pull-up               |GPIO0       |
|D4     |IO, 10k Pull-up, BUILTIN_LED  |GPIO2       |
|D5     |IO, SCK                       |GPIO14      |
|D6     |IO, MISO                      |GPIO12      |
|D7     |IO, MOSI                      |GPIO13      |
|D8     |IO, 10k Pull-down, SS         |GPIO15      |
|G      |Ground                        |GND         |
|5V     |5V                            |-           |
|3V3    |3.3V                          |3.3V        |
|RST    |Reset                         |RST         |

Sabiendo esto, ya estás listo para instalar el plugin ESP8266 de Arduino para realizar tus primeros programas.

[[Siguiente|Instalación]]
