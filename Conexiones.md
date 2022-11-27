Antes de describir las conexiones es importante listar todos los elementos usados en nuestra solución y el pinout de cada uno.
* ESP32 WROOM
![image](https://user-images.githubusercontent.com/119152592/204127931-951b304c-2042-45fe-8634-e8a384c76c87.png)

* Sensor DHT11                                                                                                                                                    
![image](https://user-images.githubusercontent.com/119152592/204128197-5fabc704-5b8e-465e-9f01-1443c145d5a0.png)

* Joystick                                                                                                                                                          
![image](https://user-images.githubusercontent.com/119152592/204128221-a1f9d9cb-6ff2-4117-a08f-bd70376237e2.png)

* Sensor de sonido KY-038                                                                                                                                                                          
![image](https://user-images.githubusercontent.com/119152592/204128103-27329da0-b82b-4b50-94e3-3f1362780dc9.png)

* Sensor de Distancia Ultrasónico HC-SR04                                                                                                                                                             
![image](https://user-images.githubusercontent.com/119152592/204128169-8d3ae10f-7ba3-411e-9139-6777eb0914ba.png)

* Display de 7 segmentos                                                                                                                                                                                                                          
![image](https://user-images.githubusercontent.com/119152592/204128062-34f9672e-ac33-41cc-a664-483bcf78480d.png)

Conexiones utilizadas.
* Sensor DHT11 (Pin utilizado 14)                                                                                                                                     
![esp32 dht11 sensor](https://user-images.githubusercontent.com/119152592/204128019-936ffc65-71b8-424b-9a3d-28bb7b191264.png)                                   

* Display de 7 segmentos (Pines utilizados 0, 21, 5,23,22,16,19) Cabe mencionar que en la imagen se utiliza un Arduino como microcontrolador en vez de un ESP32 pero las conexiones son las mismas, solo cambian los pines, además se utilizaron resistencias para que el display no se quemara con el voltaje.                          
![image](https://user-images.githubusercontent.com/119152592/204128737-4694fa1c-c8da-4fe7-8d5e-7625bfb307c2.png)

* Sensor de Distancia Ultrasónico HC-SR04 (Pins Utilizados Trigger=13, Echo=33) Cabe mencionar que en la imagen se utiliza un Arduino como microcontrolador en vez de un ESP32 pero las conexiones son las mismas, solo cambian los pines.                                                                                                                                                                                                                                             
![image](https://user-images.githubusercontent.com/119152592/204128583-2deac9fe-c490-4f9f-a2ba-ae521e27a6eb.png)

* Sensor de sonido KY-038 (Pin utilizado 34) Cabe mencionar que en la imagen se utiliza un Arduino como microcontrolador en vez de un ESP32 pero las conexiones son las mismas, solo cambian los pines, además en este caso en la imagen se conecta a un pin digital en vez de analógico como lo realizamos nosotros.                                                                                                                                                                       
![image](https://user-images.githubusercontent.com/119152592/204128999-00a79c1c-8a92-4859-9b14-a6bfee911f54.png)

* Joystick (Pins Utilizados EjeX=32, EjeY=35) Cabe mencionar que en la imagen se utiliza un Arduino como microcontrolador en vez de un ESP32 pero las conexiones son las mismas, solo cambian los pines, además en este caso el cable azul el cuál esta conectado a un pin digital no o utilizamos nosotros, ya que a través de los pines analógicos leemos los ejes.
![image](https://user-images.githubusercontent.com/119152592/204129104-83a1dfd3-b945-4133-b640-4bbe79861e98.png)

## Imágenes de nuestras conexiones.
![image](https://user-images.githubusercontent.com/119152592/204129163-5053218a-6764-46a4-ae92-250bfd7fd268.png)                                                 
![image](https://user-images.githubusercontent.com/119152592/204129173-a05f3c86-5efe-4666-801d-e7dd59a498cd.png)                                                 
![image](https://user-images.githubusercontent.com/119152592/204129179-98ea836c-b2ef-429d-9084-f2cf38460e38.png)                                                 
![image](https://user-images.githubusercontent.com/119152592/204129183-fed858ae-fe2b-4a9a-8813-1514c7972c77.png)                                                 
![image](https://user-images.githubusercontent.com/119152592/204129190-d1e7bda5-ee4c-42f8-b594-f540f8bd2c9e.png)                                                  
![image](https://user-images.githubusercontent.com/119152592/204129202-9a3a3a89-ebe0-4924-8f4b-c0f117a0d9c0.png)




