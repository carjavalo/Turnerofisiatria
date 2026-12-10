# Guía Completa del Sistema: Flujos, Roles y Funcionalidades (Código Real)

> **Propósito de este documento:** Explicar de forma clara cómo funciona realmente **Turnero HUV** según su código actual (rutas, middlewares, controladores, modelos y vistas), para entender qué hace hoy la aplicación y dónde extenderla al planear nuevas funcionalidades.
>
> *Nota: Los documentos previos en `documentation/` (`Acta_de_inicio_del_proyecto.md`, `Mapa_de_actores_y_funcionalidades.md`, etc.) corresponden a la etapa de planeación inicial y contienen diferencias respecto al código implementado (por ejemplo, el código actual ya incluye priorización configurable, canal no presencial, historial/auditoría automática y sistema de voz con Piper, mientras que algunas opciones del menú lateral siguen siendo placeholders).*

---

## 1. Mapa General de Roles y Pantallas

El sistema distingue **3 perfiles/actores** en la operación diaria:

| Actor | Requiere Login | Middleware / Rol | Punto de Entrada | Qué hace en el sistema |
| :--- | :---: | :--- | :--- | :--- |
| **Paciente / Usuario** | No | Público | `/turnos`, `/tv`, `/movil` | Solicita un turno en el atril/kiosco, obtiene ticket con QR, ve los llamados en el televisor y sigue su turno desde el celular. |
| **Asesor** | Sí | `auth` + `asesor.role` (`rol = 'Asesor'`) | `/login` → `/asesor/seleccionar-caja` → `/asesor/dashboard` | Selecciona una caja/módulo disponible, llama turnos (siguiente, específico o aplazado), marca atendidos/aplazados, repite audio y registra actividad en canal no presencial. |
| **Administrador** | Sí | `auth` + `admin.role` (`rol = 'Administrador'`) | `/login` (o `/admin`) → `/dashboard` | Configura cajas, servicios/subservicios, asignaciones asesor-servicio, usuarios y sesiones; supervisa turnos en vivo, ejecuta limpieza de emergencia, consulta gráficos/reportes, configura el TV/multimedia y el sistema de voz. |

