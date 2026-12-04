# VVH Conecta

Prototipo frontend local de gestión escolar con datos ficticios. No requiere backend ni instalación de dependencias.

## Ejecutar

En esta carpeta ejecuta `python3 -m http.server 8000` y visita `http://localhost:8000`. El almacenamiento local pertenece al navegador y al origen; usa Administración → Restaurar demostración para reiniciarlo. También se puede abrir `index.html` directamente, aunque el modo offline requiere un servidor local.

## Recorridos disponibles

- Gestión académica: crear borrador, cambiar a perfil docente para enviar, cambiar a UTP para observar o aprobar y a Secretaría para avanzar la impresión.
- Horarios: agregar o arrastrar clases, detectar coincidencias de profesor, curso y sala, y publicar una notificación simulada.
- Inspectoría: crear una solicitud, localizarla en el plano ficticio y avanzar su estado.
- Reservas: reservar un espacio y bloque, evitar duplicados y ver el evento en el calendario.
- Comunicaciones: publicar avisos, cambiar perfil y confirmar lectura.
- Biblioteca: reservar un libro y cambiar al perfil Bibliotecario para registrar préstamo o devolución.

Consulta `docs/ALCANCE.md` para conocer las limitaciones y la propuesta de evolución. Todos los nombres y datos son ficticios; no ingreses información real.

## Aulas y mensajes

En la pantalla de acceso, elige Profesor de asignatura para crear aulas y publicar actividades. Usa «Cambiar» junto al nombre para entrar como Estudiante y consultar las aulas de Alex Silva o registrar una entrega. Desde Mensajes puedes elegir una persona y enviar mensajes; para comprobar el intercambio cambia entre los perfiles Profesor de asignatura y Estudiante. Todo permanece en este navegador. Las aulas nuevas incluyen al estudiante ficticio Alex Silva como integrante de demostración.

## Calendario, asistencia y mapa

El calendario permite cambiar de mes, filtrar evaluaciones, salidas, actividades, feriados, bloqueos y reservas, y consultar una pestaña separada para cumpleaños recurrentes. Dirección o Administración pueden agregar cumpleaños. Un feriado o día bloqueado impide crear eventos regulares o reservas nuevas; antes de bloquear un día deben resolverse las actividades ya registradas.

En el inicio de Dirección, UTP e Inspectoría se muestra un ranking de asistencia ficticio, semanal por defecto, con filtros por día, semana o mes y cantidad de cursos. No se calcula a partir de registros reales.

En Inspectoría, selecciona «Editar mapa» para agregar espacios, moverlos arrastrándolos y cambiar sus dimensiones y nombres seleccionándolos. Al terminar la edición, selecciona un laboratorio para reservarlo; las reservas aparecen en el calendario y rechazan coincidencias de espacio, fecha y bloque. Los datos se conservan en el navegador.

## Comunidad y calendario por curso

La demostración incluye 16 cursos de 1° a 4° medio, con letras A–D y 12 estudiantes ficticios por curso. Tercero y cuarto incluyen las cuatro especialidades. En «Cursos y estudiantes» se muestran nóminas, aulas y actividades. En la pantalla de acceso, selecciona Estudiante y una identidad ficticia para entrar a su curso. El perfil Profesor jefe representa la jefatura de 3° Medio A; el Profesor de asignatura tiene asignados 3° A, 3° B y 4° A.

Los perfiles docentes pueden registrar evaluaciones y salidas para sus cursos; el profesor jefe también puede registrar reuniones de apoderados y convivencias de curso. Dirección, UTP, coordinación, Convivencia Escolar e Inspectoría General tienen opciones institucionales adicionales, incluidos feriados y bloqueos. Las reglas son solo demostrativas y se aplican en la interfaz, no son controles de seguridad.

## Horarios y carga académica

«Horarios» permite consultar la semana por curso o docente. Cada bloque muestra asignatura, color, profesor y sala. Debajo se calcula la carga semanal: cada bloque representa 90 minutos, equivalentes a dos horas pedagógicas de 45 minutos. El perfil Estudiante consulta su propio curso; los perfiles docentes consultan sus cursos asignados. UTP y Administración pueden mover clases, detectar conflictos y completar bloques vacíos con datos de demostración.

La instalación inicial contiene 20 bloques semanales por curso. La actualización conserva los bloques que ya existían en el navegador y completa los espacios disponibles; por ello, si se habían editado datos, pueden quedar conflictos que requieren revisión. «Restaurar demostración» permite volver al conjunto inicial, pero elimina los cambios locales.

## Carga docente: UTP y Dirección

En los perfiles UTP y Dirección, «Carga docente» abre un escenario ficticio independiente del horario habitual. Incluye 27 docentes simulados, cobertura de los 16 cursos y una vista semanal por profesor con recreos, almuerzo y períodos editables de 45 minutos para clases, colaboración y horario protegido. La tabla resume horas lectivas y no lectivas en unidades pedagógicas de 45 minutos. Las capacidades de 36, 40 y 44 unidades semanales son parámetros ficticios, no contratos reales.

La vista verifica coincidencias de docente, sala y curso, solapamientos con espacios no lectivos y la capacidad simulada. No modifica ni publica el horario principal. Está basada en los tramos de la imagen de referencia: el período posterior a las 15:25 queda sin asignar porque la última fila termina a las 17:00 y debe confirmarse.

