# Reglas de Negocio


## Reglas de negocio - CelebracionEntity

| Entidad/asociación                        | Método  | Regla                                                                                     | Responsable               |
|-------------------------------------------|---------|-------------------------------------------------------------------------------------------|---------------------------|
| CelebracionEntity       | Create  | No se puede crear una celebración sin nombre                                            | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Create  | La fecha de la celebración no puede ser anterior a la fecha actual                      | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Update  | No se puede cambiar el organizador una vez creada la celebración                        | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Delete  | Al eliminar la celebración se deben eliminar/inactivar los mensajes de invitación       | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Update  | Una celebracion solo puede tener una lista de regalos asociada       | Luis Fernando Lopez Pardo   |
| UsuarioEntity<-CelebracionEntity (ManyToMany) | Create  | Un invitado no puede ser el mismo usuario que el organizador                            | Luis Fernando Lopez Pardo   |
| UsuarioEntity<-CelebracionEntity (ManyToMany)   | Update  | No se pueden duplicar invitados en una misma celebración                                | Luis Fernando Lopez Pardo   |
## Reglas de negocio - ListaRegalosEntity

| Entidad/asociación                        | Método  | Regla                                                                                     | Responsable               |
|-------------------------------------------|---------|-------------------------------------------------------------------------------------------|---------------------------|
| ListaRegalosEntity                        | Create  | No se puede crear una lista de regalos sin nombre                                         | Luis Fernando Lopez Pardo |
| ListaRegalosEntity                        | Create  | La fecha de la lista de regalos no puede ser anterior a la fecha actual                   | Luis Fernando Lopez Pardo |
| ListaRegalosEntity                        | Update  | No se puede cambiar el creador de la lista de regalos una vez creada                      | Luis Fernando Lopez Pardo |
| ListaRegalosEntity                        | Delete  | Al eliminar la lista de regalos se deben eliminar también los regalos asociados           | Luis Fernando Lopez Pardo |
| ListaRegalosEntity | Update | Una lista de regalos solo puede estar asociada a una única celebración                    | Luis Fernando Lopez Pardo |
| UsuarioEntity<-ListaRegalosEntity (ManyToMany) | Create | Un invitado no puede ser el mismo usuario que el creador de la lista                      | Luis Fernando Lopez Pardo |
| UsuarioEntity<-ListaRegalosEntity (ManyToMany) | Update | No se pueden duplicar invitados en una misma lista de regalos                             | Luis Fernando Lopez Pardo |

## Reglas de negocio - MensajeInvitacionEntity

| Entidad/asociación                          | Método  | Regla                                                                                     | Responsable               |
|---------------------------------------------|---------|-------------------------------------------------------------------------------------------|---------------------------|
| MensajeInvitacionEntity                     | Create  | No se puede crear un mensaje de invitación sin contenido                                  | Luis Fernando Lopez Pardo |
| MensajeInvitacionEntity                     | Create  | La fecha de envío del mensaje no puede ser posterior a la fecha actual                    | Luis Fernando Lopez Pardo |
| MensajeInvitacionEntity                     | Update  | No se puede modificar la fecha de envío de un mensaje ya enviado                          | Luis Fernando Lopez Pardo |
| MensajeInvitacionEntity                     | Delete  | No se puede eliminar un mensaje si la celebración aún está activa                         | Luis Fernando Lopez Pardo |
| MensajeInvitacionEntity - Celebracion (ManyToOne) | Create  | Todo mensaje de invitación debe estar asociado a una celebración válida                   | Luis Fernando Lopez Pardo |
| MensajeInvitacionEntity - Celebracion (ManyToOne) | Delete  | No se pueden dejar mensajes de invitación huérfanos al eliminar la celebración            | Luis Fernando Lopez Pardo |


## Reglas de negocio - OcasionEntity

| Entidad/asociación | Método | Regla | Responsable |
|---------------------|---------|-------|-------------|
| OcasionEntity | Create | No se puede crear una ocasión sin nombre | Daniel J Gomez |
| OcasionEntity | Update | No se puede actualizar el nombre de la ocasión a un valor vacío o nulo | Daniel J Gomez |
| OcasionEntity | Delete | No se puede eliminar una ocasión que esté asociada a una lista de regalos | Daniel J Gomez |


## Reglas de negocio - MonedaEntity

| Entidad/asociación | Método | Regla | Responsable |
|---------------------|---------|-------|-------------|
| MonedaEntity | Create | No se puede crear una moneda sin código ni símbolo | Daniel J Gomez |
| MonedaEntity | Update | No se pueden actualizar código ni símbolo de la moneda a valores vacíos o nulos | Daniel J Gomez |
| MonedaEntity | Delete | No se puede eliminar una moneda que esté asociada a una lista de regalos | Daniel J Gomez |


