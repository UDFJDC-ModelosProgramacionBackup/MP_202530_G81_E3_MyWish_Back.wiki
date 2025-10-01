# Reglas de Negocio


## Reglas de negocio - CelebracionEntity

| Entidad/asociación                        | Método  | Regla                                                                                     | Responsable               |
|-------------------------------------------|---------|-------------------------------------------------------------------------------------------|---------------------------|
| CelebracionEntity       | Create  | No se puede crear una celebración sin nombre                                            | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Create  | La fecha de la celebración no puede ser anterior a la fecha actual                      | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Update  | No se puede cambiar el organizador una vez creada la celebración                        | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Delete  | Al eliminar la celebración se deben eliminar/inactivar los mensajes de invitación       | Luis Fernando Lopez Pardo   |
| CelebracionEntity - MensajesInvitacion (OneToMany)| Delete  | No se pueden dejar mensajes de invitación huérfanos al eliminar la celebración          | Luis Fernando Lopez Pardo   |
| CelebracionEntity - ListaRegalos (OneToOne) | Create  | Cada celebración puede tener máximo una lista de regalos                                | Luis Fernando Lopez Pardo   |
| CelebracionEntity - Organizador (ManyToOne) | Create  | No se puede crear una celebración sin organizador                                       | Luis Fernando Lopez Pardo   |
| UsuarioEntity<-CelebracionEntity (ManyToMany) | Create  | Un invitado no puede ser el mismo usuario que el organizador                            | Luis Fernando Lopez Pardo   |
| UsuarioEntity<-CelebracionEntity (ManyToMany)   | Update  | No se pueden duplicar invitados en una misma celebración                                | Luis Fernando Lopez Pardo   |
## Reglas de negocio - ListaRegalosEntity

| Entidad/asociación                        | Método  | Regla                                                                                     | Responsable               |
|-------------------------------------------|---------|-------------------------------------------------------------------------------------------|---------------------------|
| ListaRegalosEntity                        | Create  | No se puede crear una lista de regalos sin nombre                                         | Luis Fernando Lopez Pardo |
| ListaRegalosEntity                        | Create  | La fecha de la lista de regalos no puede ser anterior a la fecha actual                   | Luis Fernando Lopez Pardo |
| ListaRegalosEntity                        | Update  | No se puede cambiar el creador de la lista de regalos una vez creada                      | Luis Fernando Lopez Pardo |
| ListaRegalosEntity                        | Delete  | Al eliminar la lista de regalos se deben eliminar también los regalos asociados           | Luis Fernando Lopez Pardo |
| ListaRegalosEntity - Regalos (OneToMany)  | Delete  | No se pueden dejar regalos huérfanos al eliminar la lista de regalos                      | Luis Fernando Lopez Pardo |
| ListaRegalosEntity - Celebracion (OneToOne)| Create | Una lista de regalos solo puede estar asociada a una única celebración                    | Luis Fernando Lopez Pardo |
| ListaRegalosEntity - Creador (ManyToOne)  | Create  | No se puede crear una lista de regalos sin un creador válido                              | Luis Fernando Lopez Pardo |
| ListaRegalosEntity - Foto (OneToOne)      | Create  | Cada lista de regalos puede tener máximo una foto asociada                                | Luis Fernando Lopez Pardo |
| ListaRegalosEntity - FiltrosRegalos (OneToMany) | Delete | No se pueden dejar filtros de regalo huérfanos al eliminar la lista                       | Luis Fernando Lopez Pardo |
| ListaRegalosEntity - Moneda (ManyToOne)   | Create  | La lista de regalos debe estar asociada a una moneda válida                               | Luis Fernando Lopez Pardo |
| ListaRegalosEntity - Ocasion (ManyToOne)  | Create  | La lista de regalos debe estar asociada a una ocasión válida                              | Luis Fernando Lopez Pardo |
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
| FiltroRegaloEntity ↔ ListaRegalosEntity (ManyToOne) | Create | No se puede crear un filtro si no está asociado a una lista de regalos existente. | Sara Sofía Castro |
| FiltroRegaloEntity ↔ ListaRegalosEntity (ManyToOne) | Create | No pueden existir filtros duplicados (mismo criterio y valor) dentro de una misma lista de regalos. | Sara Sofía Castro |
| FiltroRegaloEntity ↔ ListaRegalosEntity (ManyToOne) | Update | Un filtro puede cambiar su valor, pero no puede romper la unicidad dentro de la lista (criterio + valor). | Sara Sofía Castro |
| FiltroRegaloEntity ↔ ListaRegalosEntity (ManyToOne) | Delete | Al eliminar una lista de regalos, deben eliminarse en cascada todos sus filtros asociados. | Sara Sofía Castro |

## Reglas de negocio - CatalogoTiendasEntity

| Entidad/Asociación | Método  | Regla | Responsable |
|---------------------|---------|-------|-------------|
| **CatalogoTiendasEntity** | Create | El nombre del catálogo debe ser único. | Sara Sofía Castro |
| CatalogoTiendasEntity | Create | La descripción no puede ser nula o vacía. | Sara Sofía Castro |
| CatalogoTiendasEntity | Update | El nombre no puede duplicar otro catálogo existente. | Sara Sofía Castro |
| CatalogoTiendasEntity | Update | No se puede dejar vacía la lista de tiendas si ya tenía elementos. | Sara Sofía Castro |
| CatalogoTiendasEntity | Delete | No se puede eliminar un catálogo si tiene tiendas asociadas. | Sara Sofía Castro |
| CatalogoTiendasEntity | Delete | Al eliminar una tienda, debe borrarse también de la lista del catálogo. | Sara Sofía Castro |
| **CatalogoTiendas ↔ Tienda (OneToMany)** | Create | Una tienda no puede pertenecer a más de un catálogo. | Sara Sofía Castro |
| CatalogoTiendas ↔ Tienda (OneToMany) | Create | No se puede agregar una tienda duplicada dentro del mismo catálogo. | Sara Sofía Castro |
| CatalogoTiendas ↔ Tienda (OneToMany) | Update | Se pueden modificar tiendas, pero garantizando nombres únicos. | Sara Sofía Castro |
| CatalogoTiendas ↔ Tienda (OneToMany) | Delete | No se puede eliminar un catálogo si tiene tiendas asociadas. | Sara Sofía Castro |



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



