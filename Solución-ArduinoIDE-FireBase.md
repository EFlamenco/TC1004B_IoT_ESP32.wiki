En esta sección se explicara paso a paso el código en el que a través del ESP32 y 4 sensores que leen variables físicas, escriben en la base de datos de Firebase los valores.

Las librerias ocupadas en Arduino IDE son las siguientes:
![image](https://user-images.githubusercontent.com/119152592/204124159-143adc46-37c3-4fb3-a65c-4b7e909a7a71.png)                                                        
Estas Librerías se encargan de que los distintos métodos y funciones del programa funcionen correctamente.                                                      
Debido que a través de una conexión a internet escribimos los datos en la base de datos es importante declarar la red y añadir los datos de inicio de sesión a la misma.                                                                                                                                                     
![image](https://user-images.githubusercontent.com/119152592/204124215-f5cb33e0-3cb2-4861-af2e-968d116f1523.png)                                                 
Es importante añadir que si la contraseña de la red no es correcta o no se puede acceder a ella el programa no funcionara.                                                                        
Después se definen diversas variables las cuáles van a ser fundamentales para nuestro programa.
![image](https://user-images.githubusercontent.com/119152592/204124525-42441eab-4ea7-48c7-bc00-f6ad11b7c2b1.png)                                                  
Como se puede ver en la imagen, a través de estas variables se define el pin que detecta los sensores y se crea una variable para realizar las lecturas.           
Así como en la parte anterior se definen los pins del display de 7 segmentos y se declaran diversos valores que el display puede tomar.                                
![image](https://user-images.githubusercontent.com/119152592/204124686-eaf60e90-2d24-4a1b-b4a5-958844a164a8.png)                                             
A partir de los valores que puede tomar el display con la función "segment_display" se implementan en nuestro display de 7 segmentos.                                  
![image](https://user-images.githubusercontent.com/119152592/204124771-f6b2a713-c7bb-4fda-b2aa-cf0178bb244a.png)
![image](https://user-images.githubusercontent.com/119152592/204124788-c1061b32-d9e4-49d2-8b53-ad45d0f50630.png)                                                 
Después se definen diversos valores para corrobar que nuestra base de datos funcione y se pueda acceder a ella.
![image](https://user-images.githubusercontent.com/119152592/204124936-a6618245-8eb2-4045-a6bb-5e13911862aa.png)                                                  
Es importante mencionar que la API KEY y la DATABASE URL tienen que ser de tu propia base de datos para poder acceder a la información enviada.                   
Se inicializa el puerto serial, en donde suceden varios procesos. Primero se inicializa el display de 7 segmentos, se actualiza el ciclo y se imprime en la consola, que se esta conectando a la red.                                                                                                                                          
![image](https://user-images.githubusercontent.com/119152592/204125987-222d0ca3-90be-45cb-bf5d-4c525ae6e733.png)                                                                                                                
Luego se debido a que la red que se quiere acceder tiene acceso protegido, se utilizan distintas funciones para acceder a ella.
![image](https://user-images.githubusercontent.com/119152592/204126065-f68e2cd9-9544-49d9-9ae6-053fece81d7e.png)                                                     
Luego se registra a la base de datos de Firebase, se registra en ella, se inicia y se conecta al internet.
![image](https://user-images.githubusercontent.com/119152592/204126118-96a11420-98c6-4230-bceb-665698927a95.png)                                                    
Por último se imprime en la terminal que los sensores van a empezar a recopilar los datos y se establece el pin que lanza la frecuencia y el que recibe el sonido del Sensor de Distancia Ultrasónico HC-SR04.                                                                                                                
![image](https://user-images.githubusercontent.com/119152592/204126205-01f0435f-ea1a-402c-b5e8-d336adfa763f.png)                                                       
Luego se abre un Ciclo Loop en donde los sensores leen los datos y se escriben en la base de Datos.
Primero se Detecta el sonido más alto, sin delay, ya que debido a que el sonido pasa muy rápido el sensor no captaba correctamente el mismo.                             
![image](https://user-images.githubusercontent.com/119152592/204126301-f5e447c2-8f48-4541-a79c-eb4eb0faf906.png)                                                                                                         
De la misma manera se leen todas las variables de todos los sensores.                                                                                               
![image](https://user-images.githubusercontent.com/119152592/204126317-2aad0c14-ae9d-46db-85a8-24a7ec56f6e1.png)                                                   
Luego se corrobora que no haya ningún error en la lectura de algún sensor de ser el caso se reinicia.                                                                 
![image](https://user-images.githubusercontent.com/119152592/204126370-e160b3d0-6e87-4c7b-9147-4e1ee67e0d57.png)                                                       
Después se corrobora que la base de datos este lista y que se haya registrado el ESP32, además da un delay de 15000 milisegundos.                                   
![image](https://user-images.githubusercontent.com/119152592/204126461-01e4ad15-f4f5-4646-a4ff-adff0af8ca02.png)                                                  
Se escriben los valores ya leídos de los sensores en la base de datos de FireBase.                                                                                 
![image](https://user-images.githubusercontent.com/119152592/204126518-5eb1870f-a57a-40df-b7e0-fc0166d1525a.png)
![image](https://user-images.githubusercontent.com/119152592/204126524-7fdcf24e-ad16-419b-a645-64f47e789e0d.png)
![image](https://user-images.githubusercontent.com/119152592/204126539-57e63813-83c4-42a8-82b3-6dc76910f8be.png)
![image](https://user-images.githubusercontent.com/119152592/204126548-0309ca7e-7447-490b-b918-33042d35dee1.png)
![image](https://user-images.githubusercontent.com/119152592/204126564-7609e446-bff0-40e7-8801-fc9d3662faf7.png)                                                    
Por último se lee el dato número de la base de datos para poder desplegar dicho dato en el display de 7 segmentos, así como que se actualiza el tiempo del ciclo.                                                                                                                                                          
![image](https://user-images.githubusercontent.com/119152592/204126613-465bffcb-812b-4238-8e95-27548980101d.png)

Si busca revisar más a detalle el código y su implementación revisar este archivo [Código](https://github.com/EFlamenco/TC1004B_IoT_ESP32/blob/main/esp32_firebase_tec_muestra_linux.ino)

                                             






                                              


 