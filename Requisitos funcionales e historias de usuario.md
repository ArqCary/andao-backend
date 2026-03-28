# Requisitos Funcionales e Historias de Usuario
## Andao — Plataforma de Transporte Público de Buses

---

## 1. Roles del Sistema

| Rol | Descripción |
|---|---|
| **Usuario anónimo** | Visitante sin autenticación. Puede buscar rutas y ver el trazado estático en el mapa. |
| **Pasajero** | Usuario autenticado. Puede ver buses en tiempo real, calificar viajes, reportar incidentes y guardar rutas favoritas. |
| **Conductor** | Usuario autenticado con rol de conductor. Comparte su ubicación GPS en tiempo real mientras opera un bus. |
| **Administrador** | Usuario con acceso al panel de gestión. Administra rutas, buses, empresas y modera incidentes. |

---

## 2. Requisitos Funcionales

### RF-01 — Autenticación y gestión de usuarios

- **RF-01.1** El sistema debe permitir el registro de nuevos usuarios (pasajeros) mediante correo electrónico y contraseña.
- **RF-01.2** El sistema debe permitir el inicio de sesión para pasajeros, conductores y administradores.
- **RF-01.3** El sistema debe diferenciar el acceso según el rol del usuario autenticado (pasajero, conductor, administrador).
- **RF-01.4** El sistema debe permitir el cierre de sesión desde cualquier pantalla.
- **RF-01.5** El sistema debe permitir la recuperación de contraseña mediante correo electrónico.
- **RF-01.6** Los usuarios anónimos podrán buscar rutas y ver el trazado estático de las mismas en el mapa, sin necesidad de autenticación.
- **RF-01.7** Para ver la ubicación de los buses en tiempo real, calificar viajes, reportar incidentes y guardar rutas favoritas, se requiere autenticación.
- **RF-01.8** Las cuentas de conductor y administrador solo pueden ser creadas desde el panel administrativo.

---

### RF-02 — Búsqueda de rutas (Todos los usuarios)

- **RF-02.1** El sistema debe ofrecer un buscador con dos campos: lugar de partida y destino.
- **RF-02.2** Al enviar la búsqueda, el sistema debe mostrar todas las rutas disponibles que conecten el origen con el destino indicado.
- **RF-02.3** Cada resultado debe mostrar: nombre del bus, número de ruta, empresa de transporte, foto miniatura del bus, calificación promedio y estado de incidentes activos.
- **RF-02.4** El usuario debe poder ordenar los resultados por tiempo estimado de viaje, calificación o cercanía al punto de partida.
- **RF-02.5** El usuario debe poder seleccionar una ruta para ver su detalle completo.

---

### RF-03 — Visualización de rutas en el mapa

- **RF-03.1** Cualquier usuario (autenticado o no) debe poder ver el trazado estático de una ruta sobre un mapa (línea del recorrido y paradas).
- **RF-03.2** Los usuarios autenticados (pasajeros) deben poder ver en tiempo real la posición del bus más cercano a su punto de partida, representado como un ícono animado sobre el mapa.
- **RF-03.3** El mapa debe mostrar el marcador de la ubicación actual del usuario.
- **RF-03.4** El sistema debe mostrar un panel con el tiempo estimado de llegada del bus más cercano al punto de partida del usuario.
- **RF-03.5** El sistema debe mostrar un timeline con los próximos buses en la misma ruta y su tiempo estimado de llegada (ej: "Siguiente bus: ~15 min", "Bus después: ~28 min").
- **RF-03.6** El mapa debe estar siempre en modo oscuro (dark map).

---

### RF-04 — Seguimiento GPS del conductor

- **RF-04.1** El conductor autenticado debe poder activar el modo conductor desde su sesión para comenzar a compartir su ubicación GPS en tiempo real.
- **RF-04.2** El sistema debe recibir y procesar la ubicación GPS del dispositivo del conductor de forma continua mientras el modo conductor esté activo.
- **RF-04.3** La ubicación del conductor debe asociarse automáticamente a la ruta y bus asignado a su cuenta.
- **RF-04.4** El conductor debe poder desactivar el modo conductor para dejar de compartir su ubicación.
- **RF-04.5** El sistema debe dejar de mostrar el bus en el mapa si el conductor desactiva el modo o pierde conexión por un tiempo determinado.

