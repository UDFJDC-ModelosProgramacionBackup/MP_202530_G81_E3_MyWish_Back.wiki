# Reglas de Negocio

| Entidad/asociación | Método  | Regla                                                        | Responsable        |
|---------------------|---------|--------------------------------------------------------------|--------------------|
| CelebracionEntity         | Create  | No se puede crear una celebracion sin un creador valido
ref              | Luis Fernando Lopez Pardo   |
| CelebracionEntity         | Delete  | No se puede crear un libro con un ISBN inválido              | Luis Fernando Lopez Pardo   |
| CelebracionEntity         | Update  | No se puede crear un libro con un ISBN inválido              | Luis Fernando Lopez Pardo   |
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
