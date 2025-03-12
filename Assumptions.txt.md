# Uso de la aplicación

Existen 4 endpoints: Crear Usuario, Seguir a un usuario, tweetear y ver timeline.

Primero se deben crear usuarios.

1. No se pueden crear nombres de usuarios de más de 50 caracteres.
2. No se pueden crear usuarios con nombres vacíos.
3. No se puede crear un usuario con un nombre de un usuario que ya existe.

Siempre en la aplicación se usa el id de usuario, no el nombre.

Luego se debe seguir a usuarios que ya existen. Para eso, se deben pasar id de usuarios válidos, que estén en la respuesta de cuando se crea a un usuario.

1. No se puede seguir a un usuario que no existe.
2. No se puede seguir el usuario a si mismo.
3. No se puede seguir más de una vez al mismo usuario.
4. El usuario que se va a utilizar para seguir a alguien, debe existir.

Para tweetear, se debe enviar un id de usuario existente.

1. No se puede tweetear mensajes mayores a 280 caracteres.
2. No se puede tweetear mensajes vacíos.
3. El usuario a tweetear debe ser válido.

Al usar el endpoint de ver el timeline de un usuario, se mostrarán todos los tweets de los usuarios a los que sigue el usuario pasado por parámetro. Los tweets están ordenados por fecha de creación.

1. El usuario que quiere ver su timeline debe ser válido.
