Para la solución del reto se tuvieron que realizar diversas configuraciones para que nuestro código y nuestra aplicación funcionara correctamente.
## Configuración del ESP32.
Para poder conectar el microcontrolador ESP-32 a la computadora, fue necesario realizar unas configuraciones en el software Arduino IDE. Iniciando por agregar el ESP-32 por medio de las preferencias.                                                                                                                   
![image](https://user-images.githubusercontent.com/119152592/204174842-a9bbdc9e-2215-4312-a1a8-af18d24ed827.png)                                                 
Después en la parte de "Additional Boards Manager URLs" se agrega el siguiente link:https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json                                                                                                                                          
![image](https://user-images.githubusercontent.com/119152592/204174994-c2214ee9-9224-46b7-806b-120e12c8bce7.png)                                            
Después de agregar la liga, el microcontrolador ya puede ser reconocido, pero se necesita agregar la placa mediante "tools". seleccionando "Board", seguido de esp32, en nuestro caso buscamos la placa "ESP32-WROOM-DA Module".                                                                                                                  
![image](https://user-images.githubusercontent.com/119152592/204175209-b172f408-d29f-43f5-99d6-a047f73d6336.png)                                           
Al seleccionar la placa se tiene que seleccionar el puerto en el que se conecta a la computadora, y ya estará listo para usar el ESP-32.                            
![image](https://user-images.githubusercontent.com/119152592/204175451-5ed695ba-b461-4751-9b0a-0e2e20247cdc.png)

## Configuración Red Wifi.
Para poder conectarnos a la red Wifi fue importante declarar correctamente el nombre de la misma, así como ingresar los datos para acceder a ella correctamente. En nuestro caso, ya que nos conectamos a la red institucional de la escuela, fue importante definir la matricula de un alumno y la contraseña de la misma.                                                                                                                                           
![image](https://user-images.githubusercontent.com/119152592/204173906-8935bb84-b939-434c-a13a-fc2d6d67db77.png)

## Configuración FireBase.
En el caso de la base de datos de Firebase, para poder acceder a ella se necesito conseguir el API-KEY y la URL de nuestra base de datos, es muy importante que estos valores sean de tu propia base de datos, para que se puedan escribir o leer los valores en tu base de datos.                                             
![image](https://user-images.githubusercontent.com/119152592/204174126-22167077-6295-42ae-a2cc-9057fe21eae5.png)

# Configuración AppInventor
Como sucede en la configuración de Firebase es de suma importancia definir tanto la API-KEY como la URL de la base de datos, pero además para poder acceder a la información de la base de datos es importante poner el tópico donde se encuentran los datos en nuestro caso este se llama "test", el dado caso que no se tenga este recuadro se deja vacío.                                                                                                                       
![image](https://user-images.githubusercontent.com/119152592/204174363-18aa0bca-3821-40d1-8ddf-ad6b3df0ffb9.png)                                              
Como se pude ver en la imagen el "FireBase Token" es la API_KEY.
