## Identificación de Requerimientos
Los requerimientos identificados se los asocio a módulos de desarrollo para un mejor comprensión de la perspectiva del producto a realizar, se utilizo para levantar los siguiente requerimientos del documento proporcionado por el profesor.

| Código | Descripción | Módulo |
| ------------- | ------------- | ------------- |
| RF001  | El sistema debe permitir visualizar la disponibilidad de los parqueaderos y sus espacios de estacionamiento. | Visualizador de espacios |
| RF002  | El sistema debe permitir mostrar los parqueaderos cercanos al conductor accediendo a su ubicación. | Visualizador de espacios |
| RF003  | El sistema debe mostrar un tiempo estimado de disponibilidad de los espacios en el parqueadero. | Visualizador de espacios |
| RF004  | El sistema debe mostrar un tiempo estimado en el que se podrían liberar espacios. | Visualizador de espacios |
| RF005  | El sistema deberá recolectar los datos que se produzcan por el uso de la misma. |  |
| RF006  | El sistema deberá permitir registrar la información relacionada con los parqueaderos (Dirección, latitud, longitud, número de espacios). | Gestión del parqueadero |
| RF007  | El sistema deberá permitir registrar otros servicios que se oferten en el parqueadero (tipo de servicio, costo). | Gestión del parqueadero |
| RF008  | El sistema deberá permitir a los parqueaderos el informar sobre la disponibilidad/no disponibilidad de sus espacios. | Gestión del parqueadero |
| RF009  | El sistema deberá permitir a los parqueaderos ver información sobre el uso de los espacios de parqueo (tiempo de uso del espacio, hora de llegada, hora de salida prevista, valor a cancelar) | Gestión del parqueadero |
| RF010  | El sistema deberá permitir a los parqueaderos aplicar descuentos o promociones como incentivos para atraer clientes. | Gestión del parqueadero |
| RF011  | El sistema deberá permitir a los parqueaderos ser quienes fijen el valor por el estacionamiento según las características que este posea (techo, aire libre) | Gestión del parqueadero |
| RF012  | El sistema deberá calcular el valor a pagar en base al tiempo del parqueo. | Gestión de cobros |
| RF013  | El sistema deberá contar con un mecanismo de tarjetas recargables para los socios. | Gestión de cobros |
| RF014  | El sistema deberá permitir a los socios (conductores) realizar reservas de los espacios de parqueo. | Gestión de cobros |
| RF015  | El sistema deberá permitir al socio realizar el pago del espacio y servicios adicionales con la tarjeta electrónica. | Gestión de cobros |
| RF016  | El sistema deberá permitir reportar el robo o pérdida de la tarjeta digital. | Gestión de cobros |
| RF017  | El sistema deberá controlar el estado de la tarjeta mediante el saldo que posea (saldo >= $0.25 = activo) | Gestión de cobros |
| RF018  | El sistema deberá permitir recargar el saldo de la tarjeta implementando “pasarelas de pagos” | Gestión de cobros |
| RF019  | El sistema deberá permitir al socio consultar el saldo de la tarjeta. | Gestión de cobros |
| RF020  | El sistema deberá notificar al socio el tiempo que dispone según su saldo cuando se use la tarjeta. | Gestión de cobros |
| RF021  | El sistema deberá registrar todas las acciones que se realicen con la tarjeta(recargas, cambios de estado…) | Gestión de cobros |

## Casos de uso

![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/casos%20de%20uso.PNG)

Los actores que interviienen  en el sistema se los obtuvo a partir de la descripción de documento de problema:
* En el cual nos habla que habrá un usuario que podrá consultar los parqueaderos disponibles.
* Un gestor del parqueadero que administrara el parqueadero.
* GPS para permitir sacar la ubicación del parqueadero y del cliente.
* El conductor socio el cual posee un tarjeta para pagar el tiempo utilizado un espacio del parqueadero y su respectiva tarjeta de socio.
* La pasarela de pago el cual permite al conductor socio recargar la tarjeta que adquiera.

## Especificación de Requerimientos
| Sistema Parqueaderos | Versión: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Visualizar parqueaderos disponibles y sus espacios de estacionamiento | Código: REU01 |
| **Descripción:**| Este caso de uso permite mostrar al conductor los parqueaderos que se encuentren disponibles y los espacios de estacionamiento que poseen | 
| **Actores:** | Conductor, Conductor socio |
| **Condiciones Previas:** |El conductor accede al sistema, Haber aceptado las condiciones de recolección de datos, Parqueaderos registrados|
| **Pos condiciones:** | El conductor puede ver  los parqueaderos y sus estacionamientos|


