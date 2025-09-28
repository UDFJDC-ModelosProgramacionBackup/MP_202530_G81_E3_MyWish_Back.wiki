### Glosario de Términos

***Clases***

* _Usuario_: Representa a la persona que utiliza el sistema. Contiene datos personales como correo, nombre y fecha de nacimiento.

* _ListaRegalos_: Agrupa un conjunto de regalos, pensada para una ocasión específica. Incluye foto, color, nombre, ocasión, moneda, fecha y descripción.

* _Regalo_: Cada elemento que puede formar parte de una lista. Contiene foto, descripción, link de compra, precio estimado, prioridad, estado y tienda sugerida.

* _Celebración_: Evento especial relacionado al usuario, como cumpleaños o aniversarios. Incluye nombre, foto, color, descripción, lugar, cantidad de invitados y fecha.

* _Tienda_: Lugar físico o digital donde se pueden comprar regalos. Incluye link, nombre, ubicaciones, foto, descripción y comentarios.

* _Comentario_: Observaciones sobre tiendas, hechas por usuarios. Incluye texto, calificación y foto.

_**Asociaciones**_

* _Usuario crea ListaRegalos (0..*)_: Un usuario puede crear varias listas de regalos.

* _Usuario crea Celebración (0..*)_: Un usuario puede crear varias celebraciones.

* _ListaRegalos contiene Regalo (*)_: Cada lista puede tener múltiples regalos asociados.

* _ListaRegalos asociadas a Celebración (0..*):_ Una lista puede estar asociada a varias celebraciones (por ejemplo, regalos sugeridos para eventos especiales).

* _Regalo tiene Tienda (1)_: Cada regalo está vinculado a una tienda específica.

* _Tienda tiene Comentario (0..1)_: Una tienda puede tener cero o un comentario asociado.

* _Comentario escritoPor Usuario (1)_: Cada comentario es registrado por un usuario específico.

### Preguntas al Cliente

* ¿El modelo contempla que un regalo pueda estar en varias listas de diferentes usuarios o eventos, o cada regalo es único por lista?

* ¿Los comentarios sobre tiendas pueden ser múltiples por tienda y usuario, o sólo hay uno por tienda?

* ¿La asociación de "ListaRegalos" con "Celebración" se refiere únicamente a sugerencias de regalos para eventos, o hay una integración funcional (por ejemplo, envío automático de sugerencias)?

* ¿Qué rango de estados contempla el atributo "estado" de Regalo? ¿Ejemplo: comprado, pendiente, reservado?

* ¿La tienda siempre debe estar asociada a un regalo, o podrían existir tiendas independientes en el sistema?

* ¿El sistema debe contemplar usuarios con distintos roles (por ejemplo: invitado/creador) o será siempre el mismo tipo de usuario?

* ¿La calificación en los comentarios tiene un rango específico (por ejemplo: 1 a 5 estrellas)?

* ¿Se requiere registrar la historial de modificaciones dentro de las listas, regalos o celebraciones?

* ¿La ubicación de la tienda permite varias sedes/física y digital, o sólo un dato por tienda?

* ¿La fecha de nacimiento del usuario tiene alguna función especial (por ejemplo, activar sugerencias automáticas de regalos en cumpleaños)?