---

### RF-05 — Modo viaje activo (Pasajero autenticado)

- **RF-05.1** Una vez seleccionada una ruta, el pasajero debe poder activar el modo viaje con un botón "Estoy en el bus".
- **RF-05.2** Durante el modo viaje activo, el sistema debe mantener el mapa visible con el bus en seguimiento.
- **RF-05.3** Al finalizar o salir del modo viaje, el sistema debe invitar al usuario a calificar su experiencia.
- **RF-05.4** El pasajero puede reportar un incidente en cualquier momento mientras el modo viaje esté activo.

---

### RF-06 — Calificación de viajes (Pasajero autenticado)

- **RF-06.1** El pasajero autenticado debe poder calificar un viaje realizado con una puntuación de 1 a 5 estrellas.
- **RF-06.2** La calificación puede incluir un comentario opcional.
- **RF-06.3** La calificación debe estar asociada a la ruta y bus utilizados.
- **RF-06.4** El sistema debe calcular y mostrar el promedio de calificaciones por ruta.
- **RF-06.5** Cada usuario puede calificar un viaje una sola vez por sesión de viaje activo.

---

### RF-07 — Reporte de incidentes (Pasajero autenticado)

- **RF-07.1** El pasajero autenticado debe poder reportar un incidente desde la pantalla de detalle de ruta o durante el modo viaje activo.
- **RF-07.2** El sistema debe ofrecer los siguientes tipos de incidente: Accidente de tránsito, Trancón / congestión, Falla mecánica del bus, Bus lleno / sin cupo.
- **RF-07.3** El reporte debe incluir: tipo de incidente, descripción opcional, ruta afectada y opción de adjuntar una foto.
- **RF-07.4** El sistema debe asociar automáticamente la fecha, hora y ruta al reporte.
- **RF-07.5** Los incidentes reportados deben ser visibles para todos los usuarios autenticados que tengan esa ruta como favorita.
- **RF-07.6** Otros pasajeros deben poder confirmar un incidente reportado para aumentar su relevancia.
- **RF-07.7** El administrador debe poder marcar un incidente como resuelto.

---

### RF-08 — Rutas favoritas (Pasajero autenticado)

- **RF-08.1** El pasajero autenticado debe poder guardar una ruta como favorita desde los resultados de búsqueda o el detalle de ruta.
- **RF-08.2** El pasajero debe poder eliminar rutas de su lista de favoritas.
- **RF-08.3** El sistema debe mostrar en el Home del pasajero las rutas favoritas con su estado actual (sin novedad / con incidente activo).
- **RF-08.4** El pasajero debe recibir notificaciones o alertas en el Home cuando se reporte un incidente en alguna de sus rutas favoritas.

---

### RF-09 — Home del pasajero

- **RF-09.1** El Home debe mostrar el buscador "¿A dónde quieres ir hoy?" como elemento principal.
- **RF-09.2** El Home debe mostrar la sección de rutas favoritas del usuario autenticado con su estado actual.
- **RF-09.3** El Home debe mostrar un feed de incidentes recientes reportados en las rutas favoritas del usuario, con tipo de incidente, ruta afectada, hora y número de confirmaciones.
- **RF-09.4** Para usuarios anónimos, el Home debe mostrar el buscador y una sección de rutas destacadas o populares del sistema.

---

### RF-10 — Panel administrador: gestión de rutas

- **RF-10.1** El administrador debe poder crear, editar y desactivar rutas.
- **RF-10.2** Cada ruta debe tener: nombre, número de ruta, empresa de transporte, descripción y estado (activa / inactiva).
- **RF-10.3** El administrador debe poder trazar el recorrido de la ruta sobre un mapa, colocando puntos de parada en orden.
- **RF-10.4** El administrador debe poder editar o eliminar paradas del recorrido de una ruta.
- **RF-10.5** El sistema debe guardar y mostrar el trazado de la ruta como una línea sobre el mapa para todos los usuarios.

