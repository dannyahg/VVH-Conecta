# Alcance y evolución

Este entregable es un prototipo parcial de interfaz; no es un sistema de producción. Los perfiles son simulados y no protegen datos. El logotipo institucional proporcionado por el usuario se incluye localmente; el plano es provisional. Las cuatro especialidades se contrastaron con https://liceovvh.cl/.

## Implementado

Navegación adaptable, perfiles seleccionables, panel, documentos con historial y observaciones, cola de impresión, horarios arrastrables con detección de colisiones de profesor/curso/sala, calendario mensual, mapa esquemático interactivo, alertas con estados, reservas sin duplicados por bloque, avisos con confirmación, catálogo de biblioteca, notificaciones, búsqueda de documentos, tema oscuro y persistencia local. El service worker solo almacena recursos estáticos de la interfaz.

## Limitaciones

La búsqueda solo cubre documentos; el dashboard no ofrece personalización; el calendario muestra diciembre de 2026; los roles no implementan una matriz completa; no hay editor enriquecido, adjuntos, impresión/PDF integrados, disponibilidad docente, generación automática ni verificación de carga o laboratorios en horarios. La opción de distribución conserva el horario actual. No hay mensajería, foros, expedientes de convivencia, permisos de estudiantes, soporte, analítica, mantenedores completos, exportación o portal de profesor jefe. Las confirmaciones de lectura se guardan por perfil, no por persona. El estado de biblioteca es global y no registra usuario ni vencimiento. El mapa es una cuadrícula, no un plano arquitectónico SVG. El manifiesto no incluye iconos, por lo que la instalación PWA puede no estar disponible en todos los navegadores.

## Arquitectura futura

Separar presentación, servicios, dominio y persistencia. Laravel/PHP 8.3 con API REST, MySQL, almacenamiento privado y autorización por recurso; trabajos en cola y eventos para notificaciones. Entidades iniciales: Usuario, Rol, Curso, Documento, Versión, Comentario, Evento, Clase, Espacio, Reserva, Alerta, Aviso, Libro y Préstamo. Asociaciones: documentos pertenecen a autores y cursos; versiones y comentarios pertenecen a documentos; clases relacionan profesor, curso y espacio; reservas relacionan espacio, usuario y bloque. Aprobaciones deben bloquear versiones y cualquier cambio crear una nueva revisión.

Para producción: autenticación y recuperación seguras, MFA, autorización en servidor, CSRF, prevención de XSS, validación de archivos, cifrado, copias de seguridad, retención, auditoría y registro de accesos a información sensible. Validar legislación chilena y protocolos institucionales antes de usar datos reales. No guardar expedientes confidenciales en caché offline. Evaluar ONLYOFFICE para edición de documentos y OR-Tools CP-SAT para optimización de horarios.

## Viabilidad y roadmap

| Área | Complejidad | Dependencias e infraestructura | Estrategia y costos potenciales |
|---|---|---|---|
| Usuarios y permisos | Alta | Laravel, base de datos, correo, MFA | Implementar autorización por recurso; costos de correo y hosting. |
| Documentos e impresión | Alta | Almacenamiento privado, motor documental, colas | Versionado y auditoría; evaluar licencias y alojamiento de ONLYOFFICE. |
| Horarios | Alta | Motor de restricciones, datos validados | Construir reglas e integrar OR-Tools; costo de cómputo y operación. |
| Calendario y comunicaciones | Media | Colas, correo, integraciones opcionales | Audiencias y trazabilidad; costos de correo y proveedores externos. |
| Inspectoría y mapa | Media | Plano autorizado, eventos en tiempo real | Sustituir plano, definir protocolos; costo de infraestructura de eventos. |
| Convivencia | Alta | Cifrado, controles estrictos y auditoría | Diseñar con responsables institucionales; almacenamiento y soporte especializado. |
| Reservas y biblioteca | Media | Base de datos transaccional | Evitar colisiones en servidor; costo de alojamiento. |
| Soporte, analítica y administración | Media | Inventario, reportes, observabilidad | Implementar por etapas; costo de operación y respaldo. |

Primero validar flujos y permisos con la comunidad; después construir identidad y datos maestros, documentos y horarios; incorporar operaciones, reservas y comunicaciones; finalmente módulos sensibles, integraciones, pruebas de seguridad y despliegue controlado.

## Aulas y mensajería de demostración

Las aulas permiten crear grupos y actividades de texto con fecha y registrar una entrega simulada. Los mensajes se guardan localmente entre identidades ficticias. No hay adjuntos, entrega de archivos, calificaciones, gestión real de integrantes, sincronización entre dispositivos, ni supervisión o permisos reales. La comunicación con estudiantes requiere implementar los protocolos institucionales antes de producción. La paleta toma del SVG institucional los colores #004379, #a13038, #80ba27 y #95c11f; su aplicación a componentes es una adaptación del prototipo.

