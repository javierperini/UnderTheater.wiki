Entrega 1 
==================

**Casos de uso nuevos**
---------
 
**Logueo/Registro**
--------------
El usuario ingresa a la aplicación por primera vez  y toca el botón de registrarse, entonces se le pide que llene un formulario con un nombre de usuario, email  y contraseña.  Si los datos ingresado son correcto, vuelve a la pagina principal registrado en la aplicación.
 Si el usuario ya tiene cuenta en la aplicación, toca el botón de logueo, ingresa su username y contraseña. Si los datos que agrego son correctos se lo direcciona a la pagina principal estando logueado
 
**Buscar obra**
----------------
El usuario ingresa a la aplicación  y  ingresa una búsqueda en el input de búsqueda y clickea el botón de buscar. Si el parámetro que uso para buscar tiene coincide con el titulo de alguna obra le devuelve uno o vario resultados posible, en caso contrario devuelve  un mensaje diciendo que no hay resultados para esa búsqueda.
En este punto si hay resultados  de búsqueda puede clickear y entrar a los detalles de alguna de las obras que les aparece en pantalla 

**Crear una obra**
----------------
Aclaración: Solo puede crear una obra un usuario registrado 
Un usuario logueado clickea en crear obra, entonces se pasa a la pagina de crear de obra.
 En este formulario se le pide completar con:
- Nombre de la obra
- Sinopsis
- Foto
- Teatro y sala
- Día de la función:
 Si es una sola fecha pone la fecha de estreno y las horas que se van a presentar.  Si es periódica pone los días del semana(lunes, martes, sábado, etc) , hora , fecha de inicio y fecha de fin
- Entradas: con nombre y precio (23 , 2x1, gratis)

Si todos los datos son incorrectos, vuelve de nuevo a la misma pagina para corregirlos.
En caso contrario  se crea la obra y se redirecciona al pagina de detalles de la obra 


**Diagrama de casos de uso**
----------------
![Casos de uso](https://github.com/javierperini/UnderTheater/blob/create_publication/logo/CasosDeUsohtml.png)

**Diagrama del feature mas importante**
----------------
![Crear obra](https://github.com/javierperini/UnderTheater/blob/create_publication/logo/CrearObra.png)

**Diagrama de modelo**
----------------
![Diagrama de modelo](https://github.com/javierperini/UnderTheater/blob/create_publication/logo/UmlObjectos.png)