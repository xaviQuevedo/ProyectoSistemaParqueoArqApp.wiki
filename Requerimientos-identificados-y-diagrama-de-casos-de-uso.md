## Identificación de Requerimientos
Los requerimientos identificados se los asocio a módulos de desarrollo para un mejor comprensión de la perspectiva del producto a realizar.

| Código | Descripción | Módulo |
| ------------- | ------------- | ------------- |
| RF001  | El sistema debe permitir visualizar la disponibilidad de los parqueaderos y sus espacios de estacionamiento. | Visualizador de espacios |
| RF002  | El sistema debe mostrar los espacios disponibles de los parqueaderos. | Visualizador de espacios |
| RF003  | El sistema debe mostrar un tiempo estimado de disponibilidad de los espacios en el parqueadero. | Visualizador de espacios |
| RF004  | El sistema debe mostrar un tiempo estimado en el que se podrían liberar espacios. | Visualizador de espacios |
| RF005  | El sistema deberá recolectar los datos que se produzcan por el uso de la misma. |  |
| RF006  | El sistema deberá permitir registrar la información relacionada con los parqueaderos (Dirección, latitud, longitud, número de espacios). | Gestión del parqueadero |
| RF007  | El sistema deberá permitir registrar otros servicios que se oferten en el parqueadero (tipo de servicio, costo). | Gestión del parqueadero |
| RF008  | El sistema deberá permitir a los parqueaderos el informar sobre la disponibilidad/no disponibilidad de sus espacios. | Gestión del parqueadero |
| RF009  | El sistema debe dar libertad a los parqueaderos de cambiar su disponibilidad (por obras u otros motivos ). | Gestión del parqueadero |
| RF010  | El sistema deberá permitir a los parqueaderos ver información sobre el uso de los espacios de parqueo (tiempo de uso del espacio, hora de llegada, hora de salida prevista, valor a cancelar) | Gestión del parqueadero |
| RF011  | El sistema deberá permitir a los parqueaderos aplicar temas de descuento o promociones como incentivos para atraer clientes. | Gestión del parqueadero |
| RF012  | El sistema deberá permitir a los parqueaderos ser quienes fijen el valor por el estacionamiento según las características que este posea (techo, aire libre) | Gestión del parqueadero |
| RF013  | El sistema deberá calcular el valor a pagar en base al tiempo del parqueo. | Gestión de cobros |
| RF014  | El sistema deberá contar con un mecanismo de tarjetas recargables para los socios. | Gestión de cobros |
| RF015  | El sistema deberá permitir a los socios (conductores) realizar reservas de los espacios de parqueo. | Gestión de cobros |
| RF016  | El sistema deberá permitir al socio realizar el pago con la tarjeta electrónica. | Gestión de cobros |
| RF017  | El sistema deberá permitir reportar el robo o pérdida de la tarjeta digital. | Gestión de cobros |
| RF018  | El sistema deberá controlar el estado de la tarjeta mediante el saldo que posea (saldo >= $0.25 = activo) | Gestión de cobros |
| RF019  | El sistema deberá permitir recargar el saldo de la tarjeta implementando “pasarelas de pagos” | Gestión de cobros |
| RF020  | El sistema deberá permitir al socio consultar el saldo de la tarjeta. | Gestión de cobros |
| RF021  | El sistema deberá notificar al socio el tiempo que dispone según su saldo cuando se use la tarjeta. | Gestión de cobros |
| RF022  | El sistema deberá registrar todas las acciones que se realicen con la tarjeta(recargas, cambios de estado…) | Gestión de cobros |
| RF023  | El sistema deberá permitir al socio pagar los servicios adicionales con la tarjeta digital. | Gestión de cobros |

## Casos de uso

![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/casos%20de%20uso.PNG)

## Especificación de Requerimientos
| Sistema Parqueaderos | Version: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Visualizar parqueaderos disponibles | Codigo: REU01 |
| **Descripción:**| Este caso de uso permite mostrar los parqueaderos que se encuentren disponibles al usuario| 
| **Actores:** | Conductor, Conductor socio |
| **Condiciones Previas:** |El conductor accede al sistema, Haber aceptado las condiciones de recolección de datos, Parqueaderos registrados|
| **Pos condiciones:** | El conductor puede ver  los parqueaderos|


| Sistema Parqueaderos | Version: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Visualizar espacios de estacionamiento disponibles | Codigo: REU02 |
| **Descripción:**| Este caso de uso permite mostrar los espacios de estacionamiento disponibles dentro de los parqueaderos| 
| **Actores:** | Conductor, Conductor socio |
| **Condiciones Previas:** |El conductor accede al sistema, Haber aceptado las condiciones de recolección de datos, Parqueaderos registrados|
| **Pos condiciones:** | El conductor puede ver los estacionamientos|


| Sistema Parqueaderos | Version: 1.0 | Fecha:12/12/19 |
| ------------- | ------------- | ------------- |
| **Nombre:**| Mostrar tiempo estimado de disponibilidad de espacios. | Codigo: REU03 |
| **Descripción:**| Este caso de uso permite mostrar al conductor un tiempo estimado en donde los espacios de estacionamiento estarán disponibles con el fin de que ver si cuenta con el tiempo para llegar al lugar. | 
| **Actores:** | Conductor, Conductor socio |
| **Condiciones Previas:** |El conductor accede al sistema, Haber aceptado las condiciones de recolección de datos, Parqueaderos registrados|
| **Pos condiciones:** | El conductor podrá ver el tiempo de disponibilidad|
