# **MASORI BANK**
Te traemos una aplicación para tu telefóno móvil que te permita acceder a tu cuenta bancaria y realizar diferentes operaciones como consultar su cuenta, buscar la ubicación de las diferentes oficinas y cajeros distribuidos por toda España o realizar trasferencias.

## **Uso del programa**
Antes de nada para poder realizar cualquier operación dentro de nuestra aplicación debes estar registrado en la misma, una vez hecho cuando quieras volver a entrar ya tendrás tu cuenta creada y podrás iniciar sesión sin problema.

Si le das a la opción de iniciar sesión cuando no hay ningún usuario registrado todavia:
![](https://github.com/aigora/twQ103-masori-bank/blob/master/images/Sin_usuarios%20(1).PNG)

A la hora de registrarte si pones como nombre de usuario uno que ya ha sido elegido antes te avisa:
![](https://github.com/aigora/twQ103-masori-bank/blob/master/images/Usuario_Registrado.PNG)

El programa te pide la contraseña hasta que cumpla los dos requisitos que hemos puesto (que tenga más de 8 caracteres y como minimo una mayúscula)
![](https://github.com/aigora/twQ103-masori-bank/blob/master/images/errorContrase%C3%B1a.PNG)

Si el usuario y clave introducidos son iguales a alguno del fichero el programa abrirá el menú, en este hay diferentes opciones:

![](https://github.com/aigora/twQ103-masori-bank/blob/master/images/Usuario_Correcto.PNG)

La primera es "Cuenta" en la que el cliente podrá ingresar dinero o bien consultar cuánto tiene, si añade este subirá y si realiza una transferencia disminuirá.

La segunda es "Buscar bancos y oficinas" en la que eligiendo la comunidad autónoma en la que se encuentra se le mostrará por pantalla una más oficinas y bancos de nuestra compañía cercanas al interesado.

La siguiente, "Realizar transferencia", consiste en poder realizar una transferencia menor o igual al saldo que se tenga a otra persona introduciendo los datos necesarios del receptor para poder llevar a cabo esta acción con éxito. Como ya mencionamos antes al realizar está función el saldo del usuarios disminuirá.

Por último tiene la opción de salir del programa.

En el caso de introducir una letra que no coincida con ninguna opción se notificará y se volverá a mostrar el menú para seleccionar otra diferente.


## **Ficheros**
Hemos creado un fichero llamado usuarios.txt, lo primero que lee es el nombre de usuario y despues de este la contraseña.
![](https://github.com/aigora/twQ103-masori-bank/blob/master/images/Usuarios%20(1).PNG)

## **Diagrama de flujo**
![](https://raw.githubusercontent.com/aigora/twQ103-masori-bank/master/DiagramaMasori.png)