## Calendario, asistencia y plano editable

El calendario usa eventos locales con categorías, filtros, navegación mensual y cumpleaños sin año de nacimiento. Feriados y bloqueos se crean manualmente; no existe sincronización con feriados oficiales. Los bloqueos impiden nuevas reservas y eventos regulares, pero no alteran horarios ya publicados. Los cumpleaños son ficticios y una implementación real requiere definir visibilidad y consentimiento.

La asistencia es una serie de porcentajes ficticios predefinidos para día, semana y mes; no existe registro diario ni cálculo desde datos de matrícula. El plano es ficticio: permite mover rectángulos y ajustar tamaño mediante formulario, no representa un plano arquitectónico real. Los nombres de espacios se propagan a reservas, alertas y eventos existentes. No hay validación de superposición de rectángulos ni edición por pisos. Las reservas no tienen cancelación todavía. Las reglas son demostrativas y se deben validar en el servidor para producción.

## Datos de comunidad por curso

Se agregaron 16 cursos, 192 nombres sintéticos, cumpleaños, aulas, horarios y eventos de demostración, incluyendo reuniones de apoderados. La asignación de las cuatro especialidades por letra es ficticia y requiere validación institucional. El estudiante puede seleccionar una identidad ficticia y ver su curso; docentes tienen asignaciones de ejemplo. La visibilidad y la creación de eventos se filtran en la interfaz para demostrar roles, pero no existe autenticación ni autorización de servidor. «Privilegios totales» se representa en los módulos existentes y no implica módulos confidenciales aún no implementados. Almacenamiento previo se amplía automáticamente sin borrar los datos locales existentes.

## Simulación de horarios y cargas

El conjunto inicial tiene 320 bloques en 16 cursos, con colores por asignatura y nombres de docentes ficticios. Se comprobaron las colisiones de curso, docente y sala para ese conjunto. Los bloques duran 90 minutos y la carga mostrada cuenta dos horas pedagógicas de 45 minutos por bloque. Las cargas se calculan desde las asignaciones visibles, no consideran horas no lectivas ni límites contractuales. La disponibilidad individual, requisitos curriculares, recreos, reservas y límites reales no se verifican. El autocompletado solo rellena espacios disponibles sin generar nuevas coincidencias de docente, curso o sala; no es un optimizador curricular. Las asignaturas proporcionadas truncadas «Instalación de confi…» y «Modelamiento y uso de…» se mantienen abreviadas hasta confirmar sus nombres completos. La migración conserva las clases previas y solo agrega bloques vacíos; las colisiones preexistentes se muestran para revisión.

## Simulación de carga docente

La sección «Carga docente» está disponible únicamente en los perfiles demostrativos UTP y Dirección. Genera un escenario aislado de 320 bloques y 27 docentes ficticios con dos bloques de 90 minutos no lectivos por docente: colaboración y horario protegido. Los límites de 36, 40 y 44 horas pedagógicas son valores simulados, no jornadas contractuales ni reglas legales. Los bloques no lectivos sirven solo como ejemplo y no representan una distribución institucional validada. Se comprueban cruces de curso, sala y docente, solapamientos no lectivos, capacidad ficticia y cobertura de los cursos.

El escenario no está sincronizado con el horario publicado ni soporta edición de asignaciones; para conocer los horarios vigentes en la demostración se usa la sección Horarios. La imagen de referencia aporta recreos 09:30–09:45, 11:15–11:30 y 15:15–15:25, y almuerzo 13:00–13:45. Las 16:10–17:00 corresponden a 50 minutos en la imagen, por lo que el tramo posterior a las 15:25 se deja sin asignar hasta su confirmación. No se replicaron nombres reales de la imagen. La comprobación no incluye normativa laboral, horas cronológicas contractuales, disponibilidad ni permisos reales.

La simulación de carga docente representa cada bloque de 90 minutos como dos períodos editables de 45 minutos y conserva recreos y almuerzo. Por defecto propone mover juntos los períodos consecutivos originales; se pueden separar. Antes de guardar verifica cruces y capacidad. La sección Horarios general sigue usando bloques de 90 minutos y permanece independiente de esta simulación.

## Planificador de UTP

