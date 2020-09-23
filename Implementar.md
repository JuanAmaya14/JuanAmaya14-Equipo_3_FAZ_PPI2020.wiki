## Modelo Entidad Relación (MER)
![2](https://user-images.githubusercontent.com/66374583/93958786-e3bdcd80-fd1c-11ea-8912-94b589e4e731.png)

## Inventario de Servicios
<br/>
GET/ usuario -----> Muestra - Entrega todos los usuarios
<br/>
<p>
POST/ usuario-----> Añade un nuevo usuario
      <br/>
      Cod_U Se le asigna un codigo al registrarse
      <br/>
      Nombre -- Nombre del Usuario
<br/>
      Clave  -- Contraseña
<br/>     
      Correo -- Un correo
</p>
<p>
DELETE/ usuario / Cod_U ----> Elimina usuario por Codigo
</p>
<p>
POST/ Dispositivo-----> Añade un nuevo Dispositivo
      <br/>
      Cod_Dispositivo --  Codigo del Dispositivo
      <br/>
      Estado -- ON OFF Activado Desactivado
<br/>
      Notificacion  -- ON OFF Activado Desactivado Notificación del celular 
<br/>     
      Alarma -- ON OFF Activado Desactivado Alarma del celular 
<br/>
      Cod_U -- FK, una clave externa 
</p>

<p>
GET/ Dispositivo / Cod_U ----> Muestra los dispositivos registrados de un usuario
</p>

<p>
DELETE/ Dispositivo / Cod_Dispositivo ----> Elimina Dispositivo por Codigo
</p>

<p>
GET/ Registro de Terremotos / Cod_Dispositivos ----> Muestra el Registro de Terremotos de un Dispositivo
</p>

<p>
POST/ Registro de Terremoto ----> Añade un nuevo Registro
<br/>
Cod_Registro -- Codigo del Registro
<br/>
Fecha -- DD/MM/AA
<br/>
Hora -- Hora
<br/>
Duracion -- Duración del terremto
<br/>
Cod_Dispositivo -- Clave externa, del dispositivo que detectó un terremoto
</p>