---

### RF-11 — Panel administrador: gestión de buses y conductores

- **RF-11.1** El administrador debe poder registrar buses con: nombre, placa, foto, ruta asignada y estado.
- **RF-11.2** El administrador debe poder editar o desactivar buses registrados.
- **RF-11.3** El administrador debe poder crear cuentas de conductor y asignar cada conductor a un bus y ruta específica.
- **RF-11.4** El administrador debe poder reasignar un conductor a una ruta diferente.

---

### RF-12 — Panel administrador: gestión de incidentes

- **RF-12.1** El administrador debe poder ver todos los incidentes reportados con filtros por ruta, tipo y fecha.
- **RF-12.2** El administrador debe poder marcar un incidente como resuelto.
- **RF-12.3** El administrador debe poder eliminar reportes de incidentes inapropiados o falsos.

---

### RF-13 — Panel administrador: home y métricas

- **RF-13.1** El Home del administrador debe mostrar métricas clave: total de rutas activas, total de buses registrados, incidentes reportados hoy y calificación promedio del sistema.
- **RF-13.2** El Home debe mostrar un gráfico de incidentes recientes por tipo en las últimas 24 horas.
- **RF-13.3** El Home debe mostrar un feed de los últimos incidentes reportados con opción de marcarlos como resueltos directamente.

---

## 3. Historias de Usuario

---

### Épica 1: Autenticación

---

**HU-01 — Registro de pasajero**

> Como visitante, quiero registrarme con mi correo y una contraseña, para acceder a funciones como ver buses en tiempo real, calificar viajes y guardar mis rutas favoritas.

**Criterios de aceptación:**
- El formulario solicita nombre, correo electrónico y contraseña.
- El sistema valida que el correo no esté previamente registrado.
- La contraseña debe cumplir requisitos mínimos de seguridad.
- Al completar el registro, el usuario queda autenticado automáticamente con rol de pasajero.

---

**HU-02 — Inicio de sesión**

> Como usuario registrado, quiero iniciar sesión con mis credenciales, para acceder a las funcionalidades que requieren autenticación.

**Criterios de aceptación:**
- El sistema valida correo y contraseña.
- Redirige al Home correspondiente según el rol (pasajero, conductor o administrador).
- Muestra mensaje de error si las credenciales son incorrectas.

---

**HU-03 — Cierre de sesión**

> Como usuario autenticado, quiero cerrar sesión, para proteger mi cuenta al terminar de usar la app.

**Criterios de aceptación:**
- La opción está disponible desde cualquier pantalla.
- Al cerrar sesión se redirige a la vista pública del Home.

---

**HU-04 — Recuperación de contraseña**

> Como usuario registrado, quiero recuperar mi contraseña si la olvido, para volver a acceder a mi cuenta.

**Criterios de aceptación:**
- El usuario ingresa su correo y recibe un enlace de recuperación.
- El enlace expira después de un tiempo determinado.
- El usuario puede establecer una nueva contraseña desde el enlace.

---

### Épica 2: Búsqueda y visualización de rutas

---

**HU-05 — Buscar rutas por origen y destino**

> Como visitante o pasajero autenticado, quiero ingresar mi lugar de partida y destino para que la app me muestre las rutas de bus disponibles que me conecten.

**Criterios de aceptación:**
- El buscador tiene dos campos: lugar de partida y destino.
- Al enviar, se muestra una lista de rutas que cubren ese trayecto.
- Cada resultado muestra nombre del bus, empresa, foto miniatura, calificación promedio y estado de incidentes.
- Es funcional sin necesidad de autenticación.

---

**HU-06 — Filtrar y ordenar resultados de rutas**

> Como visitante o pasajero autenticado, quiero ordenar los resultados de búsqueda por diferentes criterios, para encontrar más fácil la ruta que mejor me conviene.

**Criterios de aceptación:**
- Se puede ordenar por tiempo estimado de viaje, calificación promedio o cercanía al punto de partida.
- Los resultados se actualizan al cambiar el criterio de orden.

