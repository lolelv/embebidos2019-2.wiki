Para el desarrollo de la app, se utiliza la herramienta intuitiva MIT App Inventor. 
El link para poder acceder a la misma, junto con sus respectivos tutoriales es:

**appinventor.mit.edu**

La aplicación tiene 3 pantallas durante todo su desarrollo:
* Screeningreso
* Screen1
* resutaldos

## Screeningreso
En esta pantalla se da la bienvenida al usuario. Se debe ingresar un usuario y contraseña dados por el administrador (ésta información se agrega directamente en la base de datos), ya que el usuario no tendrá la oportunidad de crear su propio usuario y/o contraseña debido a que la información que se maneja será exclusiva para el personal autorizado por la empresa de transporte.

En esta pantalla se realiza una conexión con el servidor para verificar que el usuario y contraseña ingresados son correctos, con el fin de proceder a la consulta. En caso de no ingresar la información correcta, enviará un mensaje de error indicando que debe intentarlo de nuevo.

![](https://user-images.githubusercontent.com/17512617/73891372-1e343200-4842-11ea-9a80-dddcdd875024.png)
![](https://user-images.githubusercontent.com/17512617/73891459-3efc8780-4842-11ea-820b-5e7f546dea69.png)
![](https://user-images.githubusercontent.com/17512617/73891459-3efc8780-4842-11ea-820b-5e7f546dea69.png)
![](https://user-images.githubusercontent.com/17512617/73891476-4885ef80-4842-11ea-81f5-16138e82f2e2.png)

## Screen1
En esta pantalla se muestra la imagen de la empresa de transporte. El usuario escogerá de la lista la ruta que quiere consultar. La lista de rutas se encuentra previamente definida en la base de datos. El usuario solo podrá escoger y no añadir alguna ruta.

Cuando el usuario selecciona la ruta, la aplicación se conecta con el servidor y recibe la información, el cual en este caso es el peso del bus entre cada estación del trayecto.

![](https://user-images.githubusercontent.com/17512617/73891532-710de980-4842-11ea-916f-89478fc5b04e.png)
![](https://user-images.githubusercontent.com/17512617/73891558-7d924200-4842-11ea-8657-bbbbb327b78c.png)
![](https://user-images.githubusercontent.com/17512617/73891585-93a00280-4842-11ea-9014-822b45e0b5e9.png)
![](https://user-images.githubusercontent.com/17512617/73891773-fa252080-4842-11ea-9e37-dc1ef8dd9db9.png)
![](https://user-images.githubusercontent.com/17512617/73895079-68221580-484c-11ea-8839-2a6ec6804f4d.png)

## resultados
En esta pantalla se muestran las estaciones en donde la ruta para. Entre cada una de las estaciones se ubica un slider que, dependiendo del valor recibido por el servidor, cambiará de color para mostrar al usuario el peso (y por lo tanto la ocupación) del bus entre las estaciones.

![](https://user-images.githubusercontent.com/17512617/73895130-84be4d80-484c-11ea-807d-2a9f5b0a2fde.png)

* * ¿Qué se espera interpretar con este resultado del slider?
Cuando el usuario (en este caso, el controlador de buses) visualiza la ocupación del bus entre las estaciones del trayecto, podrá decidir a cuáles estaciones es necesario enviar buses vacíos con el fin de mejorar el tiempo de espera de los pasajeros para subirse a su ruta. También con esta información se podría modificar las rutas existentes o planificar nuevas rutas dependiendo de la demanda promedio calculada entre las estaciones.

