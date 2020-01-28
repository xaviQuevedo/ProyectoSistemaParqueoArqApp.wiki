### Modelo de dominio puro ###
![](https://github.com/xaviQuevedo/ProyectoSistemaParqueoArqApp/blob/master/Diagramas/Modelo%20de%20dominio%20puro.png?raw=true)

| Entidad| Relacion| Entidad con la que se relaciona|Multiciplidad|
| ------------- | ------------- | ------------- |------------- |
| Gestor Parqueadero| Composición | Parqueadero | 1-1 |

:  En la entidad  **Gestor Parqueadero**  manejaremos información del encargado de actualizar información sobre el parqueadero por eso la relación de composición dado que la entidad **Parqueadero** debe conocer quien lo gestiona y la multiciplidad se da de uno a uno dado que solo un gestor podra manejar trabajar con la entidad **Parqueadero**  
### Modelo de dominio con patrones de diseño ###