---

**HU-07 — Ver trazado estático de una ruta en el mapa**

> Como visitante o pasajero autenticado, quiero ver el recorrido de una ruta dibujado sobre el mapa, para entender por dónde pasa el bus antes de tomarlo.

**Criterios de aceptación:**
- Se muestra la línea del recorrido completo sobre el mapa en modo oscuro.
- Se muestran los puntos de parada sobre la ruta.
- Es visible sin necesidad de autenticación.

---

**HU-08 — Ver buses en tiempo real sobre el mapa**

> Como pasajero autenticado, quiero ver la posición en tiempo real del bus más cercano a mi punto de partida, para saber exactamente cuánto tiempo me falta para abordarlo.

**Criterios de aceptación:**
- El bus más cercano se muestra como un ícono animado moviéndose sobre el mapa.
- Se muestra el tiempo estimado de llegada al punto de partida del usuario.
- Requiere autenticación para visualizarse.
- Si el conductor desactiva el GPS, el ícono desaparece del mapa.

---

**HU-09 — Ver próximos buses en la ruta**

> Como pasajero autenticado, quiero ver el tiempo estimado de llegada de los buses que vienen después del más cercano, para planear mejor mi espera.

**Criterios de aceptación:**
- Se muestra un timeline con al menos dos buses siguientes y sus tiempos estimados de llegada.
- La información se actualiza en tiempo real.

---

### Épica 3: Modo viaje activo

---

**HU-10 — Activar modo viaje**

> Como pasajero autenticado, quiero indicar que ya abordé el bus, para que la app me acompañe durante el trayecto y me permita calificar o reportar al finalizar.

**Criterios de aceptación:**
- El botón "Estoy en el bus" está disponible en la pantalla de detalle de ruta.
- Al activarlo, el mapa permanece visible con el bus en seguimiento.
- Al salir del modo viaje, se muestra la pantalla de calificación.

---

**HU-11 — Finalizar viaje y ser invitado a calificar**

> Como pasajero autenticado, quiero que al terminar mi viaje la app me invite a calificarlo, para compartir mi experiencia fácilmente.

**Criterios de aceptación:**
- Al salir del modo viaje activo aparece automáticamente la pantalla de calificación.
- El usuario puede calificar o saltarse la calificación.

---

### Épica 4: Calificación de viajes

---

**HU-12 — Calificar un viaje**

> Como pasajero autenticado, quiero calificar el viaje que acabo de realizar con una puntuación de 1 a 5 estrellas, para ayudar a otros usuarios a elegir las mejores rutas.

**Criterios de aceptación:**
- La calificación es de 1 a 5 estrellas con un comentario opcional.
- La calificación queda asociada a la ruta y bus utilizados.
- El promedio de calificaciones de la ruta se actualiza automáticamente.
- Cada sesión de viaje activo solo permite una calificación.

---

**HU-13 — Ver calificación promedio de una ruta**

> Como visitante o pasajero autenticado, quiero ver la calificación promedio de una ruta, para tener una idea de la experiencia de otros usuarios antes de tomarla.

**Criterios de aceptación:**
- Se muestra el promedio en estrellas y el número total de calificaciones.
- Es visible en los resultados de búsqueda y en el detalle de la ruta.
- Es accesible sin autenticación.

---

### Épica 5: Reporte de incidentes

---

**HU-14 — Reportar un incidente en una ruta**

> Como pasajero autenticado, quiero reportar un incidente que afecte mi viaje, para alertar a otros usuarios y al sistema sobre la situación.

**Criterios de aceptación:**
- Se puede reportar desde el detalle de ruta o durante el modo viaje activo.
- Los tipos disponibles son: Accidente de tránsito, Trancón / congestión, Falla mecánica del bus, Bus lleno / sin cupo.
- El reporte incluye tipo, descripción opcional, foto opcional y ruta afectada.
- La fecha, hora y ruta se asocian automáticamente al reporte.

---

**HU-15 — Confirmar un incidente reportado**