| Sistema Parqueaderos | Versión: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Mostrar tiempo estimado de disponibilidad de espacios. | Código: REU02 |
| **Descripción:**| Este caso de uso permite mostrar al conductor un tiempo estimado en donde los espacios de estacionamiento estarán disponibles con el fin de que ver si cuenta con el tiempo para llegar al lugar. | 
| **Actores:** | Conductor, Conductor socio |
| **Condiciones Previas:** |El conductor accede al sistema, Haber aceptado las condiciones de recolección de datos, Parqueaderos registrados|
| **Pos condiciones:** | El conductor podrá ver el tiempo de disponibilidad|

| Sistema Parqueaderos | Version: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Acceder a ubicación | Codigo: REU03 |
| **Descripción:**| Este caso de uso permite al sistema acceder a la ubicación del conductor a través del uso del GPS. | 
| **Actores:** | Conductor, Conductor socio, GPS |
| **Condiciones Previas:** |El conductor accede al sistema, Haber aceptado las condiciones de recolección de datos, Parqueaderos registrados, Tener activado el GPS|
| **Pos condiciones:** | El sistema obtenga los datos de ubicación|


| Sistema Parqueaderos | Versión: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Recopilar datos producidos. | Código: REU04 |
| **Descripción:**| Este caso de uso permite al sistema guardar todos los datos de consultas de los conductores. | 
| **Actores:** | Conductor, Conductor socio |
| **Condiciones Previas:** |El conductor accede al sistema, Haber aceptado las condiciones de recolección de datos, Parqueaderos registrados|
| **Pos condiciones:** | El conductor podrá ver el tiempo de disponibilidad|


| Sistema Parqueaderos | Versión: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Mostrar tiempo estimado de liberación de espacio. | Código: REU05 |
| **Descripción:**| Este caso de uso permite mostrar al conductor un tiempo estimado que podrá utilizar el espacio. | 
| **Actores:** | Conductor, Conductor socio |
| **Condiciones Previas:** |El conductor accede al sistema, Haber aceptado las condiciones de recolección de datos, Parqueaderos registrados|
| **Pos condiciones:** | El conductor podrá ver el tiempo de que puede ocupar el espacio. | 



| Sistema Parqueaderos | Versión: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Registrar información de parqueaderos. | Código: REU06 |
| **Descripción:**| Este caso de uso permite registrar información del parqueadero (Dirección, latitud, longitud, número de espacios, si es al aire libre o con techo).| 
| **Actores:** | Gestor Parqueadero|
| **Condiciones Previas:** |Un parqueadero que desee prestar sus servicios. |
| **Pos condiciones:** | El sistema guarde la información del parqueadero.|





| Sistema Parqueaderos | Versión: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Registrar servicios adicionales. | Código: REU07 |
| **Descripción:**| Este caso de uso permite registrar algún servicio adicional que ofrezca el parqueadero(tipo de servicio y costo). | 
| **Actores:** | Gestor Parqueadero |
| **Condiciones Previas:** |Parqueaderos registrados|
| **Pos condiciones:** | El registre la información de servicio/s adicionales que ofrezca un parqueadero. |

| Sistema Parqueaderos | Versión: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Informar disponibilidad/no disponibilidad de espacios. | Código: REU08 |
| **Descripción:**| Este caso de uso permite cambiar la disponibilidad de los espacios de los parqueaderos. | 
| **Actores:** | Gestor Parqueadero |
| **Condiciones Previas:** |Parqueaderos registrados|
| **Pos condiciones:** | El sistema cambiara el estado del parqueadero.|






| Sistema Parqueaderos | Versión: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Ver información del uso de espacios. | Código: REU09 |
| **Descripción:**| Este caso de uso permite mostrar al gestor del parqueadero información del espacio(Hora de llegada,Hora de salida,Valor a cancelar,tiempo de uso del espacio). | 
| **Actores:** | Conductor, Conductor socio |
| **Condiciones Previas:** |El conductor accede al sistema, Haber aceptado las condiciones de recolección de datos, Parqueaderos registrados|
| **Pos condiciones:** | El conductor podrá ver el tiempo de disponibilidad|



| Sistema Parqueaderos | Versión: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Aplicar descuentos o promociones. | Código: REU10 |
| **Descripción:**| Este caso de uso permite registrar descuentos o promociones de los parqueaderos apliquen para ganar clientela. | 
| **Actores:** | Gestor Parqueadero |
| **Condiciones Previas:** |Parqueaderos registrados|
| **Pos condiciones:** | El sistema registrar políticas para ganar clientela.|