## Reglas de negocio - ComentarioEntity

| Entidad/asociación | Método | Regla | Responsable |
|---------------------|---------|-------|-------------|
| ComentarioEntity | Create | Un comentario no puede estar vacío y debe estar asociado a una tienda válida | Daniel J Gomez |
| ComentarioEntity | Update | No se puede actualizar un comentario con texto vacío o calificación inválida (fuera de rango) | Daniel J Gomez |
| ComentarioEntity | Delete | No se pueden eliminar comentarios que estén en uso en reportes de calificación | Daniel J Gomez |

## Reglas de negocio - UsuarioEntity

| Entidad/Asociación | Método  | Regla | Responsable |
|---------------------|---------|-------|-------------|
| **UsuarioEntity** | Create | No se puede crear un usuario con correo nulo o vacío. | Sara Sofía Castro |
| UsuarioEntity | Create | El correo debe ser único en el sistema. | Sara Sofía Castro |
| UsuarioEntity | Create | La fecha de nacimiento no puede ser futura. | Sara Sofía Castro |
| UsuarioEntity | Update | Solo se puede actualizar el correo, no el nombre ni la fecha de nacimiento. | Sara Sofía Castro |
| UsuarioEntity | Delete | No se puede eliminar un usuario con listas creadas activas. | Sara Sofía Castro |
| UsuarioEntity | Delete | No se puede eliminar un usuario con celebraciones organizadas pendientes. | Sara Sofía Castro |
| UsuarioEntity | Delete | Al eliminar un usuario se eliminan en cascada sus comentarios. | Sara Sofía Castro |
| **Usuario ↔ ListaRegalos (ManyToMany)** | Create | No se puede invitar al creador de la lista como invitado. | Sara Sofía Castro |
| Usuario ↔ ListaRegalos (ManyToMany) | Create | No se puede agregar un mismo usuario dos veces como invitado. | Sara Sofía Castro |
| Usuario ↔ ListaRegalos (ManyToMany) | Update | Se pueden reemplazar invitados, pero sin duplicados. | Sara Sofía Castro |
| Usuario ↔ ListaRegalos (ManyToMany) | Delete | Se puede remover un invitado de la lista si la relación existe. | Sara Sofía Castro |
| **Usuario ↔ Celebracion (ManyToMany)** | Create | No se puede invitar al organizador como invitado. | Sara Sofía Castro |
| Usuario ↔ Celebracion (ManyToMany) | Create | No se puede duplicar un usuario invitado en la misma celebración. | Sara Sofía Castro |
| Usuario ↔ Celebracion (ManyToMany) | Update | Se pueden actualizar invitados sin duplicados. | Sara Sofía Castro |
| Usuario ↔ Celebracion (ManyToMany) | Delete | Se puede remover un invitado, pero nunca al organizador. | Sara Sofía Castro |

## Reglas de negocio - FiltroRegaloEntity

| Entidad/Asociación | Método  | Regla | Responsable |
|---------------------|---------|-------|-------------|
| **FiltroRegaloEntity** | Create | El criterio y el valor no pueden ser nulos ni vacíos. | Sara Sofía Castro |
| FiltroRegaloEntity | Create | No se pueden duplicar filtros con el mismo criterio y valor en una misma lista de regalos. | Sara Sofía Castro |
| FiltroRegaloEntity | Update | Se puede modificar el valor, pero no dejarlo vacío. | Sara Sofía Castro |
| FiltroRegaloEntity | Update | No se puede actualizar un filtro si al hacerlo genera un criterio con el mismo valor que ya existe en la misma lista de regalos (evitar duplicados). | Sara Sofía Castro |
| FiltroRegaloEntity | Delete | Se puede eliminar un filtro si pertenece a una lista existente. | Sara Sofía Castro |

## Reglas de negocio - CatalogoTiendasEntity

| Entidad/Asociación | Método  | Regla | Responsable |
|---------------------|---------|-------|-------------|
| **CatalogoTiendasEntity** | Create | El nombre del catálogo debe ser único. | Sara Sofía Castro |
| CatalogoTiendasEntity | Create | La descripción no puede ser nula o vacía. | Sara Sofía Castro |
| CatalogoTiendasEntity | Update | El nombre no puede duplicar otro catálogo existente. | Sara Sofía Castro |
| CatalogoTiendasEntity | Update | No se puede dejar vacía la lista de tiendas si ya tenía elementos. | Sara Sofía Castro |
| CatalogoTiendasEntity | Delete | No se puede eliminar un catálogo si tiene tiendas asociadas. | Sara Sofía Castro |
| CatalogoTiendasEntity | Delete | Al eliminar una tienda, debe borrarse también de la lista del catálogo. | Sara Sofía Castro |


