# APK listo para instalar

# Repositorio
## README
## Tablero
## Labels y milestones
## Issues
## Wiki
## GitFlow

# historias de usuario implementadas
## HU002
| Identificador           | HU001                                                                     |
|-------------------------|---------------------------------------------------------------------------|
| Nombre                  | Crear vehículo|
| Descripción             | Como Usuario quiero agregar un Vehículo con las siguientes características: Marca, Placa, Modelo, Kilometraje de compra, Color, Cilindraje y tipo de combustible, para asignarle acciones de mantenimientos
| Criterios de aceptación | No se podrá crear un vehículo si alguno de los campos solicitados esta vacío  |
|                         | No se pueden crear 2 vehículos con la misma Placa o marca, estas se deberán validar antes de grabar el nuevo vehículo, en caso de un duplicado se emitirá mensaje indicado el error y solicitando modificar|
|                         | La placa no podrá tener menos de 3 caracteres |
|                         | Los campos no podrán tener mas de 300 caracteres |
|                         | Se deberá acceder desde la interfaz principal (botón: Crear Automóvil) a una nueva ventana donde se solicitaran los campos incluidos en la descripción de esta historia y se tendrá la opción de Guardar los datos en la base de datos de vehículos o regresar a la pantalla anterior (interfaz principal de Auto-perfecto) |
|                         | Una vez se pulse la opción Guardar, se regresara la pantalla principal donde se vera el listado de vehículos hasta ahora creados |
| Mockups                 | ![mock2-crear_editar_competidor](https://user-images.githubusercontent.com/111257395/186795840-a0b6ea9c-e47d-4b98-87fa-a7b6c71d12c2.png)|
| Autor                   | @robertoamin                                                             |


### _Revisión_
| Criterio          | Comentario                                         | Realizado por           |
|-------------------|----------------------------------------------------|-------------------------|
| Completo          | Cubre totalmente la funcionalidad descrita de crear un vehiculo | @cgiraldoz      |
| Consistente       | No presenta inconsistencias, se entiende el proposito el cual es crear un vehiculo en el sistema | @cgiraldoz            |
| Negociable        | La historia es completamente necesaria para los objetivos del proyecto                           | @cgiraldoz            |
| Valiosa           | La historia es sumamente valiosa, porque genera valor al usuario al permitir crear un vehiculo           | @cgiraldoz           |
| Estimable         | Se puede tener una noción de tiempo para realizar esta historia                   | @cgiraldoz            |
| Pequeña           | Es una HU simple y pequeña                         | @cgiraldoz            |
| Comprobable       | Se puede comprobar haciendo una verificacion creando un vehiculo en dicha funcionalidad                                 | @cgiraldoz            |

# Revisión del tutor
Criterio | Comentario | Realizado por | Solucionado |
-- | -- | -- | -- |
Completo | No es completo ya que no debe agregar vehículo de la misma marca| Sebastián Correa | No
| No es completo ya que no indica qué pasa cuando uno presiona el botón guardar, ¿a qué interfaz redirige?| Sebastián Correa | No
Consistente | No es consistente porque no valida si el vehículo con esa marca ya existe| Sebastián Correa | No
Negociable | No hasta que corrija comentarios | Sebastián Correa | No
Valiosa | Ok| Sebastián Correa | No
Estimable | No hasta corregir comentarios| Sebastián Correa | No
Pequeña | No hasta corregir comentarios| Sebastián Correa | No
Comprobable | No hasta corregir comentarios| Sebastián Correa | No

## Diseño arquitectónico
## Estrategia de pruebas
## Artefactos de prueba
### Inventario
### Script / Casos de prueba en Espresso
### Reportes de defectos
## Código de la app

# Retrospectiva