| Sistema Parqueaderos | Versión: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Fijar precio de estacionamiento. | Código: REU11 |
| **Descripción:**| Este caso de uso permite asignar a cada espacio un costo(Si tiene techo o no, etc). | 
| **Actores:** | Gestor Parqueadero |
| **Condiciones Previas:** |Parqueaderos registrados|
| **Pos condiciones:** | El sistema guardara el precio del espacio del parqueadero.|


| Sistema Parqueaderos | Versión: 1.0 | Fecha:13/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Adquirir tarjeta digital  | Código: REU12 |
| **Descripción:**| Este caso de uso permite a un conductor usar un mecanismo para adquirir las tarjetas digitales. | 
| **Actores:** | Condutor, Conductor socio |
| **Condiciones Previas:** |Contar con tarjeta de débito o crédito|
| **Pos condiciones:** | El conductor puede usar la tarjeta digital.|


| Sistema Parqueaderos | Versión: 1.0 | Fecha:13/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Realizar reserva de espacio  | Código: REU13 |
| **Descripción:**| Este caso de uso permite al conductor realizar la reserva de un espacio de estacionamiento de los parqueaderos y este tendrá una duración de 10 min. | 
| **Actores:** | Conductor socio |
| **Condiciones Previas:** | Contar con la tarjeta digital |
| **Pos condiciones:** | La reserva se ha realizado.|


| Sistema Parqueaderos | Versión: 1.0 | Fecha:13/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Reportar robo o perdida de tarjeta | Código: REU14 |
| **Descripción:**| Este caso de uso permite al conductor socio reportar que su tarjeta ha sido robada o perdida para que esta sea bloqueada. | 
| **Actores:** | Conductor socio |
| **Condiciones Previas:** | Contar con la tarjeta digital |
| **Pos condiciones:** | La tarjeta pasa al estado de bloqueada.|


| Sistema Parqueaderos | Versión: 1.0 | Fecha:13/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Notificar tiempo disponible según el saldo de la tarjeta | Código: REU15 |
| **Descripción:**| Este caso de uso permite informar al conductor socio el tiempo que dispone dependiendo el saldo de su tarjeta digital cuando realice alguna acción (búsqueda, reserva y alquiler). | 
| **Actores:** | Conductor socio |
| **Condiciones Previas:** | Contar con la tarjeta digital |
| **Pos condiciones:** | El conductor socio es notificado.|


| Sistema Parqueaderos | Versión: 1.0 | Fecha:13/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Consultar saldo disponible | Código: REU16 |
| **Descripción:**| Este caso de uso permite informar al conductor el saldo restante con el que cuenta la tarjeta digital. | 
| **Actores:** | Conductor socio |
| **Condiciones Previas:** | Contar con la tarjeta digital |
| **Pos condiciones:** | El conductor puede ver su saldo.|


| Sistema Parqueaderos | Versión: 1.0 | Fecha:13/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Realizar recarga de saldo | Código: REU17 |
| **Descripción:**| Este caso de uso permite al conductor socio recargar el saldo de su tarjeta digital por medio de una pasarela de pagos. | 
| **Actores:** | Conductor socio, Pasarela de pagos |
| **Condiciones Previas:** | Contar con la tarjeta digital |
| **Pos condiciones:** | El conductor recarga su saldo.|


| Sistema Parqueaderos | Versión: 1.0 | Fecha:13/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Pagar con la tarjeta de socio | Código: REU18 |
| **Descripción:**| Este caso de uso permite al conductor socio pagar tanto el costo del estacionamiento como otros servicios adicionales que pueda tener el Parqueadero. | 
| **Actores:** | Conductor socio|
| **Condiciones Previas:** | Contar con la tarjeta digital, Tener saldo suficiente |
| **Pos condiciones:** | El conductor puede abandonar el parqueadero con su vehículo. |


| Sistema Parqueaderos | Versión: 1.0 | Fecha:13/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Calcular valor a pagar | Código: REU19 |
| **Descripción:**| Este caso de uso se encarga de calcular el precio a pagar tomando en cuenta el costo del espacio y el tiempo que permanezca el vehículo estacionado, adicionalmente tomando en cuenta los descuentos o promociones. | 
| **Actores:** | Conductor socio |
| **Condiciones Previas:** | Solicitud de pago |
| **Pos condiciones:** | El costo a pagar es mostrado. |


| Sistema Parqueaderos | Versión: 1.0 | Fecha:13/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Registrar acciones realizadas | Código: REU20 |
| **Descripción:**| Este caso de uso se encarga de registrar las acciones que se realicen con la tarjeta digital como (recargas, reservas, pagos | 
| **Actores:** | Conductor socio |
| **Condiciones Previas:** | Acciones realizadas |
| **Pos condiciones:** | Las acciones se registran. |