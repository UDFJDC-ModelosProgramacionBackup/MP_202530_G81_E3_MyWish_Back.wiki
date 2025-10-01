# Reglas de Negocio

| Entidad/asociación | Método  | Regla                                                        | Responsable        |
|---------------------|---------|--------------------------------------------------------------|--------------------|
# Reglas de negocio - CelebracionEntity

| Entidad/asociación     | Método  | Regla                                                                                   | Responsable                 |
|-------------------------|---------|-----------------------------------------------------------------------------------------|-----------------------------|
| CelebracionEntity       | Create  | No se puede crear una celebración sin nombre                                            | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Create  | La fecha de la celebración no puede ser anterior a la fecha actual                      | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Create  | La cantidad de invitados debe ser mayor a 0                                             | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Update  | No se puede cambiar el organizador una vez creada la celebración                        | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Delete  | No se puede eliminar una celebración pasada                                             | Luis Fernando Lopez Pardo   |
| CelebracionEntity       | Delete  | Al eliminar la celebración se deben eliminar/inactivar los mensajes de invitación       | Luis Fernando Lopez Pardo   |
| Organizador (ManyToOne) | Create  | No se puede crear una celebración sin organizador                                       | Luis Fernando Lopez Pardo   |
| Invitados (ManyToMany)  | Create  | Un invitado no puede ser el mismo usuario que el organizador                            | Luis Fernando Lopez Pardo   |
| Invitados (ManyToMany)  | Update  | No se pueden duplicar invitados en una misma celebración                                | Luis Fernando Lopez Pardo   |
| ListaRegalos (OneToOne) | Create  | Cada celebración puede tener máximo una lista de regalos                                | Luis Fernando Lopez Pardo   |
| MensajesInvitacion (1:N)| Delete  | No se pueden dejar mensajes de invitación huérfanos al eliminar la celebración          | Luis Fernando Lopez Pardo   |

| ListaRegalosEntity       | Create  | No se puede eliminar un libro si está prestado               | Luis Fernando Lopez Pardo  |
| ListaRegalosEntity       | Delete  | No se puede eliminar un libro si está prestado               | Luis Fernando Lopez Pardo  |
| ListaRegalosEntity       | Update  | No se puede eliminar un libro si está prestado               | Luis Fernando Lopez Pardo  |
| MensajeInvitacionEntity       | Create  | No se puede eliminar un autor si tiene al menos un libro     | Luis Fernando Lopez Pardo  |
| MensajeInvitacionEntity       | Delete  | No se puede eliminar un autor si tiene al menos un libro     | Luis Fernando Lopez Pardo  |
| MensajeInvitacionEntity       | Update  | No se puede eliminar un autor si tiene al menos un libro     | Luis Fernando Lopez Pardo  |
| ListaRegalos-Usuario       | Create  | No se puede eliminar un autor si tiene al menos un libro     | Luis Fernando Lopez Pardo  |
| UserEntity          | Create  | No se puede crear un usuario sin correo electrónico válido   | [Nombre integrante] |
| UserEntity          | Update  | No se puede actualizar el rol de usuario a “admin” directamente | [Nombre integrante] |
| LoanAssociation     | Create  | No se puede crear un préstamo si el usuario tiene deudas     | [Nombre integrante] |
