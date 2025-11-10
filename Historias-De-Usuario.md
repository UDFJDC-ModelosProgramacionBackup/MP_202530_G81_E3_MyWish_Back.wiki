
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

<html>
<body>
<!--StartFragment--><html><head></head><body><h2>HU01</h2>

Elemento | Descripción
-- | --
Ver perfil de usuario | Como usuario quiero ver y editar mi perfil con mi información personal para mantener mis datos actualizados.
Criterios de aceptación | - El usuario puede acceder a su perfil desde el menú principal.<br>- Se muestra la información personal registrada (nombre, correo, fecha de nacimiento, etc.).<br>- El usuario puede editar los campos de información personal.<br>- Los cambios se guardan correctamente y se muestra un mensaje de confirmación.<br>- El usuario puede cancelar sin aplicar cambios.
|Mockup| <img width="545" height="390" alt="image" src="https://github.com/SS14cq/FotosMyWish/blob/main/registroUsuariio.png" />|

<h2>HU02</h2>

Elemento | Descripción
-- | --
Eliminar regalo | Como usuario creador quiero eliminar un regalo de mi lista para remover artículos que ya no deseo.
Criterios de aceptación | - El usuario puede seleccionar un regalo y elegir la opción “Eliminar”.<br>- El sistema solicita confirmación antes de eliminar el regalo.<br>- Una vez eliminado, el regalo desaparece de la lista.<br>- Se muestra un mensaje confirmando la eliminación exitosa.<br>- No se permite eliminar regalos de listas compartidas por otros usuarios.
|Mockup| <img width="545" height="339" alt="image" src="https://github.com/SS14cq/FotosMyWish/blob/main/editarLista.png" />|

<h2>HU03</h2>

Elemento | Descripción
-- | --
Crear lista de regalos | Como usuario creador quiero crear una lista de regalos con foto, color, nombre, ocasión, moneda, fecha y descripción para organizar los regalos que deseo recibir.
Criterios de aceptación | - El usuario puede ingresar todos los campos requeridos: nombre, ocasión, fecha, descripción y moneda.<br>- Se puede subir una foto y elegir un color representativo.<br>- Todos los campos obligatorios deben completarse para crear la lista.<br>- Al guardar, la lista aparece en el panel principal del usuario.<br>- Se muestra un mensaje confirmando la creación exitosa.
|Mockup| <img width="545" height="390" alt="image" src="https://github.com/SS14cq/FotosMyWish/blob/main/crearLista.png" /> <img width="545" height="339" alt="image" src="https://github.com/SS14cq/FotosMyWish/blob/main/editarLista.png" />|

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h2>HU04</h2>

Elemento | Descripción
-- | --
Agregar regalo a lista | Como usuario creador quiero agregar regalos a mi lista con foto, descripción, link de compra, precio, prioridad, estado y tienda sugerida para especificar qué deseo recibir.
Criterios de aceptación | - El usuario puede agregar un regalo con descripción, precio y prioridad.<br>- Se puede subir una foto del regalo.<br>- El regalo aparece en la lista después de guardarlo.<br>- Se puede incluir un link de compra opcional.<br>- El estado inicial del regalo es "Disponible".
Mockup | <img width="545" height="390" alt="image" src="https://github.com/SS14cq/FotosMyWish/blob/main/crearLista.png" />

</body></html><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><html><head></head><body><h2>HU05</h2>

Elemento | Descripción
-- | --
Editar lista de regalos | Como usuario creador quiero editar la información de mi lista de regalos para mantenerla actualizada.
Criterios de aceptación | - El usuario puede modificar el nombre y descripción de la lista.<br>- Se pueden cambiar la fecha y la foto.<br>- Los cambios se guardan correctamente.<br>- Se muestra un mensaje de confirmación al guardar.<br>- El usuario puede cancelar sin guardar cambios.
Mockup | <img width="545" height="339" alt="image" src="https://github.com/SS14cq/FotosMyWish/blob/main/editarLista.png" />

</body></html><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><html><head></head><body><h2>HU06</h2>

Elemento | Descripción
-- | --
Eliminar lista de regalos | Como usuario creador quiero eliminar una lista de regalos para remover aquellas que ya no necesito.
Criterios de aceptación | - El usuario puede seleccionar una lista de regalos y eliminarla.<br>- El sistema elimina la lista de manera visible para el usuario.<br>- Se muestra un mensaje o señal que confirme la eliminación.
Mockup | <img width="545" height="339" alt="image" src="https://github.com/SS14cq/FotosMyWish/blob/main/editarLista.png" />

