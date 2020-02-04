El modelo 4 vistas + 1 es un serie de diagramas UML en los cuales explica como va a funcionar el sistema de parqueadero en la cual las 4 vistas son **Logica**, **Despliegue**, **Procesos**, **Física** y la que suma 1 **Escenarios**
, la siguiente imagen refleja el modelo:
![](https://jarroba.com/wp-content/uploads/2012/03/Kruchten.png)

Para el proyecto **Sistema Parqueadero** vamos a utilizar los siguientes diagramas según la vista:
* **+1 Vista de Escenarios**
  * ##### Diagrama de Casos de Uso #####
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagrama%20casos%20de%20uso.png?raw=true)
* **Vista Logica**
  * ##### Diagrama de Clases #####
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/diagrama%20de%20clases.PNG)

### Identificación de Objetos ### 
| Tipo de objeto | Caso de Uso | Objetos |
| ------------- | ------------- | ------------- |
| Objeto Entidad  | Registro de Parqueadero | Parqueaderos, Espacios de Estacionamientos |
| Objeto Entidad  | Registro de servicios adicionales | Servicios Adicionales |
| Objeto Borde  | Registro de Parqueadero | btnregistrarParqueaderos, formulario registro Parqueadero, mensaje de registro|
| Objeto Borde  | Registro de servicios adicionales | btnregistrarServicios, formulario registro servicios, mensaje de registro|
  * ##### Diagramas de Secuencia #####
Diagrama de Secuencia de registrarse
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagramas%20de%20secuencia/Registrarse.PNG)

Diagrama de Secuencia de acceder ubicación
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagramas%20de%20secuencia/Acceder%20Ubicacion.png)

Diagrama de Secuencia de registro de Promociones/Descuentos
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagramas%20de%20secuencia/Registrar%20PyD.PNG)

Diagrama de Secuencia de registro de Servicios Adicionales
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagramas%20de%20secuencia/Registrar%20Servicios%20Adicionales.PNG)

Diagrama de Secuencia de registro de información de parqueaderos
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagramas%20de%20secuencia/Registrar%20informacion%20parqueaderos.PNG)

Diagrama de Secuencia de visualización de Información del espacio
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagramas%20de%20secuencia/Visualizar%20Informacion%20Espacio.PNG)

Diagrama de Secuencia de visualización de parqueaderos
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagramas%20de%20secuencia/Visualizar%20Parqueadero.PNG)

Diagrama de Secuencia de tiempo estimado disponibilidad espacio
![]()
Diagrama de Secuencia de tiempo estimado disponibilidad espacio
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagramas%20de%20secuencia/Visualizar%20Tiempo%20Disponibilidad%20Espacio.PNG)
Diagrama de Secuencia de tiempo estimado liberación de un espacio
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagramas%20de%20secuencia/Visualizar%20Tiempo%20Liberaci%C3%B3n%20Espacio.PNG)

Diagrama de Secuencia de 
![]()

* **Vista de Procesos**
  * ##### Diagrama de Actividad #####
En el diagrama de actividades es un flujo de trabajo que va seguir el sistema, identificando usuarios y las distintas actividades que dichos usuarios podrán realizar.
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagrama%20Actividades.png?raw=true)

* **Vista de Despliegue**
  * ##### Diagrama de Componentes #####
    ![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Diagrama%20de%20componentes.PNG)
  * ##### Diagrama de Paquetes #####
* **Vista Física**
  * ##### Diagrama de Despliegue #####
