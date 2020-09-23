## Modelo Entidad Relación (MER)
![2](https://user-images.githubusercontent.com/66374583/93958786-e3bdcd80-fd1c-11ea-8912-94b589e4e731.png)

## Inventario de Servicios

**GET/ usuario -----> Muestra - Entrega todos los usuarios**

**POST/ usuario-----> Añade un nuevo usuario**
      
       * Cod_U Se le asigna un codigo al registrarse
       * Nombre -- Nombre del Usuario
       * Clave  -- Contraseña   
       * Correo -- Un correo

**DELETE/ usuario / Cod_U ----> Elimina usuario por Codigo**

**POST/ Dispositivo-----> Añade un nuevo Dispositivo**
      
      * Cod_Dispositivo --  Codigo del Dispositivo    
      * Estado -- ON OFF Activado Desactivado
      * Notificacion  -- ON OFF Activado Desactivado Notificación del celular   
      * Alarma -- ON OFF Activado Desactivado Alarma del celular 
      * Cod_U -- FK, una clave externa 

**GET/ Dispositivo / Cod_U ----> Muestra los dispositivos registrados de un usuario**

**DELETE/ Dispositivo / Cod_Dispositivo ----> Elimina Dispositivo por Codigo**

**GET/ Registro de Terremotos / Cod_Dispositivos ----> Muestra el Registro de Terremotos de un Dispositivo**

**POST/ Registro de Terremoto ----> Añade un nuevo Registro**

  * Cod_Registro -- Codigo del Registro
  * Fecha -- DD/MM/AA
  * Hora -- Hora
  * Duracion -- Duración del terremto
  * Cod_Dispositivo -- Clave externa, del dispositivo que detectó un terremoto


