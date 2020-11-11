## Modelo Entidad Relación (MER)
![EW(6)](https://user-images.githubusercontent.com/66374583/98826218-71579880-2403-11eb-8c53-f2397aa25a1d.png)

## Inventario de Servicios


**POST/Usuario -----> Añade un nuevo usuario.**
      
   * Cod_U  -- Se le asigna un codigo al registrarse
   * Nombre -- Nombre del Usuario
   * Clave  -- Contraseña   
   * Correo -- Un correo

**PUT/Usuario/Cod_U ----> Actualiza un Usuario.**

**POST/Dispositivo -----> Añade un nuevo Dispositivo.**
      
   * Cod_Dispositivo --  Codigo del Dispositivo    
   * Estado -- Activado Desactivado
   * Notificacion  -- ON OFF Activado Desactivado Notificación del celular   
   * Alarma -- ON OFF Activado Desactivado Alarma del celular 
   * Cod_U -- FK, una clave externa, código del usuario que registró el Dispositivo

**GET/Dispositivo/Cod_U ----> Muestra los dispositivos registrados de un usuario.**

**PUT/Dispositivo/Cod_Dispositivos ----> Actualiza un dispositivo.**

**GET/Registro_de_Terremotos/Cod_Dispositivos ----> Muestra el Registro de Terremotos de un Dispositivo.**

**POST/Registro_de_Terremoto ----> Añade un nuevo Registro.**

  * Cod_Registro -- Codigo del Registro
  * Fecha -- DD/MM/AA
  * Hora -- Hora
  * Duracion -- Duración del terremto
  * Cod_Dispositivo -- Clave externa, del dispositivo que detectó un terremoto

**DELETE/Registro_de_Terremoto/Cod_Registro ----> Elimina un registro por Codigo.**
