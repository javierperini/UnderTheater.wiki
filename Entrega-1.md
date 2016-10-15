Entrega 1 
==================

**Casos de uso nuevos**
---------
 
**Logueo/Registro**
--------------
El usuario ingresa a la aplicación por primera vez  y toca el botón de registrarse, entonces se le pide que llene un formulario con un nombre de usuario, email  y contraseña.  Si los datos ingresados son correctos, vuelve a la página principal registrado en la aplicación.
 Si el usuario ya tiene cuenta en la aplicación, toca el botón de logueo, ingresa su username y contraseña. Si los datos que agrego son correctos se lo direcciona a la pagina principal estando logueado.
 
**Buscar obra**
----------------
El usuario ingresa un criterio de búsqueda (texto) que debe contener el título de alguna obra. Ej: si se ingresa "Papa" traerá las obras "Papá a la fuerza", "Un papanatas en New York".

En este punto si hay resultados de búsqueda puede clickear y entrar a los detalles de alguna de las obras que les aparece en pantalla 

**Crear una obra**
----------------
Aclaración: Solo puede crear una obra un usuario registrado 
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