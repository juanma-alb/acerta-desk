# Requerimientos del Sistema — AcertaDesk (MVP)

## 1. Visión General y Escenario de Uso
**AcertaDesk** es una plataforma de mesa de ayuda (Help Desk) B2B con inteligencia artificial integrada. Permite a los clientes reportar incidentes, a los agentes gestionar y resolver tickets cumpliendo acuerdos de nivel de servicio (SLA), y a los administradores supervisar métricas operativas y el rendimiento de la IA.

Para los datos de demostración y evaluación de modelos, el entorno simula el soporte técnico de una plataforma SaaS B2B con categorías como *Soporte Técnico*, *Facturación y Suscripciones*, *Cuentas y Accesos* e *Integraciones y API*, a través de una `seed`.

---

## 2. Roles y Permisos
Toda verificación de permisos se ejecuta en el servidor en cada petición.

| Rol | Puede hacer | Tiene prohibido |
| :--- | :--- | :--- |
| **Cliente** | Registrarse, iniciar sesión, crear tickets, ver y comentar únicamente sus propios tickets, consultar su estado y reabrir un ticket resuelto dentro de los 7 días. | Ver tickets de otros clientes, cambiar prioridades o leer notas internas del equipo. |
| **Agente** | Ver tickets asignados y sin asignar, autoasignarse tickets, responder al cliente, crear notas internas (solo visibles para agentes y admins), cambiar estados y solicitar sugerencias de respuesta a la IA. | Gestionar usuarios o roles, modificar configuración de categorías/SLA o editar la base de conocimiento. |
| **Admin** | Todas las acciones de un Agente, más gestionar usuarios y roles, configurar categorías y tiempos de SLA, administrar artículos de la base de conocimiento y consultar métricas y costos de IA. | — |

---

## 3. Ciclo de Vida de un Ticket y Reglas de Negocio

Flujo de estados válidos:
`Nuevo` → `Asignado` → `En progreso` → `Esperando al cliente` → `Resuelto` → `Cerrado`

* **Asignación inicial:** Un ticket nace en estado `Nuevo`. Al asignarse a un agente pasa a `Asignado`, y cuando el agente comienza a trabajarlo o envía su primera respuesta pasa a `En progreso`.

* **Ida y vuelta con el cliente:** Cuando el agente solicita información adicional, el ticket pasa a `Esperando al cliente`. Si el cliente agrega un nuevo mensaje, el estado vuelve automáticamente a `En progreso`.

* **Reapertura y cierre definitivo:** Un ticket en estado `Resuelto` puede ser reabierto por el cliente dentro de los **7 días corridos** posteriores a su resolución. Pasado ese plazo, el sistema lo transiciona automáticamente a `Cerrado`.

* **Inmutabilidad al cierre:** Un ticket en estado `Cerrado` no admite nuevos comentarios ni cambios de estado.

* **Auditoría:** Cada creación, asignación, cambio de estado o prioridad registra un evento inmutable en `ticket_events`.

---

## 4. Historias de Usuario del MVP (Primeras 10)

### HU-01 — Registro e inicio de sesión
Como usuario (cliente o miembro del equipo), quiero registrarme e iniciar sesión con mi **email y contraseña**, para acceder a las funciones correspondientes a mi rol de forma segura.
* Dado que ingreso un email válido y una contraseña de al menos 8 caracteres, cuando envío el formulario de registro, entonces se crea mi cuenta con rol `Cliente` por defecto y contraseña hasheada.

* Dado que ingreso credenciales válidas en el login, cuando envío el formulario, entonces recibo una sesión activa mediante cookie **httpOnly** y accedo a mi bandeja.

* Dado que ingreso credenciales incorrectas, cuando  intento iniciar sesión, entonces veo un mensaje de error genérico **sin revelar si el email existe**.

### HU-02 — Crear ticket con clasificación automática por IA
Como cliente, quiero crear un ticket describiendo mi problema, para recibir ayuda del equipo de soporte.
* Dado que estoy logueado como `Cliente`, cuando completo título y descripción y envío el formulario, entonces el ticket se crea en estado `Nuevo` de forma inmediata y aparece en mi listado.

* Dado que dejo el título o la descripción vacíos, cuando intento enviar el formulario, entonces veo un error de validación y el ticket no se crea.

* Dado que el ticket se creó correctamente, cuando el worker en segundo plano procesa la cola de IA, entonces el ticket recibe una **categoría y urgencia** sugeridas (o queda sin categoría si la confianza del modelo es baja).

### HU-03 — Listar y consultar tickets propios (Aislamiento de datos)
Como cliente, quiero ver el listado y el detalle de mis tickets, para hacer seguimiento de mis consultas sin exponer mi información a terceros.
* Dado que estoy logueado como `Cliente`, cuando entro a "Mis tickets", entonces veo únicamente los tickets creados por mi usuario, paginados y ordenados por fecha.

* Dado que intento acceder por URL o API al ID de un ticket perteneciente a otro cliente, cuando realizo la petición, entonces el servidor responde con error de autorización (**403 Forbidden o 404 Not Found**).