</body></html><!--EndFragment-->
</body>
</html>


## HU07

| **Elemento** | **Descripción** |
|---------------|-----------------|
| **Crear celebración** | Como usuario creador quiero crear una celebración con nombre, color, descripción, lugar, fecha y poder asociarla a una lista de regalos para organizar mi evento. |
| **Criterios de aceptación** | - El usuario puede registrar una celebración con los datos básicos.<br>- Se puede asociar la celebración a una lista de regalos existente.<br>- El sistema muestra la celebración creada en la interfaz. |
|Mockup| <img width="545" height="390" alt="image" src="https://github.com/user-attachments/assets/346281f8-b1c7-4b93-84cb-ceda1547b06a" /> <img width="545" height="339" alt="image" src="https://github.com/user-attachments/assets/d89d360d-3c48-47cc-a40f-0f2e3e17e59a" />|


## HU08

| **Elemento** | **Descripción** |
|---------------|-----------------|
| **Gestionar invitados** | Como usuario creador quiero agregar invitados a mi celebración mediante su correo para que reciban una notificación y puedan ver mi lista de regalos. |
| **Criterios de aceptación** | - El usuario puede agregar invitados ingresando su correo electrónico.<br>- Los invitados pueden visualizar la información de la celebración o la lista de regalos.<br>- El usuario puede revisar la lista de invitados agregados. |
|Mockup| <img width="545" height="339" alt="image" src="https://github.com/user-attachments/assets/31ae9d67-cdac-4c1e-9e5f-5cf6d9d63cd7" />|

## HU09

| **Elemento** | **Descripción** |
|---------------|-----------------|
| **Ver lista de regalos como invitado** | Como usuario invitado quiero visualizar la lista de regalos de una celebración para conocer qué puedo regalar. |
| **Criterios de aceptación** | - La lista muestra los regalos disponibles con su nombre, imagen y estado (disponible o ya reservado).<br>- El invitado puede navegar por la lista y consultar los detalles de cada regalo.<br>- El sistema debe mostrar la información de forma clara y ordenada. |
| Mockup | <img width="545" height="420" alt="image" src="https://github.com/user-attachments/assets/25bff662-e887-4588-99df-1796244310bd" /> |



## HU13

| **Elemento** | **Descripción** |
|---------------|----------------|
| **Agregar comentario a tienda** | Como usuario quiero agregar un comentario con texto, calificación en estrellas (1–5) y foto opcional sobre una tienda para compartir mi experiencia. |
| **Criterios de aceptación** | - El usuario puede escribir un comentario y elegir una calificación (1–5).<br>- Puede agregar una foto opcional.<br>- Al enviar el comentario, este se muestra en la lista de reseñas. |
| Mockup | <img width="545" height="904" alt="image" src="https://github.com/user-attachments/assets/6e709b56-1b6f-4c68-a8b8-0b65c2af468b" /> |




## HU14

| **Elemento** | **Descripción** |
|---------------|----------------|
| **Visualizar mis celebraciones y listas** | Como usuario creador quiero ver un dashboard con todas mis celebraciones y listas de regalos creadas para gestionarlas fácilmente. |
| **Criterios de aceptación** | - Se muestran las celebraciones creadas con su nombre y fecha.<br>- Se muestran las listas con el número de regalos.<br>- El usuario puede abrir una celebración o lista para ver sus detalles. |
| Mockup | <img width="900" height="1005" alt="image" src="https://github.com/user-attachments/assets/9613bdf4-be96-4f4c-ba1b-a716e6491910" /> |


## HU15

| **Elemento** | **Descripción** |
|---------------|----------------|
| **Marcar regalo como comprado** | Como usuario invitado quiero marcar un regalo como comprado de manera anónima para que otros invitados sepan que ya fue adquirido. |
| **Criterios de aceptación** | - El usuario puede seleccionar un regalo y marcarlo como comprado.<br>- El estado del regalo cambia a “Comprado”.<br>- Los demás invitados pueden ver el cambio. |
| Mockup | <img width="303" height="448" alt="image" src="https://github.com/user-attachments/assets/b3aae561-ab67-4c3a-81f8-0e1cf8d6904d" /> |