> Como pasajero autenticado, quiero confirmar un incidente que otro usuario reportó, para aumentar su credibilidad y alertar mejor a la comunidad.

**Criterios de aceptación:**
- Cada incidente muestra un botón de confirmación y el número de usuarios que lo han confirmado.
- Un mismo usuario solo puede confirmar un incidente una vez.

---

**HU-16 — Ver incidentes activos en una ruta**

> Como visitante o pasajero autenticado, quiero ver los incidentes activos de una ruta antes de tomarla, para decidir si es conveniente usarla en ese momento.

**Criterios de aceptación:**
- Los incidentes activos se muestran en el detalle de la ruta con tipo, descripción, hora y número de confirmaciones.
- Son visibles sin necesidad de autenticación.

---

### Épica 6: Rutas favoritas y Home del pasajero

---

**HU-17 — Guardar una ruta como favorita**

> Como pasajero autenticado, quiero guardar mis rutas de uso frecuente como favoritas, para acceder rápidamente a ellas y ver su estado desde el Home.

**Criterios de aceptación:**
- Se puede guardar una ruta como favorita desde los resultados de búsqueda o el detalle de ruta.
- La ruta aparece en la sección de favoritas del Home con su estado actual.
- Se puede eliminar de favoritas en cualquier momento.

---

**HU-18 — Ver incidentes de mis rutas favoritas en el Home**

> Como pasajero autenticado, quiero ver en mi Home los incidentes recientes reportados en mis rutas favoritas, para estar informado antes de salir.

**Criterios de aceptación:**
- El Home muestra un feed con los incidentes de las rutas favoritas del usuario.
- Cada incidente muestra tipo, ruta afectada, hora y número de confirmaciones.
- El feed se ordena por relevancia (más confirmaciones) y recencia.

---

**HU-19 — Ver estado actual de mis rutas favoritas**

> Como pasajero autenticado, quiero ver de un vistazo si mis rutas favoritas tienen incidentes activos, para saber si debo buscar una alternativa antes de salir.

**Criterios de aceptación:**
- Las tarjetas de rutas favoritas muestran un badge de estado: "Sin novedad" (verde) o "Con incidente activo" (rojo).
- El badge se actualiza en tiempo real cuando se reporta o resuelve un incidente.

---

### Épica 7: Conductor

---

**HU-20 — Activar modo conductor y compartir ubicación GPS**

> Como conductor autenticado, quiero activar el modo conductor desde mi dispositivo, para que los pasajeros puedan ver la posición de mi bus en tiempo real.

**Criterios de aceptación:**
- El conductor puede activar y desactivar el modo conductor con un botón claro.
- Al activarlo, el sistema comienza a enviar la ubicación GPS del dispositivo asociada al bus y ruta asignados.
- Al desactivarlo, el bus deja de aparecer en el mapa para los pasajeros.

---

**HU-21 — Dejar de compartir ubicación al finalizar servicio**

> Como conductor autenticado, quiero desactivar el modo conductor al terminar mi jornada, para no compartir mi ubicación fuera del horario de servicio.

**Criterios de aceptación:**
- Al desactivar el modo conductor, el sistema deja de procesar y mostrar la ubicación del bus.
- Si la conexión se pierde por un tiempo prolongado, el sistema retira el bus del mapa automáticamente.

---

### Épica 8: Panel administrador

---

**HU-22 — Ver métricas generales del sistema**

> Como administrador, quiero ver en mi Home un resumen de las métricas clave del sistema, para tener una visión general del estado de la plataforma.

**Criterios de aceptación:**
- Se muestran: total de rutas activas, total de buses registrados, incidentes reportados hoy y calificación promedio del sistema.
- Se muestra un gráfico de incidentes por tipo en las últimas 24 horas.
- Se muestra un feed de los últimos incidentes con opción de marcarlos como resueltos.

---

**HU-23 — Crear y editar una ruta**

> Como administrador, quiero crear y editar rutas con toda su información, para mantener el catálogo de rutas actualizado.

**Criterios de aceptación:**
- El formulario incluye: nombre, número de ruta, empresa de transporte, descripción y estado (activa / inactiva).
- Se puede guardar y editar en cualquier momento.
- La ruta aparece disponible para búsqueda una vez activada.