## Reglas de negocio - por definir

| Entidad/asociación                          | Método  | Regla                                                                                     | Responsable               |
|---------------------------------------------|---------|-------------------------------------------------------------------------------------------|---------------------------|
| LoanAssociation       | Create  | No se puede eliminar un autor si tiene al menos un libro     | [Nombre integrante]  |
| LoanAssociation       | Delete  | No se puede eliminar un autor si tiene al menos un libro     | [Nombre integrante]  |
| LoanAssociation       | Update  | No se puede eliminar un autor si tiene al menos un libro     | [Nombre integrante]  |
| LoanAssociation      | Create  | No se puede eliminar un autor si tiene al menos un libro     | [Nombre integrante]  |
| LoanAssociation          | Create  | No se puede crear un usuario sin correo electrónico válido   | [Nombre integrante] |
| LoanAssociation          | Update  | No se puede actualizar el rol de usuario a “admin” directamente | [Nombre integrante] |
| LoanAssociation     | Create  | No se puede crear un préstamo si el usuario tiene deudas     | [Nombre integrante] |

# Reglas de Negocio - Juan David Ruiz Wanumen

## EstadoCompraEntity

| Entidad/asociación | Método | Regla | Responsable |
|---|---|---|---|
| EstadoCompraEntity | CREATE | No se puede crear un estado de compra sin nombre | Juan David Ruiz Wanumen |
| EstadoCompraEntity | CREATE | No puede existir más de un estado de compra con el mismo nombre | Juan David Ruiz Wanumen |
| EstadoCompraEntity | CREATE | El estado "Pendiente" debe crearse automáticamente como estado por defecto | Juan David Ruiz Wanumen |
| EstadoCompraEntity | UPDATE | No se puede modificar el nombre de un estado de compra si está siendo utilizado por regalos | Juan David Ruiz Wanumen |
| EstadoCompraEntity | DELETE | No se puede eliminar un estado de compra si está asignado a algún regalo | Juan David Ruiz Wanumen |
| EstadoCompraEntity | DELETE | No se puede eliminar el estado de compra marcado como por defecto | Juan David Ruiz Wanumen |

## PrioridadRegaloEntity

| Entidad/asociación | Método | Regla | Responsable |
|---|---|---|---|
| PrioridadRegaloEntity | CREATE | El nivel de prioridad debe estar entre 1 y 10 (donde 1 es máxima prioridad) | Juan David Ruiz Wanumen |
| PrioridadRegaloEntity | CREATE | No puede existir más de una prioridad con el mismo nombre | Juan David Ruiz Wanumen |
| PrioridadRegaloEntity | CREATE | No puede existir más de una prioridad con el mismo nivel | Juan David Ruiz Wanumen |
| PrioridadRegaloEntity | CREATE | La prioridad "Esencial" debe crearse automáticamente como prioridad por defecto | Juan David Ruiz Wanumen |
| PrioridadRegaloEntity | UPDATE | No se puede modificar el nivel de una prioridad si está siendo utilizada por regalos | Juan David Ruiz Wanumen |
| PrioridadRegaloEntity | DELETE | No se puede eliminar una prioridad si está asignada a algún regalo | Juan David Ruiz Wanumen |
| PrioridadRegaloEntity | DELETE | No se puede eliminar la prioridad marcada como por defecto | Juan David Ruiz Wanumen |

## FotoEntity

| Entidad/asociación | Método | Regla | Responsable |
|---|---|---|---|
| FotoEntity | CREATE | La URL de la foto debe ser una dirección válida (http/https) | Juan David Ruiz Wanumen |
| FotoEntity | CREATE | El tamaño del archivo no puede exceder los 10MB | Juan David Ruiz Wanumen |
| FotoEntity | CREATE | Solo se permiten formatos de imagen: JPG, PNG, GIF, WEBP | Juan David Ruiz Wanumen |
| FotoEntity | CREATE | Una foto debe estar asociada a una y solo una entidad (Regalo, ListaRegalos, Tienda o Comentario) | Juan David Ruiz Wanumen |
| FotoEntity | UPDATE | No se puede cambiar la entidad asociada una vez creada la foto | Juan David Ruiz Wanumen |
| FotoEntity | DELETE | Al eliminar una foto se debe eliminar el archivo físico del servidor | Juan David Ruiz Wanumen |
| FotoEntity | UPDATE | Solo puede haber una foto marcada como principal por entidad asociada | Juan David Ruiz Wanumen |


