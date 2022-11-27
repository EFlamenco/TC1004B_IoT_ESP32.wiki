La librería a ocupar en Python es la siguiente

`import pyrebase`

Esta librería nos permité utilizar diversos métodos para acceder a la base de datos de FireBase.                                                                      
Luego se añade toda la información de la base de datos en una variable llamada config.

`config = {                                                                                                                                                            
"apiKey": "AIzaSyBdwl6PBpsNMa-6uVwxKVOUqrO2cYlhaEI",                                                                                                               
  "authDomain": "proyectoesp32-91402.firebaseapp.com",                                                                                                              
  "databaseURL": "https://proyectoesp32-91402-default-rtdb.firebaseio.com",
  "projectId": "proyectoesp32-91402",
  "storageBucket": "proyectoesp32-91402.appspot.com",
  "messagingSenderId": "1093219874621",
  "appId": "1:1093219874621:web:bc0d0b1400d5f74f5db754",
  "measurementId": "G-FWQXVQTG78"
}`

Después se crea la autenticación, se accede a la base de datos y se escriben los datos.                                                                            
![image](https://user-images.githubusercontent.com/119152592/204127114-22bcbf1f-389a-4897-ac77-55abe1909a08.png)                                                            
Luego se leen los datos de la base de datos en nuestro tópico "test" y se guarda el valor de "número" en una variable.                                            
![image](https://user-images.githubusercontent.com/119152592/204127171-900678dc-0479-4878-8dcb-2ffe738c660b.png)                                                 
Por último se comprueba si el valor de usuario es mayor a 9 y para lograr esto parseamos el string que recibimos de "numero" a integer y usamos un condicional, para ver si es mayor a 9 y de ser el caso cambiar el valor en la base de datos por un "elemento mayor a 9"                                              
![image](https://user-images.githubusercontent.com/119152592/204127239-d60830b0-94c9-466a-adc8-9c4bd30d3955.png)

Si desea conocer más a detalle sobre el código, checa el código completo aqui: [Código](https://github.com/EFlamenco/TC1004B_IoT_ESP32/blob/main/main%20(3).py)