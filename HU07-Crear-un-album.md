### HU07
| Identificador           | HU07                                                                     |
|-------------------------|---------------------------------------------------------------------------|
| Nombre                  | Crear un album|
| Descripción             | Como Coleccionista quiero agregar un album al listado para ampliar una coleccion |
| Criterios de aceptación | No se podrá crear un album si alguno de los campos solicitados esta vacío  |
|                         | No se pueden crear 2 albumes con el mismo nombre, estos se deberán validar antes de grabar el nuevo album, en caso de un duplicado se emitirá mensaje indicado el error y solicitando modificar|
|                         | El nombre no podrá tener menos de 3 caracteres |
|                         | Los campos no podrán tener mas de 300 caracteres |
|                         | Se deberá acceder desde el catalogo de albumes (botón: Crear) a una nueva ventana donde se solicitaran los campos nombre, descripcion, cover, release date, gender, record label y autor y se tendrá la opción de Guardar los datos en la base de datos de albumes o regresar a la pantalla anterior al cancelar la accion (catalogo de albumes) |
|                         | Una vez se pulse la opción Guardar, se regresara la pantalla catalogo de albumes donde se vera el listado de albumes hasta ahora creados |
| Mockups                 | ![wireframe crear album](https://user-images.githubusercontent.com/111446386/229391546-98b12748-268d-4c44-88a6-e20362337c5c.jpg)|
| Autor                   | @robertoamin                                                             |


### _Revisión_
| Criterio          | Comentario                                         | Realizado por           |
|-------------------|----------------------------------------------------|-------------------------|
| Completo          | Cubre totalmente la funcionalidad descrita de crear un album | @jesusdiazdiaz       |
| Consistente       | No presenta inconsistencias, se entiende el proposito el cual es crear un album en el sistema | @jesusdiazdiaz             |
| Negociable        | La historia es completamente necesaria para los objetivos del proyecto                           | @jesusdiazdiaz             |
| Valiosa           | La historia es sumamente valiosa, porque genera valor al usuario al permitir crear un album           | @jesusdiazdiaz            |
| Estimable         | Se puede tener una noción de tiempo para realizar esta historia                   | @jesusdiazdiaz             |
| Pequeña           | Es una HU simple y pequeña                         | @jesusdiazdiaz             |
| Comprobable       | Se puede comprobar haciendo una verificacion creando un album en dicha funcionalidad y revisarla en el listado     | @jesusdiazdiaz           |