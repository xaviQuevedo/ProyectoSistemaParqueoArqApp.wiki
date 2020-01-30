### Modelo de dominio puro ###
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Modelo%20de%20dominio.PNG?raw=true)

| Entidad| Relación| Entidad con la que se relaciona|Multiplicidad|
| ------------- | ------------- | ------------- |------------- |
| Gestor Parqueadero| Agregación| Parqueadero | 1-1 |


| Entidad| Relación| Entidad con la que se relaciona|Multiplicidad|
| ------------- | ------------- | ------------- |------------- |
| | | | |

En la entidad  **Gestor Parqueadero**  manejaremos información del encargado como : Nombre, Apellidos, Numero de cédula, Usuario y Contraseña. Es el encargado de actualizar información sobre el parqueadero por eso la relación de agregación dado que la entidad **Parqueadero** debe conocer quien lo gestiona y la multiplicidad se da de uno a uno por que un solo un gestor podrá manejar trabajar con la entidad **Parqueadero**

| Entidad| Relación| Entidad con la que se relaciona|Multiplicidad|
| ------------- | ------------- | ------------- |------------- |
|Servicios Adicionales| Agregación |Parqueadero | 1-0..*|

La entidad **Servicios Adicionales** manejaremos información como: Tipo de servicio, Descripción y Precio. La relación es agregación con **Parqueadero** dado que sera el que ofrezca dicho servicio/s adicionales la multiplicidad es de uno a 0 o mas dado que el un **Parqueadero** no podrá ofrecer ningún servicios adicional o varios servicios.

| Entidad| Relación| Entidad con la que se relaciona|Multiplicidad|
| ------------- | ------------- | ------------- |------------- |
|Espacios |Composición | Parqueadero | 1-1..*|

La entidad **Espacios** manejaremos como dimensiones del espacio, numero de espacios etc la cual posee una relación de agregación con **Parqueadero** lo que quiere decir que sin espacios no se da un **Parqueadero** y tiene una multiplicidad de uno a uno o mas, lo que significa que un **Parqueadero** debe poseer almenos un espacio para poder existir
### Modelo de dominio con patrones de diseño ###
Los patrones que hemos escogido para implementarlos en el proyecto son los siguientes
### Creacional
#### Patrón Abstract factory 
Se implemento para las formas de pago, dado que el cliente puede tener varias formas de pagar en el tiempo se puede agregar mas métodos de pago.
### Estructurales
#### Decorator 
Este patron permite agregar dinámicamente funcionalidades suplementarias a un objeto. Se lo implemento en la clase Servicios Adicionales para que facilite agregar otros servicios, es decir que con este patron se decora los objetos para darles más funcionalidad de la que tenían en un principio. Evitando de esta manera la necesidad de crear subclases a la clase principal para agregar funcionalidad.
### Comportamiento
#### State
Este patron se caracteriza por modificar su comportamiento dependiendo del estado interno en el que se encuentre. Su objetivo es desacoplar el estado de la clase a cual se le aplique. Se lo implemento en la clase Espacios de Estacionamiento debido a que esta va a estar cambiando su disponibilidad con frecuencia.

![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Modelo%20de%20dominio%20con%20patrones.PNG)

### Patrones utilizados:###
**Abstract Factory**
**Decarator**