> [!IMPORTANT]
> **Separación estricta de paneles:** En [routes/web.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/routes/web.php), las rutas de **Administrador** usan el middleware `admin.role` y las de **Asesor** usan `asesor.role`. Un usuario con rol `Administrador` **no** puede entrar a `/asesor/dashboard` (al intentarlo, [AsesorController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/AsesorController.php#L29-L31) lo redirige a `/dashboard`).

---

## 2. Flujo Principal de un Turno (End-to-End)

### Diagrama de flujo

```mermaid
flowchart TD
    A["Paciente llega al Atril (/turnos)"] --> B["Elige Servicio en /turnos/menu"]
    B --> C{"¿Tiene subservicios?"}
    C -- "Sí" --> D["Elige Subservicio"]
    C -- "No" --> E["Evalúa servicio seleccionado"]
    D --> E
    E --> F{"¿requiere_priorizacion = true?"}
    F -- "Sí" --> G["Elige prioridad: Normal (3) o Alta/Prioritaria (5)"]
    F -- "No" --> H["Asigna prioridad Normal (3) automática"]
    G --> I["Turno::crear() -> estado: pendiente"]
    H --> I
    I --> J["Muestra Ticket (/turnos/ticket/{id}) con código y QR (/movil?turno=id)"]

    J --> K["Asesor en /asesor/dashboard presiona Llamar Siguiente"]
    K --> L["Algoritmo balanceado de cola"]
    L --> M["Turno pasa a estado: llamado + registra caja_id, asesor_id, fecha_llamado"]
    M --> N["Notifica vía Pusher (TurneroBroadcaster) + TV polling (/api/turnos-llamados)"]
    N --> O["TV (/tv) muestra turno y reproduce voz (VoiceService)"]

    M --> P{"Resultado de atención"}
    P -- "Atendido" --> Q["estado: atendido + calcula duracion_atencion"]
    P -- "No se presentó / Aplazar" --> R["estado: aplazado + pasa a lista de Aplazados"]
    R --> S["Asesor puede volver a llamarlo desde Aplazados"]
    S --> M
```

---

### Paso a paso detallado del flujo

#### Fase 1: Solicitud del turno en el Kiosco / Atril (Paciente)
1. **Inicio (`/turnos`)**: Pantalla de bienvenida en [TurnoController::inicio](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/TurnoController.php#L14-L17).
2. **Menú de servicios (`/turnos/menu`)**:
   * Lista servicios activos de nivel `servicio` ordenados por `orden`.
   * Si el usuario selecciona uno que tiene `subservicios` activos, recarga `/turnos/menu?servicio_id={id}` mostrando los subservicios ([TurnoController::menu](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/TurnoController.php#L22-L59)).
3. **Selección y priorización (`POST /turnos/seleccionar`)**:
   * Si el servicio (o subservicio) tiene `requiere_priorizacion = true`, el backend responde indicando que el kiosco debe mostrar el selector de prioridad (Normal vs Prioritaria/Alta) y luego envía `POST /turnos/crear-con-prioridad`.
   * Si `requiere_priorizacion = false`, crea el turno inmediatamente con prioridad `3` (`Normal`).
4. **Numeración y formato**:
   * `Turno::siguienteNumero()` calcula el correlativo **del día actual por servicio** (`1, 2, 3...`, reiniciándose cada día), compartiendo numeración entre normales y prioritarios.
   * El código visible (`codigo_completo`) tiene el formato `{CODIGO_SERVICIO}-{NNN}`, por ejemplo `CIT-001` ([Turno.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Models/Turno.php#L135-L139)).
5. **Ticket y Código QR (`/turnos/ticket/{turno}`)**:
   * Imprime/muestra el comprobante con un código QR que apunta a la vista móvil `/movil?turno={id}`.

---

#### Fase 2: Operación del Asesor
1. **Login y sesión única**:
   * Al iniciar sesión en `/login` ([AuthController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/AuthController.php)), se controla la sesión en base de datos (`session_id`, `last_activity`, `last_ip`).
   * Las sesiones tienen control de expiración por inactividad de **15 minutos** (`UpdateUserActivity`, `CleanExpiredBoxes`, `User::tieneSessionActiva()`).
2. **Selección de Caja / Módulo (`/asesor/seleccionar-caja`)**:
   * El asesor solo puede trabajar si selecciona una `Caja` activa que no esté ocupada por otro asesor (o si la ocupó él mismo).
   * Una caja ocupada se libera automáticamente tras **15 minutos** de inactividad ([Caja.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Models/Caja.php#L73-L79)) o cuando el asesor cambia de caja / cierra sesión.
3. **Panel del Asesor (`/asesor/dashboard`)**:
   * Muestra únicamente los servicios que el Administrador le haya asignado en `user_servicio` (si tiene asignado un servicio padre, puede llamar de ese padre y de sus subservicios asignados que **no** tengan `ocultar_turno = true`).
   * **Regla de bloqueo:** El asesor **no puede llamar un nuevo turno** si ya tiene un turno del día en estado `llamado`, ni si está en **Canal No Presencial**.
4. **Algoritmo de llamado (`AsesorController::buscarTurnoConPesoProporcional`)**:
   * Separa los turnos `pendiente` del día en **Normales** (`prioridad < 4`, ej. `3`) y **Prioritarios** (`prioridad >= 4`, ej. `5`):
     * Si el primer turno prioritario tiene `numero <= primerNormal->numero`, sale el prioritario (respetando orden natural).
     * Si el prioritario llegó después (`numero > primerNormal->numero`), el sistema **adelanta un prioritario cada 5 turnos normales** llamados/atendidos desde el último prioritario ([AsesorController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/AsesorController.php#L480-L519)).
5. **Acciones sobre el turno en curso**:
   * **Marcar Atendido (`POST /asesor/marcar-atendido`)**: pasa el turno a `atendido`, guarda `fecha_atencion` y `duracion_atencion` en segundos (recibida del cronómetro del frontend o calculada desde `fecha_llamado`).
   * **Aplazar (`POST /asesor/aplazar-turno`)**: pasa a `aplazado`, limpia `fecha_llamado` y guarda la duración transcurrida. Luego el asesor puede verlo en la columna/modal de **Aplazados** (`GET /asesor/turnos-aplazados`) y volver a llamarlo.
   * **Llamar turno específico (`POST /asesor/llamar-turno-especifico`)** y **Volver a llamar (`POST /asesor/volver-llamar-turno`)**.
   * **Repetir audio en TV (`POST /api/repetir-audio-turno`)**.
6. **Canal No Presencial (`/asesor/iniciar-canal-no-presencial` y `finalizar-canal-no-presencial`)**:
   * Permite al asesor pausar la atención presencial indicando la actividad que va a realizar (ej. llamadas telefónicas, correos, gestión administrativa).
   * Cambia su `estado_asesor` a `no_disponible` mientras está activo y, al finalizar, guarda el registro con duración en minutos dentro de `canal_no_presencial_historial` ([CanalNoPresencialHistorial.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Models/CanalNoPresencialHistorial.php)).

---

#### Fase 3: Pantalla TV y Vista Móvil (Tiempo Real)
1. **Pantalla TV (`/tv`)**:
   * Muestra los últimos turnos llamados, el historial reciente, una marquesina/ticker configurable y un carrusel multimedia (imágenes y videos).
   * **Sincronización híbrida:**
     * Escucha eventos Pusher (`canal: turnero`, `evento: turno.llamado`) emitidos por [TurneroBroadcaster.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Broadcasting/TurneroBroadcaster.php).
     * Además ejecuta **polling HTTP** desde [resources/views/tv/display.blade.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/resources/views/tv/display.blade.php): cada **1 segundo** consulta `/api/turnos-llamados` y cada **5 segundos** `/api/tv-config` y `/api/multimedia`. Esto permite que la TV funcione incluso sin servidor Pusher activo.
   * **Audio de voz:** Solicita/reproduce clips MP3 concatenados (`turno.mp3` + letra + número + `dirigirse-caja-numero.mp3` + número de caja) ubicados en `public/audio/turnero/voice/` mediante [VoiceService.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Services/VoiceService.php).
2. **Vista Móvil (`/movil` o `/movil?turno={id}`)**:
   * El paciente escanea el QR del ticket y ve el estado actual de su turno (`pendiente`, `llamado`, `atendido`, `aplazado`), cuántos turnos faltan delante de él y un tiempo estimado (calculado a 3 minutos por turno en cola en [TvConfigController::calcularPosicionEnCola](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/TvConfigController.php#L125-L165)).

---

## 3. Funcionalidades del Administrador (Detalle por Módulo)

Todas estas secciones están protegidas por `auth` + `admin.role` y visibles en [sidebar.blade.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/resources/views/components/admin/sidebar.blade.php):

1. **Inicio (`/dashboard`) — [AdminController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/AdminController.php)**
   * Métricas en vivo: usuarios activos y su estado (`disponible`, `ocupado`, `descanso`, `no_disponible`), turnos por servicio, turnos por asesor y turnos en cola.
   * **Limpieza de sesiones**: cerrar sesión de un usuario específico, limpiar sesiones expiradas o limpiar todas las sesiones activas.
2. **Módulo / Cajas (`/cajas`) — [CajaController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/CajaController.php)**
   * CRUD de cajas/ventanillas (`nombre`, `numero_caja`, `ubicacion`, `estado` activa/inactiva).
3. **Servicios (`/servicios`) — [ServicioController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/ServicioController.php)**
   * CRUD de servicios principales (`nivel = servicio`) y subservicios (`nivel = subservicio`, ligados a `servicio_padre_id`).
   * Flags clave por servicio:
     * `ocultar_turno`: oculta/impide el llamado automático del servicio en el panel del asesor.
     * `requiere_priorizacion`: decide si el kiosco solicita elegir Normal/Prioritario al paciente.
     * `orden` y `codigo`: orden visual y prefijo del ticket (ej. `CIT`, `COP-CON`).
4. **Asignación de Servicios (`/asignacion-servicios`) — [AsignacionServicioController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/AsignacionServicioController.php)**
   * Asigna o desasigna uno o múltiples servicios/subservicios a cada usuario (tabla pivote `user_servicio`).
5. **Turnos (`/admin/turnos`) — [AdminController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/AdminController.php#L530-L624)**
   * Monitoreo de todos los turnos del día.
   * **Botón de Emergencia (`POST /admin/emergency-turnos`)**: permite borrar de la tabla operativa `turnos`:
     * `pending`: pendientes y aplazados de hoy.
     * `today`: todos los turnos de hoy.
     * `service`: todos los turnos de hoy de un servicio concreto.
     * **Importante:** la tabla `turno_historial` **nunca** se borra; queda intacta como respaldo histórico.
6. **Usuarios (`/admin/usuarios`) — [AdminController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/AdminController.php#L48-L248)**
   * CRUD completo de usuarios con rol `Administrador` o `Asesor` y vista de estadísticas individuales por asesor.
7. **Gráficos (`/graficos`) — [GraficosController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/GraficosController.php)**
   * Estadísticas **del día** (por servicio, estado, hora, rendimiento de asesores, tiempos de atención, prioridades).
   * Estadísticas **históricas** (consultando `turno_historial`: volumen por tiempo, horas pico, patrones por día de semana, eficiencia por servicio).
   * Estadísticas de **canales no presenciales** (tiempo por asesor y distribución de actividades).
8. **Reportes (`/reportes`) — [ReportesController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/ReportesController.php)**
   * Exportación filtrada por rango de fechas, asesores y/o servicios en **Excel (`.xlsx` via PhpSpreadsheet)** y **PDF (via DomPDF)**.
   * Exportación de **Dashboard Histórico en PDF**.
9. **Config TV (`/tv-config`) — [TvConfigController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/TvConfigController.php)**
   * Activa/desactiva y configura el texto y velocidad del ticker inferior del TV.
   * Sube, ordena, activa/desactiva y elimina imágenes/videos del carrusel multimedia (`storage/app/public`, servidos por symlink o por `/multimedia/serve/{encodedPath}`).
10. **Sistema de Voz (`/voice/admin`) — [VoiceController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/VoiceController.php)** *(accesible por ruta; no está enlazado en el sidebar)*
    * Verifica si existen los MP3 de frases, letras A–Z y números 1–100; permite probar audio y generar archivos faltantes usando Piper TTS si está instalado en `tools/piper`.
11. **Soporte (`/soporte`) — [SoporteController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/SoporteController.php)**
    * Formulario de reporte de errores o mejoras. **Actualmente solo guarda la solicitud en `storage/logs/laravel.log`** (no envía correos reales ni guarda en BD).

---

## 4. Elementos Incompletos o Placeholders Detectados en el Código

Tener esto claro te evita sorpresas al planear nuevos features:

1. **Botones sin ruta en el menú Admin ([sidebar.blade.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/resources/views/components/admin/sidebar.blade.php#L173-L195)):**
   * `Clientes`, `Preguntas` y `Horas` son botones `<button>` decorativos sin enlace ni controlador detrás.
2. **Soporte y Mail:**
   * [SoporteController.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Http/Controllers/SoporteController.php) importa `Mail`, pero solo usa `\Log::info(...)`. `.env` tiene `MAIL_MAILER=log`.
3. **Ruta `/atril` ([routes/web.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/routes/web.php#L288-L290)):**
   * Apunta a `view('atril.index')`, pero la carpeta `resources/views/atril/` no existe (la vista real del atril es `/turnos` -> `resources/views/turnos/`).
4. **Backup antiguo de vista asesor:**
   * Existe `resources/views/asesor/llamar-turnos.blade.php.backup` que no se usa.

---

## 5. Modelo de Datos y Auditoría Automática

Tablas de negocio principales:

* `users`: credenciales (`nombre_usuario`, `password`), `rol` (`Administrador`/`Asesor`), tracking de sesión (`session_id`, `session_start`, `last_activity`, `last_ip`), `estado_asesor` (`disponible`, `ocupado`, `descanso`, `no_disponible`) y estado temporal de canal no presencial.
* `servicios`: jerarquía padre-hijo (`nivel`, `servicio_padre_id`), `codigo`, `orden`, `estado`, `ocultar_turno`, `requiere_priorizacion`.
* `user_servicio`: relación muchos-a-muchos entre asesores y servicios que pueden atender.
* `cajas`: ventanillas (`numero_caja`, `nombre`, `estado`) y ocupación actual (`asesor_activo_id`, `session_id`, `fecha_asignacion`).
* `turnos`: cola operativa (`codigo`, `numero`, `servicio_id`, `caja_id`, `asesor_id`, `estado`, `prioridad`, `fecha_creacion`, `fecha_llamado`, `fecha_atencion`, `duracion_atencion`).
* `turno_historial`: **auditoría automática**. En [Turno.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/app/Models/Turno.php#L13-L36), los eventos Eloquent `created`, `updated` y `deleting` crean automáticamente un snapshot en `turno_historial` (`tipo_backup`: `creacion`, `actualizacion`, `eliminacion`).
* `canal_no_presencial_historial`: histórico de tiempos en actividades no presenciales por asesor.
* `tv_configs` y `multimedia`: configuración del televisor y lista de medios.

---

## 6. Recomendaciones para Agregar Nuevos Features

1. **Si creas nuevos módulos Admin:** añade la ruta dentro del grupo `['auth', 'admin.role', ...]` en [routes/web.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/routes/web.php#L75) y el enlace en [sidebar.blade.php](file:///c:/Users/jesalazar/Desktop/Projects%20HUV/Turnerofisiatria/resources/views/components/admin/sidebar.blade.php).
2. **Si modificas estados o campos de `Turno`:** recuerda que `Turno::boot()` escribe en `TurnoHistorial` en cada guardado; si agregas columnas o nuevos estados a `turnos`, evalúa si también debes migrar `turno_historial` y actualizar `TurnoHistorial::crearDesdeturno()`.
3. **Si agregas lógica compleja (ej. envío de correos, notificaciones, reglas de prioridad o integraciones HIS/HUV):** créala en clases dedicadas dentro de `app/Services/` (como `VoiceService`) en lugar de acumularla en `AdminController` o `AsesorController`.
4. **Si agregas APIs públicas consultadas por TV/Kiosco/Móvil:** colócalas dentro del grupo `Route::middleware(['no.session.api'])` para no generar filas innecesarias en la tabla `sessions` en cada polling.