En el escenario de carga docente, selecciona un período para cambiar su día, hora, asignatura, docente o sala; la pareja consecutiva se mueve junta por defecto cuando existe. También puedes desmarcarla para editar solo uno. Se rechazan cruces y sobrecargas simuladas. El horario principal mantiene bloques de 90 minutos.

## Planificación compartida de UTP

En UTP o Dirección, abre «Carga docente» y elige vista por docente o por curso. Ambas muestran el mismo escenario de 45 minutos; al mover o editar una clase se actualizan ambas vistas. El formulario muestra conflictos del destino antes de guardar. Los recreos, el almuerzo y los espacios no lectivos no se asignan como clases.

«Cargas requeridas» permite ajustar el número de períodos por asignatura y docente de cada curso. «Disponibilidad» permite bloquear períodos libres para docentes o cursos. «Condiciones» configura el máximo lectivo ficticio y la preferencia por parejas. Puedes quitar un período o pareja y usar «Completar horas pendientes»: se intentan parejas y luego períodos individuales, respetando condiciones, capacidad, salas y disponibilidad. El resultado detalla lo que no se pudo asignar.

El plan es local y sigue separado del horario principal: no se publica ni cambia automáticamente los horarios de estudiantes y docentes. Las capacidades y datos son ficticios; el algoritmo es una heurística y no garantiza encontrar una solución aunque exista.

En «Planificador UTP», selecciona la vista por curso o docente. Arrastra una clase a otra celda para mover o intercambiar períodos de 45 minutos; se rechaza la operación si afecta la disponibilidad de un curso, docente o sala. Haz clic en una clase para cambiar asignatura, docente o sala; en un período libre usa «＋ Asignar». Se muestran primero docentes relacionados con la asignatura según los datos ficticios, pero UTP puede escoger a cualquier docente. La relación sugerida no verifica títulos profesionales reales. En dispositivos táctiles utiliza la edición mediante clic.

## Acceso de prueba

Elige un perfil y un usuario ficticio en la pantalla inicial. Usa «Cambiar» en la barra superior para regresar a ella sin borrar datos. La selección dura mientras permanezca abierta la sesión del navegador. No hay contraseñas, autenticación ni permisos de servidor.

## Mi disponibilidad docente

Los perfiles Profesor jefe, Profesor de asignatura y Coordinador de especialidad disponen de «Mi disponibilidad» en el grupo Planificación. Todos los períodos comienzan desmarcados y se consideran no disponibles. El docente marca las casillas en las que puede trabajar y pulsa «Guardar y enviar a UTP». Puede modificar cualquier período, incluso si existe una asignación simulada. Los cambios se guardan como borrador hasta enviarlos.

La selección enviada se aplica a las condiciones del planificador simulado. Si contradice clases o bloques no lectivos ya asignados, UTP verá los conflictos y podrá revisarlos. Antes del primer envío no se aplica una restricción automática a la planificación existente. El horario general sigue siendo independiente.

## Solicitudes estudiantiles

El perfil Estudiante puede pedir un certificado de alumno regular, concentración de notas, certificado de asistencia u otro documento desde «Mis solicitudes». Secretaría consulta la bandeja y avanza los estados hasta la entrega; el estudiante ve únicamente sus propios registros. El catálogo permite solicitar libros y Biblioteca puede registrar préstamos y devoluciones. Los estudiantes no pueden reservar espacios ni laboratorios. Todo es simulado y no se emiten certificados reales.

## Mensajería entre estudiantes y supervisión

Los estudiantes pueden buscar y enviar mensajes a estudiantes de cualquier curso. La vista informa que sus conversaciones pueden ser revisadas. El perfil Profesor jefe tiene acceso a «Supervisión de mensajes» para sus cursos asignados; Convivencia Escolar puede seleccionar cualquier curso. La supervisión muestra conversaciones en las que participa al menos un estudiante del curso, incluidas las conversaciones entre cursos, que aparecen en ambos. Es una simulación local sin supervisión automática ni controles de acceso de servidor.

## Aula virtual: actividades, grupos y revisión

Entra como docente, abre «Aulas» y selecciona un aula. «Crear actividad» permite configurar tareas, evaluaciones, encuestas o material, puntaje máximo, entregas, adjuntos y modalidad individual o grupal. El formulario incorpora preguntas abiertas o de opción única y una rúbrica editable con filas de criterios y columnas de niveles. En «Modo editor» se crean o renombran secciones, se reordenan actividades y se editan sus propiedades.

Con «Grupos», crea GRUPO 1, GRUPO 2, etc., y asigna estudiantes desde «Sin grupo». Para una actividad grupal, un integrante entrega por todos los miembros. La composición queda bloqueada cuando el aula recibe una entrega grupal para conservar esa vinculación. En una actividad individual cada estudiante entrega por separado.

Al abrir una actividad, el docente ve una nómina con pendientes y entregas, califica directamente o abre un trabajo para revisar respuestas, adjuntos y agregar retroalimentación. Los archivos se almacenan en IndexedDB del navegador (máximo 5 MB por archivo); no se suben a un servidor ni son compartidos entre dispositivos. El resto de los datos se guarda en localStorage. No se deben ingresar datos reales.