---

**HU-24 — Trazar el recorrido de una ruta en el mapa**

> Como administrador, quiero trazar el recorrido de una ruta directamente sobre el mapa, para que los usuarios puedan ver por dónde pasa el bus.

**Criterios de aceptación:**
- El administrador puede colocar puntos de parada sobre el mapa en orden secuencial.
- El sistema dibuja automáticamente la línea del recorrido entre los puntos.
- Se pueden agregar, mover o eliminar paradas.
- El trazado guardado se muestra a todos los usuarios en el mapa de la ruta.

---

**HU-25 — Registrar y gestionar buses**

> Como administrador, quiero registrar los buses del sistema con su información y foto, para que los pasajeros puedan identificarlos fácilmente.

**Criterios de aceptación:**
- El formulario incluye: nombre del bus, placa, foto, ruta asignada y estado.
- Se puede editar o desactivar un bus registrado.
- La foto del bus se muestra en los resultados de búsqueda y en el detalle de ruta.

---

**HU-26 — Crear cuentas de conductor y asignarlas a un bus**

> Como administrador, quiero crear cuentas para los conductores y asignarlos a un bus y ruta específica, para que su GPS quede correctamente vinculado al servicio correspondiente.

**Criterios de aceptación:**
- El administrador crea la cuenta del conductor con nombre, correo y contraseña temporal.
- Asigna al conductor a un bus y ruta específica.
- El conductor puede ser reasignado a otra ruta en cualquier momento.

---

**HU-27 — Gestionar incidentes reportados**

> Como administrador, quiero revisar, resolver o eliminar los incidentes reportados por los usuarios, para mantener la información del sistema precisa y actualizada.

**Criterios de aceptación:**
- Se listan todos los incidentes con filtros por ruta, tipo y fecha.
- El administrador puede marcar un incidente como resuelto, lo que actualiza su estado en el feed de los pasajeros.
- El administrador puede eliminar reportes inapropiados o falsos.

---

## 4. Resumen de cobertura

| Código | Historia de Usuario | Rol principal |
|---|---|---|
| HU-01 | Registro de pasajero | Visitante |
| HU-02 | Inicio de sesión | Todos los roles |
| HU-03 | Cierre de sesión | Todos los roles |
| HU-04 | Recuperación de contraseña | Usuario registrado |
| HU-05 | Buscar rutas por origen y destino | Todos |
| HU-06 | Filtrar y ordenar resultados de rutas | Todos |
| HU-07 | Ver trazado estático de una ruta | Todos |
| HU-08 | Ver buses en tiempo real | Pasajero autenticado |
| HU-09 | Ver próximos buses en la ruta | Pasajero autenticado |
| HU-10 | Activar modo viaje | Pasajero autenticado |
| HU-11 | Finalizar viaje y calificar | Pasajero autenticado |
| HU-12 | Calificar un viaje | Pasajero autenticado |
| HU-13 | Ver calificación promedio de una ruta | Todos |
| HU-14 | Reportar un incidente | Pasajero autenticado |
| HU-15 | Confirmar un incidente reportado | Pasajero autenticado |
| HU-16 | Ver incidentes activos en una ruta | Todos |
| HU-17 | Guardar una ruta como favorita | Pasajero autenticado |
| HU-18 | Ver incidentes de rutas favoritas en el Home | Pasajero autenticado |
| HU-19 | Ver estado actual de rutas favoritas | Pasajero autenticado |
| HU-20 | Activar modo conductor y compartir GPS | Conductor |
| HU-21 | Desactivar modo conductor | Conductor |
| HU-22 | Ver métricas generales del sistema | Administrador |
| HU-23 | Crear y editar una ruta | Administrador |
| HU-24 | Trazar recorrido de una ruta en el mapa | Administrador |
| HU-25 | Registrar y gestionar buses | Administrador |
| HU-26 | Crear cuentas de conductor | Administrador |
| HU-27 | Gestionar incidentes reportados | Administrador |
