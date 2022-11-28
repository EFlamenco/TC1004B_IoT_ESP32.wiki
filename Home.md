Welcome to the TC1004B_IoT_ESP32 wiki!

Antes de acceder a las demás páginas es muy importante leer esta información, para la resolución del reto se utilizaron 4 sensores los cuales nos leen diferentes variables físicas estos sensores y las variables que leen son:

1. DHT11: Lee temperatura y humedad.
2. Joystick: Lee Eje X y Eje Y.
3. Sensor de Distancia Ultrasónico HC-SR04: Lee la distancia entre el sensor y un objeto que tenga enfrente.
4. Sensor de sonido KY-038: Lee la intensidad del sonido recopilado.

Antes de acceder a las demás paginas es importante leer los contenidos de las [Configuraciones](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Configuraciones), así como también crear una base de datos en Firebase, la cual puedas crear en [Crear una base de datos de FireBase](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Crear-una-base-de-datos-de-FireBase), ya que sin estas la solución no esta completa.

Después de saber que sensor lee cada variable es importante acceder a la pagina [Conexiones](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Conexiones) para conocer más al respecto de estos sensores.

Después de revisar la página de conexiones pasar a [Solución ArduinoIDE-FireBase](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Soluci%C3%B3n-ArduinoIDE-FireBase) para conocer cómo a través del microcontrolador ESP-32 logramos leer las variables de los sensores y escribirlas en la base de datos de FireBase.

En la [Solución Python-FireBase](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Soluci%C3%B3n-Python-FireBase) es el proceso que hicimos para a través de python acceder a la base de datos leer información de ella y modificar la misma, dependiendo de una condición.

Para un funcionamiento más tangible de la solución revisar [Solución AppInventor](https://github.com/EFlamenco/TC1004B_IoT_ESP32/wiki/Soluci%C3%B3n-AppInventor), en donde se explica el desarrollo de una pequeña aplicación móvil y su aplicación en la solución del reto.