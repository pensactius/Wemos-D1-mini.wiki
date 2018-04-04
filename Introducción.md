# Introducción a la Wemos D1 mini

La __Wemos D1 mini__  es la hermana pequeña de la familia de placas _WeMos_ basadas en el chip __ESP8266__. Al igual que su hermana mayor -la _Wemos D1_- incorpora un procesador central de 32 bits funcionando a 80 MHz (se puede doblar fácilmente a 160 MHz). Dispone de un completo stack IP + WIFI y además está montada en una placa con pines a la medida de las protoboard.

Muy sencillo de manejar y se programa directamente desde el pluggin IDE de Arduino sin mas complicaciones y con la comodidad de poder incluirlo directamente en la proto board o en las placas de prototipos.

## Instalación del Plugin ESP8266 para Arduino

Para programar la Wemos  D1 mini necesitarás instalar el plugin ESP8266 de Arduino:

* En el editor de _Arduino_ abre el menú _Archivo/Preferencias_

![](https://github.com/pensactius/Wemos-D1-mini/blob/master/assets/Preferencias%20Arduino.PNG)


* En _Gestor de URLs Adicionales de Tarjetas_ clica el icono de la derecha. En el panel que se abre 
introduce la siguiente URL y pulsa _Ok_: 

`http://arduino.esp8266.com/stable/package_esp8266com_index.json`

![](https://github.com/pensactius/Wemos-D1-mini/blob/master/assets/json_url.PNG)


* En el menú _Herramientas_ selecciona la opción _Placa: "..." / Gestor de tarjetas_

![](https://github.com/pensactius/Wemos-D1-mini/blob/master/assets/Gestor_Tarjetas.PNG)


* En el filtro (el campo de texto a la derecha de _Tipo_) introduce '_esp_' y selecciona el plugin '__esp8266__ by __ESP8266 Community__'. Pulsa en __Instalar__

![](https://github.com/pensactius/Wemos-D1-mini/blob/master/assets/esp8266_board.PNG)

Dependiendo de la conexión a Internet que tengasa el proceso puede tardar un poco ya que ha de descargar unos 160MB.

* Una vez instalado el plugin de la ESP8266 aparecerá la placa Wemos D1 mini en la sección _Herramientas/Placa:_

![](https://github.com/pensactius/Wemos-D1-mini/blob/master/assets/Seleccion_Placa.PNG)

* No te olvides de seleccionar el puerto donde está conectada la placa:

![](https://github.com/pensactius/Wemos-D1-mini/blob/master/assets/Seleccion_Puerto.PNG)

Puedes observar las diferentes opciones que hay disponibles relacionadas con la placa, como por ejemplo la velocidad de reloj -CPU Frequency: "80 MHz"- o la velocidad de subida para cargar los programas -__Upload Speed: "921600"__-. Por el momento no entraremos en estos detalles.