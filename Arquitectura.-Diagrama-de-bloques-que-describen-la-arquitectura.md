![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagrama%20de%20arquitectura.png)

La arquitectura se eligió para la implementación podria ser mediante una plataforma híbrida (web y móvil) dado que el conductor puede consultar (Consultas a la base de datos) desde su dispositivo móvil los parqueaderos libres mas cercanos y la plataforma mostrarle la ruta a seguir hasta el parqueadero se utilizara el GPS del dispositivo de consulta y para mostrar el mapa se utilizara la libreria Openlayers API.

A continuación se describe las funciones de los actores de la plataforma según la arquitectura propuesta:
* Conductor
  * Consultar los parqueaderos disponibles
  * Consultar la liberación de espacios en un parqueadero que el seleccione.
* Conductor socio
  * Reservar espacio en un parqueadero
  * Recargar saldo de la tarjeta de socio
  * Consultar saldo de la tarjeta
  * Consultar tiempo disponible para un espacio del parqueadero según el saldo de la tarjeta
  * Pago de servicios con la tarjeta de socio
* Gestor parqueadero
  * Registrar información del parqueadero (espacios que dispone, ubicación etc)
  * Manejo de espacios (disponibilidad, precios, informacion de uso de espacios)
  * Asignar descuentos/promociones