
## Tabla de Historias de Usuario

| ID | Nombre | Resumen | Detalla | Revisa |
|---|---|---|---|---|
| HU01 | Ver perfil de usuario | Como usuario quiero ver y editar mi perfil con mi información personal para mantener mis datos actualizados | Sofia Castro | Juan Wanumen |
| HU02 | Eliminar regalo | Como usuario creador quiero eliminar un regalo de mi lista para remover artículos que ya no deseo | Sofia Castro | Luis Lopez |
| HU03 | Crear lista de regalos | Como usuario creador quiero crear una lista de regalos con foto, color, nombre, ocasión, moneda, fecha y descripción para organizar los regalos que deseo recibir | Sofia Castro | Santiago Guada |
| HU04 | Agregar regalo a lista | Como usuario creador quiero agregar regalos a mi lista con foto, descripción, link de compra, precio, prioridad, estado y tienda sugerida para especificar qué deseo recibir | Juan Wanumen | Sofia Castro |
| HU05 | Editar lista de regalos | Como usuario creador quiero editar la información de mi lista de regalos para mantenerla actualizada | Juan Wanumen | Daniel Juan |
| HU06 | Eliminar lista de regalos | Como usuario creador quiero eliminar una lista de regalos para remover aquellas que ya no necesito | Juan Wanumen | Luis Lopez |
| HU07 | Crear celebración | Como usuario creador quiero crear una celebración con nombre, color, descripción, lugar, fecha y asociarla a una lista de regalos para organizar mi evento | Luis Lopez | Sofia Castro |
| HU08 | Gestionar invitados | Como usuario creador quiero agregar invitados a mi celebración mediante su correo para que reciban una notificación y puedan ver mi lista de regalos | Luis Lopez | Santiago Guada |
| HU09 | Ver lista de regalos como invitado | Como usuario invitado quiero visualizar la lista de regalos de una celebración para conocer qué puedo regalar | Luis Lopez | Juan Wanumen |
| HU10 | Filtrar regalos por estado | Como usuario invitado quiero filtrar los regalos por estado (libre o comprado) para ver cuáles están disponibles | Santiago Guada | Daniel Juan |
| HU11 | Consultar tiendas asociadas | Como usuario quiero consultar el listado de tiendas asociadas con su información (nombre, ubicaciones, foto, descripción) para conocer dónde comprar los regalos | Santiago Guada | Juan Wanumen |
| HU12 | Ver comentarios de tiendas | Como usuario quiero ver los comentarios y calificaciones de las tiendas para conocer opiniones de otros usuarios antes de comprar | Santiago Guada |  Daniel Juan |
| HU13 | Agregar comentario a tienda | Como usuario quiero agregar un comentario con texto, calificación en estrellas (1-5) y foto opcional sobre una tienda para compartir mi experiencia | Daniel Juan | Santiago Guada |
| HU14 | Visualizar mis celebraciones y listas | Como usuario creador quiero ver un dashboard con todas mis celebraciones y listas de regalos creadas para gestionarlas fácilmente | Daniel Juan | Luis Lopez |
| HU15 | Marcar regalo como comprado | Como usuario invitado quiero marcar un regalo como comprado de manera anónima para que otros invitados sepan que ya fue adquirido |  Daniel Juan | Sofia Castro |
##
## Detalles de Historias de Usuario
## HU06

| **Elemento** | **Descripción** |
|---------------|-----------------|
| **Eliminar lista de regalos** | Como usuario creador quiero eliminar una lista de regalos para remover aquellas que ya no necesito. |
| **Criterios de aceptación** | - El usuario puede seleccionar una lista de regalos y eliminarla.<br>- El sistema elimina la lista de manera visible para el usuario.<br>- Se muestra un mensaje o señal que confirme la eliminación. |


## HU07

| **Elemento** | **Descripción** |
|---------------|-----------------|
| **Crear celebración** | Como usuario creador quiero crear una celebración con nombre, color, descripción, lugar, fecha y asociarla a una lista de regalos para organizar mi evento. |
| **Criterios de aceptación** | - El usuario puede registrar una celebración con los datos básicos.<br>- Se puede asociar la celebración a una lista de regalos existente.<br>- El sistema muestra la celebración creada en la interfaz. |


## HU08

| **Elemento** | **Descripción** |
|---------------|-----------------|
| **Gestionar invitados** | Como usuario creador quiero agregar invitados a mi celebración mediante su correo para que reciban una notificación y puedan ver mi lista de regalos. |
| **Criterios de aceptación** | - El usuario puede agregar invitados ingresando su correo electrónico.<br>- Los invitados pueden visualizar la información de la celebración o la lista de regalos.<br>- El usuario puede revisar la lista de invitados agregados. |


## HU13

| **Elemento** | **Descripción** |
|---------------|----------------|
| **Agregar comentario a tienda** | Como usuario quiero agregar un comentario con texto, calificación en estrellas (1–5) y foto opcional sobre una tienda para compartir mi experiencia. |
| **Criterios de aceptación** | - El sistema debe permitir al usuario escribir un comentario con un mínimo de 10 caracteres.<br>- Debe poder seleccionar una calificación entre 1 y 5 estrellas.<br>- La carga de una foto debe ser opcional y en formatos JPG o PNG.<br>- Al enviar el comentario, este debe mostrarse en la sección de reseñas de la tienda correspondiente.<br>- Solo los usuarios registrados pueden dejar comentarios. |


## HU14

| **Elemento** | **Descripción** |
|---------------|----------------|
| **Visualizar mis celebraciones y listas** | Como usuario creador quiero ver un dashboard con todas mis celebraciones y listas de regalos creadas para gestionarlas fácilmente. |
| **Criterios de aceptación** | - El sistema debe mostrar todas las celebraciones y listas creadas por el usuario en un panel unificado.<br>- Cada celebración debe incluir nombre, fecha, estado y número de regalos asociados.<br>- Cada lista debe mostrar la cantidad de artículos y su estado (activa o eliminada).<br>- El usuario debe poder acceder a los detalles de cada celebración o lista desde el panel.<br>- La interfaz debe actualizarse automáticamente al crear, editar o eliminar una lista o celebración. |


## HU15

| **Elemento** | **Descripción** |
|---------------|----------------|
| **Marcar regalo como comprado** | Como usuario invitado quiero marcar un regalo como comprado de manera anónima para que otros invitados sepan que ya fue adquirido. |
| **Criterios de aceptación** | - El usuario debe poder seleccionar un regalo y marcarlo como “comprado”.<br>- El sistema debe actualizar el estado del regalo para todos los usuarios, mostrándolo como no disponible.<br>- La acción debe ser anónima (sin mostrar el nombre del comprador).<br>- Si el usuario intenta volver a marcar el mismo regalo, el sistema debe impedirlo y mostrar un mensaje informativo.<br>- El cambio debe reflejarse inmediatamente en la lista de regalos asociada a la celebración. |
