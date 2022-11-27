En esta sección se explicara el desarrollo de una aplicación movil en la que se pueda observar la información de la base de datos actualizada y que por medio de dos campos de texto, uno llamado llamado usuario y otro llamado número, permita al usuario llenar información en la base de datos.
### Diseño.
En el caso del diseño se tiene uno muy sencillo, pero concreto, el cuál cumple con todas las funcionalidades especificas en el reto.                                  
![image](https://user-images.githubusercontent.com/119152592/204130596-56a5de9e-fd7c-41f0-94ca-961234899abd.png)                                                 
Se puede observar en la imagen unos rectangulos en blanco arriba de "usuario" y "número" en donde el usuario ingresa el valor que desea escribir en la base de datos.

### Código en Bloques.
En el caso de la programación en AppInventor esta se hizó mediante el uso de los bloques, los cuáles son un poco más amigables a los programadores principiantes y sencillos de utilizar.

Para que nuestra aplicación se conectara a la base de datos es importante definir correctamente los datos de la base de datos.                                       
![image](https://user-images.githubusercontent.com/119152592/204130693-17397c85-07dc-4ee2-a1c0-4304666db4dc.png)                                               

En el caso de los Bloques se utilizaron dos.                                                                                                                     
El primero que se activa cuando detecta un cambio en la base de datos, para que la información este siempre actualizada, en donde a través del nombre de donde se imprime el valor en la base de datos lo recupera y lo escribe en la aplicación y así con todas las variables que se muestran en la pantalla.                                                                                 
![image](https://user-images.githubusercontent.com/119152592/204130896-93b08598-6a61-4bf0-a6a0-dee2083d3193.png)

El segundo bloque fue utilizado para enviar la información que el usuario ingresa en los EntryBox, de "usuario" y "número" a la base de datos, en donde solo se envían los datos si se pica el botón de "Enviar".                                                                                                           
![image](https://user-images.githubusercontent.com/119152592/204130970-9fe3e8a8-d50d-42ea-90cf-7f05f6b60c83.png)

Si necesitas probar la aplicación es necesario descargar este [Archivo](https://github.com/EFlamenco/TC1004B_IoT_ESP32/blob/main/demo_firebase_ad2022%20(2).aia) e importarlo a AppInventor para su uso.