El escenario aislado ahora ofrece vistas coherentes por curso y docente, requisitos de carga editables por asignatura/docente/sala, disponibilidad semanal por curso y docente, máximo lectivo simulado, preferencia por parejas y autollenado de horas pendientes. Los movimientos consultan conflictos de profesor, curso, sala, no lectivas y disponibilidad; antes de confirmar presentan una vista previa del destino. La heurística intenta parejas y luego períodos sueltos, informa lo no asignado y no garantiza solución óptima. No reorganiza automáticamente clases ya ubicadas ni gestiona restricciones complejas, reservas de laboratorio, edición de plazas docentes o requisitos de currículum reales. Las reglas siguen siendo locales, sin publicación ni sincronización con el horario general.

El planificador permite mover o intercambiar períodos individuales mediante arrastre y asignar clases pulsando espacios libres; en pantallas táctiles se utiliza el formulario de edición. La selección agrupa docentes relacionados con cada asignatura según las asignaciones ficticias y una lista simulada; UTP puede elegir cualquier docente, sin certificación de profesión real. Al reasignar materias o profesores se actualizan las cargas requeridas del escenario. La planificación continúa independiente del horario general y no está publicada ni sincronizada con perfiles de estudiantes.

## Acceso simulado

La pantalla inicial permite elegir un rol y una identidad ficticia, incluyendo estudiantes por curso y docentes según las asignaciones demostrativas. La sesión se conserva en sessionStorage y «Cambiar» vuelve al acceso. No existe contraseña, autenticación real ni protección de información; las restricciones son solo de interfaz.

## Navegación y disponibilidad personal

El menú se agrupa por función y filtra sus secciones según el rol simulado. Los perfiles docentes pueden registrar disponibilidad y preferencias semanales por períodos de 45 minutos. El estado no disponible se comparte con las condiciones del escenario de UTP y bloquea movimientos y asignaciones automáticas; los períodos ocupados no se pueden marcar como no disponibles. Los horarios preferentes son solo informativos, sin optimización ni flujo de aprobación. El escenario sigue separado del horario general y la interfaz no constituye control de acceso real.

## Disponibilidad enviada por el docente

La disponibilidad personal utiliza casillas: por defecto todos los períodos aparecen no disponibles; los marcados son los disponibles. Los cambios quedan en borrador hasta enviarse a UTP, momento en que se actualizan las restricciones del planificador simulado. Antes del primer envío no se crean restricciones automáticas para no alterar el escenario previo. Una selección que contradiga asignaciones existentes genera conflictos visibles para revisión; no modifica automáticamente el horario general. Las preferencias y el sistema de tres estados descritos anteriormente fueron reemplazados.

## Solicitudes estudiantiles y biblioteca

El perfil Estudiante puede registrar solicitudes de documentos y consultar sus estados; Secretaría o Administración actualizan su avance y se crea una notificación local para la persona solicitante. El catálogo permite solicitar un libro disponible y el perfil Bibliotecario registra el préstamo o devolución. Estudiantes no tienen acceso al módulo de reservas de espacios. Los permisos son demostrativos, el préstamo carece de fecha de vencimiento y no se generan ni entregan certificados reales.

## Mensajes y supervisión por curso

Los estudiantes pueden comunicarse con estudiantes de otros cursos. La interfaz informa que las conversaciones que incluyen estudiantes pueden ser revisadas. La jefatura accede a conversaciones de sus cursos y Convivencia Escolar a las de cualquier curso; una conversación entre cursos queda visible en cada uno de los cursos participantes. La vista incluye conversaciones estudiante-docente y estudiante-estudiante cuando participa un alumno del curso, pero no conversaciones solo entre adultos. La clasificación se basa en las nóminas ficticias actuales, y los mensajes previos sin fecha completa muestran únicamente su hora. En producción se necesitan autorización en servidor por curso y recurso, trazabilidad y auditoría de accesos, gestión de permisos, retención, información clara a la comunidad y protocolos institucionales. No hay análisis automático ni se garantiza seguridad en este prototipo.

## Aula virtual ampliada

Se incorporaron secciones, orden manual y edición de tareas, material, encuestas y evaluaciones; preguntas abiertas o de opción única; configuración de puntaje, entrega y adjuntos; rúbricas con criterios y niveles editables; grupos numerados con asignación manual; entregas individuales o grupales; vista de nómina, revisión y puntajes con retroalimentación. La entrega grupal conserva una instantánea de integrantes y bloquea cambios de composición una vez recibida una entrega grupal en el aula. Las preguntas y la modalidad no se pueden cambiar después de recibir respuestas. Los archivos (hasta 5 MB cada uno) se guardan localmente en IndexedDB; no existe sincronización, antivirus, conversión ni vista previa de archivos. La rúbrica se muestra como referencia y el puntaje se ingresa manualmente; no hay evaluación automática ni calificación por criterio. No hay autenticación o permisos reales. Evitar datos personales reales y, para producción, implementar almacenamiento privado, control de acceso, validación de archivos y auditoría.