### HU-04 — Bandeja operativa y asignación de tickets
Como agente, quiero visualizar los tickets sin asignar y los asignados a mí, para tomar casos y organizarme según prioridad y vencimiento de SLA.
* Dado que estoy logueado como `Agente`, cuando abro la bandeja de soporte, entonces puedo filtrar tickets por estado, prioridad y asignación.

* Dado que selecciono un ticket en estado `Nuevo`, cuando hago clic en "Asignarme", entonces el ticket queda vinculado a mi usuario, pasa a estado `Asignado` y se registra el evento en el historial.

### HU-05 — Responder tickets y registrar notas internas
Como agente, quiero responder al cliente y dejar notas internas en el ticket, para resolver la consulta y coordinar con otros agentes sin que el cliente vea comentarios internos.
* Dado que estoy en el detalle de un ticket abierto, cuando envío una respuesta pública, entonces el cliente la ve en la conversación y puede recibir una notificación en tiempo real.

* Dado que marco un mensaje como "Nota interna", cuando lo guardo, entonces solo usuarios con rol `Agente` o `Admin` pueden visualizarlo; nunca se devuelve en consultas del `Cliente`.

* Dado que el ticket está en `Esperando al cliente`, cuando el cliente envía una respuesta, entonces el estado cambia automáticamente a `En progreso`.

### HU-06 — Transiciones de estado y reapertura dentro de 7 días
Como usuario involucrado en un ticket, quiero actualizar su estado según el avance y poder reabrirlo si el problema persiste, para reflejar la situación real del caso.
* Dado que un ticket está en `Resuelto` y pasaron menos de 7 días, cuando el cliente selecciona "Reabrir ticket", entonces vuelve a `En progreso` y se registra la reapertura en `ticket_events`.

* Dado que un ticket está en estado `Cerrado`, cuando un usuario intenta agregar un comentario, entonces el sistema rechaza la operación.

### HU-07 — Respuesta sugerida por IA con Base de Conocimiento (RAG)
Como agente, quiero solicitar un borrador de respuesta basado en la base de conocimiento, para responder más rápido y con información verificada.
* Dado que abro un ticket, cuando hago clic en "Sugerir respuesta", entonces recibo un borrador en streaming junto con los títulos de los artículos utilizados como fuente.

* Dado que acepto o descarto la sugerencia, cuando realizo la acción, entonces el sistema **registra** la decisión en `ai_suggestions` para calcular la **tasa de aceptación**.
* Dado que el proveedor de IA no responde o se alcanza el tope diario de gasto, cuando pido una sugerencia, entonces veo un aviso claro y puedo escribir la respuesta manualmente sin bloqueos.

### HU-08 — Gestión de Base de Conocimiento (CRUD e indexación)
Como administrador, quiero crear, editar y publicar artículos de ayuda, para mantener actualizada la fuente de información que consulta la IA.
* Dado que soy `Admin`, cuando publico o edito un artículo, entonces el sistema lo divide en **fragmentos** y genera sus embeddings en `pgvector` en segundo plano.

* Dado que inicio sesión como `Cliente` o `Agente`, cuando intento crear o eliminar un artículo, entonces el servidor **deniega** la operación.

### HU-09 — Cálculo y alerta de SLA por prioridad
Como agente o administrador, quiero ver cuánto tiempo resta para el vencimiento de cada ticket según su prioridad, para atender primero los casos críticos.
* Dado que se crea un ticket con una categoría y prioridad definidas, cuando se guarda, entonces el sistema calcula su marca de tiempo `vence_sla` según la configuración de la categoría.

* Dado que la hora actual supera `vence_sla` y el ticket no está `Resuelto` ni `Cerrado`, cuando se lista en la bandeja, entonces muestra una alerta visual de SLA vencido.

### HU-10 — Panel de métricas operativas y de IA
Como administrador, quiero consultar **métricas clave** del equipo y del uso de IA, para evaluar tiempos de atención, volumen por categoría y costos.
* Dado que accedo al panel de métricas como `Admin`, cuando selecciono un rango de fechas, entonces visualizo tiempo promedio de primera respuesta, tiempo de resolución, tickets por categoría, tasa de aceptación de sugerencias de IA y costo diario estimado.

---

## 5. Requerimientos No Funcionales (RNF)

* **Seguridad:** Contraseñas hasheadas con  `bcrypt`; sesiones mediante cookies `httpOnly`, `secure` y `sameSite`; validación estricta de entradas con Zod; rate limiting en endpoints de autenticación e IA; prevención de prompt injection tratando el contenido de los tickets exclusivamente como datos.

* **Rendimiento:** Todos los listados deben ser paginados; la carga inicial de la bandeja del agente debe completarse en menos de 2 segundos bajo condiciones normales.

* **Accesibilidad:** Navegación completa por teclado, contraste adecuado y puntaje objetivo superior a 90 en Lighthouse.

* **Disponibilidad y tolerancia a fallos:** La aplicación principal debe seguir operando al 100% si el servicio de IA o el worker de colas no están disponibles.

* **Observabilidad:** Logs estructurados en JSON con identificador de correlación por petición y endpoint `/health` verificando conectividad con PostgreSQL y Redis.