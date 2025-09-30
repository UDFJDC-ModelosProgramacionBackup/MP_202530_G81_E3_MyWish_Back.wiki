# Reglas de Negocio

| Entidad/asociación | Método  | Regla                                                        | Responsable        |
|---------------------|---------|--------------------------------------------------------------|--------------------|
| BookEntity          | Create  | No se puede crear un libro con un ISBN inválido              | Richard Feymand    |
| BookEntity          | Delete  | No se puede eliminar un libro si está prestado               | [Nombre integrante] |
| AuthorEntity        | Delete  | No se puede eliminar un autor si tiene al menos un libro     | [Nombre integrante] |
| UserEntity          | Create  | No se puede crear un usuario sin correo electrónico válido   | [Nombre integrante] |
| UserEntity          | Update  | No se puede actualizar el rol de usuario a “admin” directamente | [Nombre integrante] |
| LoanAssociation     | Create  | No se puede crear un préstamo si el usuario tiene deudas     | [Nombre integrante] |
