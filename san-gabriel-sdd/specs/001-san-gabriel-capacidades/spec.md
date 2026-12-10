# Especificación de la funcionalidad: Capacidades digitales integradas San Gabriel

**Rama**: `001-san-gabriel-capacidades`

**Fecha de creación**: 2026-12-09

**Estado**: Borrador

**Entrada**: Caso base para agenda omnicanal, teleconsulta con soporte documental y portal de resultados de laboratorio, bajo alta exigencia regulatoria y dependencias críticas.

## Aclaraciones

### Sesión 2026-12-09

- P: ¿Quién debe poder consultar resultados de laboratorio y documentos de teleconsulta en la primera versión? → R: El paciente y representantes legales verificados con autorización vigente y alcance definido.
- P: ¿Qué sistema debe autorizar definitivamente una nueva reserva antes de mostrarla como confirmada al paciente? → R: La agenda del monolito autoriza las reservas; solo se confirman después de su aceptación.
- P: ¿Cómo debe medirse el objetivo de disponibilidad de al menos 99,9 % en las sedes urbanas? → R: Por capacidad y sede, de extremo a extremo; una dependencia caída cuenta si bloquea el recorrido, y operaciones define horario y periodo en G2.
- P: ¿Qué canales deben permitir reservar y modificar citas en la primera versión? → R: Autoservicio web adaptable a móviles y asistencia de admisiones; SMS/WhatsApp solo para recordatorios.
- P: ¿Qué debe incluir la teleconsulta en la primera versión además del soporte documental? → R: Consulta sincrónica de audio/video y documentos dentro del recorrido; G2 valida el servicio o integración.

## Escenarios de usuario y pruebas

### Historia de usuario 1: Gestionar citas y procedimientos por canales coordinados (Prioridad: P1)

Un paciente busca, reserva, cancela o reprograma una cita o procedimiento desde el autoservicio web adaptable a móviles. El personal de admisiones puede asistir al paciente y consultar la misma disponibilidad. La confirmación debe corresponder al registro válido de la institución; SMS/WhatsApp se usan para recordatorios, no para tramitar reservas.

**Justificación de la prioridad**: La agenda existente limita la experiencia móvil y soporta una operación de aproximadamente 4.000 citas diarias. Mejorar el acceso y la coordinación entre canales es la capacidad prioritaria y habilita reducir tiempos de admisión y ausencias.

**Prueba independiente**: En un entorno controlado, completar una reserva y una reprogramación desde un canal digital y desde admisiones; comprobar que ambas rutas reflejan la misma disponibilidad, no producen reservas duplicadas y comunican un estado inequívoco al paciente.

**Escenarios de aceptación**:

1. **Dado** que existe disponibilidad vigente para el servicio, sede y horario solicitados, **Cuando** un paciente reserva una cita o procedimiento, **Entonces** recibe confirmación solo después de que la agenda del monolito acepte la reserva y el horario deja de ofrecerse en los demás canales.
2. **Dado** que existe una cita confirmada, **Cuando** el paciente o admisiones cancela o reprograma con autorización, **Entonces** el cambio queda trazable, la disponibilidad se actualiza de forma consistente y el paciente recibe el nuevo estado.
3. **Dado** que hay una cita con datos de contacto válidos y autorización o base legal aplicable para notificar, **Cuando** llega el momento definido para el recordatorio, **Entonces** se envía por el canal permitido, se registra el resultado y el mensaje no expone información clínica innecesaria.
4. **Dado** que hay latencia o falla del sistema de historia clínica electrónica (HCE), el legado, mensajería, autenticación o una pasarela de pago requerida para esa reserva, **Cuando** la operación no puede confirmarse dentro del tiempo de respuesta acordado, **Entonces** el paciente ve que la reserva no está confirmada, no se crea una duplicada ni se comunica un estado falso y la solicitud queda disponible para conciliación o reintento seguro.
5. **Dado** que un punto satélite no tiene conectividad estable, **Cuando** se intenta consultar o modificar una cita, **Entonces** el canal no confirma una operación que no haya sido validada y presenta el estado y la alternativa segura definidos para la sede.

### Historia de usuario 2: Gestionar consentimientos y acceso autorizado (Prioridad: P1)

El paciente puede conocer y gestionar los consentimientos aplicables a sus interacciones digitales. Un representante legal verificado puede consultar información solo mientras su autorización esté vigente y dentro del alcance definido. Los equipos clínicos y administrativos acceden únicamente a la información requerida por su función, propósito y autorización vigente.

**Justificación de la prioridad**: La confidencialidad, la seguridad clínica y la trazabilidad de consentimientos son condiciones obligatorias y no pueden quedar subordinadas a la conveniencia de los canales digitales.

**Prueba independiente**: En ambiente controlado y con datos sintéticos, probar consentimiento vigente, ausente y retirado, además de acceso autorizado y no autorizado; verificar la decisión de acceso y su evidencia auditable.

**Escenarios de aceptación**:

1. **Dado** que el consentimiento es exigible para un tratamiento y no existe o fue retirado, **Cuando** alguien intenta realizar ese tratamiento o entregar documentos asociados, **Entonces** se bloquea la acción correspondiente, se informa el motivo sin revelar datos a terceros y queda registro de la decisión.
2. **Dado** que existe un consentimiento aplicable, **Cuando** el paciente lo otorga o modifica, **Entonces** quedan registrados propósito, alcance, versión informativa, actor, fecha y hora, canal y estado, sin recopilar datos ajenos a la finalidad.
3. **Dado** que una persona no tiene autorización vigente para consultar información, **Cuando** intenta acceder a resultados o documentos, **Entonces** el acceso se deniega y el evento queda registrado para revisión autorizada.

### Historia de usuario 3: Realizar teleconsultas con soporte documental (Prioridad: P2)

El paciente, su representante legal verificado con autorización vigente cuando aplique, y el profesional autorizado participan en una consulta sincrónica de audio/video y consultan o intercambian los documentos necesarios para esa atención, según permisos y reglas clínicas vigentes.

**Justificación de la prioridad**: La teleconsulta amplía el acceso a la atención y debe integrarse sin debilitar la confidencialidad ni la continuidad de la documentación clínica.

**Prueba independiente**: En un entorno aislado, realizar una teleconsulta de prueba con documentos sintéticos y verificar la participación, acceso autorizado, trazabilidad y comportamiento ante interrupción de conectividad.

**Escenarios de aceptación**:

1. **Dado** que hay una teleconsulta programada y participantes autenticados y autorizados, **Cuando** inicia la consulta sincrónica y un participante autorizado consulta un documento asociado a la atención, **Entonces** los participantes autorizados pueden comunicarse y acceder a la versión vigente dentro del alcance permitido, con trazabilidad de los accesos.
2. **Dado** que ocurre una interrupción de conectividad durante la interacción, **Cuando** se pierde la comunicación, **Entonces** se informa el estado, no se presenta como completada una acción clínica no confirmada y se conserva la información necesaria para reanudar o escalar la atención de forma segura.

### Historia de usuario 4: Consultar resultados de laboratorio publicados (Prioridad: P3)

El paciente consulta en un canal digital los resultados de laboratorio que ya fueron validados y publicados. Un representante legal verificado puede consultarlos solo con autorización vigente y dentro del alcance definido.

**Justificación de la prioridad**: El acceso oportuno a resultados reduce fricción para pacientes y atención al usuario, pero depende de integridad clínica y autorización verificable.

**Prueba independiente**: En ambiente controlado, comparar resultados sintéticos en estado pendiente, publicado y corregido con lo que ve un paciente y un representante autorizado.

**Escenarios de aceptación**:

1. **Dado** que existe un resultado validado y publicado para el paciente, **Cuando** el paciente autenticado lo consulta, **Entonces** ve el resultado vigente y su estado de publicación, sin acceder a resultados de otras personas.
2. **Dado** que hay un resultado pendiente o corregido, **Cuando** el paciente lo consulta, **Entonces** no se muestra como resultado final una versión aún no publicada y las correcciones se identifican claramente conforme a las reglas clínicas.
3. **Dado** que un representante legal no está verificado o su autorización no está vigente o no cubre el resultado, **Cuando** intenta consultarlo, **Entonces** el acceso se deniega y queda trazabilidad del intento.

### Casos límite

- Dos pacientes o canales intentan reservar el mismo horario con disponibilidad desactualizada.
- Una dependencia responde tarde, repite una respuesta o se recupera después de que el paciente recibió un estado pendiente.
- Se retira un consentimiento mientras una operación está en curso o un representante pierde su autorización.
- El proveedor de HCE restringe, cambia o no cumple la disponibilidad acordada de sus interfaces.
- Un punto satélite cambia entre conectividad disponible e intermitente durante una consulta o gestión de citas.
- Campañas de vacunación o picos imprevistos en urgencias elevan la demanda por encima del promedio.
- El servicio de mensajería no entrega un recordatorio, o el contacto del paciente no está actualizado.
- Un resultado de laboratorio se corrige después de publicarse o una consulta documental queda interrumpida.
- Una ventana de cambio se posterga por contratación pública, operación clínica o coordinación con el proveedor.

## Requisitos

### Requisitos funcionales

- **FR-001**: El sistema DEBE permitir buscar citas y procedimientos por los criterios habilitados por la institución, incluyendo servicio, sede y disponibilidad.
- **FR-002**: El sistema DEBE permitir reservar, cancelar y reprogramar citas y procedimientos desde el autoservicio web adaptable a móviles y mediante asistencia de admisiones, conservando disponibilidad y estado consistentes.
- **FR-003**: El sistema DEBE diferenciar una solicitud recibida, una operación pendiente de confirmación y una operación confirmada; NO DEBE presentar una reserva como confirmada sin aceptación del módulo de agenda del monolito.
- **FR-004**: El sistema DEBE prevenir reservas duplicadas y conservar evidencia suficiente para conciliar operaciones cuando una dependencia falle o responda tarde.
- **FR-005**: El sistema DEBE gestionar recordatorios por SMS/WhatsApp según preferencias, permisos y base legal aplicables, registrar su resultado y evitar exponer información clínica innecesaria en los mensajes. Estos canales no tramitan reservas ni cambios de citas en la primera versión.
- **FR-006**: El sistema DEBE registrar, consultar, modificar y retirar consentimientos cuando corresponda, manteniendo trazabilidad del propósito, alcance, versión informativa, actor, fecha y hora, canal y estado.
- **FR-007**: El sistema DEBE aplicar control de acceso según identidad, rol, autorización vigente y propósito; representantes legales DEBEN ser verificados y su acceso DEBE limitarse al alcance autorizado. El sistema DEBE denegar y registrar accesos no autorizados o fuera de alcance.
- **FR-008**: El sistema DEBE permitir una consulta sincrónica de audio/video y soporte documental para teleconsultas; DEBE restringir la interacción y los documentos a participantes autorizados, conservando integridad, estado y trazabilidad. G2 DEBE validar el servicio o integración necesario sin presuponer una plataforma específica.
- **FR-009**: El sistema DEBE permitir que pacientes y representantes legales verificados con autorización vigente y aplicable consulten resultados de laboratorio validados y publicados, y DEBE identificar el estado de publicación y las correcciones.
- **FR-010**: El sistema DEBE registrar cambios, accesos a información protegida, decisiones de autorización, consentimientos y resultados de notificaciones, con actor y fecha y hora para auditoría autorizada.
- **FR-011**: El sistema DEBE minimizar los datos tratados por flujo y proteger la confidencialidad e integridad de la información durante su almacenamiento, consulta e intercambio.
- **FR-012**: Ante indisponibilidad, latencia o conectividad intermitente de una dependencia, el sistema DEBE informar el estado real, evitar confirmaciones o resultados no verificados y permitir recuperación o conciliación segura.
- **FR-013**: El sistema DEBE identificar y gestionar como dependencias externas el monolito on-premises y sus integraciones con facturación, mensajería y repositorio documental; el sistema de historia clínica electrónica (HCE) y sus interfaces sujetas al acuerdo de niveles de servicio (ANS); pasarela de pagos cuando aplique; SMS/WhatsApp; autenticación corporativa; mesa de ayuda clínica; y el servicio de audio/video para teleconsulta, si es externo o requiere proveedor.
- **FR-014**: Antes de exponer cualquiera de las capacidades a pacientes, el equipo DEBE demostrar en ambientes controlados las pruebas funcionales, de integración, privacidad, seguridad y seguridad clínica que correspondan, sin usar datos sensibles reales en pruebas no productivas.
- **FR-015**: El equipo DEBE mantener una matriz requisito-prueba y evidencia de ejecución en integración continua (CI), y registrar defectos críticos posintegración antes de cada decisión de liberación.
- **FR-016**: Cada decisión arquitectónica DEBE contar con evidencia verificable y un registro de decisión arquitectónica (ADR) cuando corresponda; los requisitos, criterios de aceptación y pruebas DEBEN conservar trazabilidad entre sí.
- **FR-017**: Las liberaciones DEBEN respetar las ventanas de cambio, aprobaciones y tiempos de coordinación aplicables a la operación clínica, contratación pública y acuerdos con proveedores.

### Requisitos de calidad, seguridad e integración

- **QR-001**: La disponibilidad DEBE ser al menos 99,9 % para cada capacidad priorizada en cada una de las dos sedes urbanas durante el horario crítico acordado. Se mide de extremo a extremo; la falla de una dependencia cuenta como indisponibilidad cuando impide completar el recorrido del paciente. G2 DEBE acordar horario, periodo, fuente y reglas de medición con operaciones.
- **QR-002**: La continuidad de los puntos satélites DEBE considerar conectividad intermitente y dispositivos heterogéneos. La degradación DEBE preservar confidencialidad, integridad clínica y claridad de estado; no se presupone que los satélites tengan el mismo objetivo de disponibilidad que las sedes urbanas.
- **QR-003**: Las integraciones DEBEN tener responsables, contratos o acuerdos de servicio conocidos, límites de confianza, riesgos y comportamiento verificable ante latencia, indisponibilidad y recuperación.
- **QR-004**: Los requisitos DEBEN cumplir las obligaciones colombianas aplicables de protección de datos personales y confidencialidad y disponibilidad de información en salud. Jurídico, seguridad de la información y responsables clínicos DEBEN validar las reglas aplicables antes del tratamiento productivo.
- **QR-005**: Los cambios DEBEN vincular métricas de flujo y entrega (lead time y frecuencia de despliegue, con metas operativas) con métricas de calidad y estabilidad (ejecuciones exitosas en CI, defectos críticos posintegración y disponibilidad). Cada métrica DEBE tener definición, fuente, periodo, responsable, línea base y meta aprobada.

### Entidades clave

- **Paciente y representante legal verificado**: Persona que recibe atención o representante cuya identidad y autorización vigente y aplicable se verifican antes de acceder, únicamente dentro del alcance autorizado.
- **Cita o procedimiento**: Solicitud y reserva con paciente, servicio, sede, horario, estado y trazabilidad de cambios.
- **Consentimiento**: Registro del propósito, alcance, información presentada, actor, canal, momento y estado, cuando resulte aplicable.
- **Teleconsulta y documento clínico**: Atención remota y sus documentos asociados, con autoría, versión, estado y participantes autorizados.
- **Resultado de laboratorio**: Resultado asociado a un paciente, con estado de validación/publicación, versión o corrección y permisos de consulta.
- **Notificación**: Recordatorio asociado a una interacción, canal autorizado, momento y estado de entrega.
- **Evento de auditoría**: Evidencia de acceso, cambio, consentimiento, autorización o resultado de notificación, con actor y fecha y hora.

## Criterios de éxito

### Resultados medibles

- **SC-001**: El tiempo de registro y admisión disminuye al menos 30 % frente a una línea base validada, comparando periodos, sedes y tipos de atención equivalentes.
- **SC-002**: La tasa de no presentación a citas disminuye al menos 20 % en términos relativos frente a la línea base, comparando categorías de cita y periodos equivalentes y considerando la estacionalidad.
- **SC-003**: La satisfacción de pacientes en canales digitales aumenta frente a la línea base medida con el mismo instrumento; el umbral numérico y periodo de evaluación quedan aprobados antes de iniciar la entrega.
- **SC-004**: Cada capacidad priorizada mantiene disponibilidad de al menos 99,9 % en horario crítico y en cada sede urbana, medida de extremo a extremo e incluyendo dependencias que impidan completar el recorrido; horario y periodo se acuerdan con operaciones antes de producción.
- **SC-005**: Antes de la primera liberación productiva existe una línea base y una meta aprobada para lead time, frecuencia de despliegue y porcentaje de ejecuciones exitosas en CI; cada ciclo informa el valor observado contra dichas metas.
- **SC-006**: Ninguna liberación a pacientes tiene defectos críticos posintegración abiertos ni evidencia pendiente para los controles de privacidad, consentimiento, integridad clínica y seguridad aplicables.
- **SC-007**: Antes de exponer capacidades a pacientes, los escenarios de aceptación de agenda, consentimiento, recordatorios, teleconsulta de audio/video y degradación por fallos de dependencias pasan en ambientes controlados con evidencia revisable.

## Próxima gate G2: arquitectura validada y exploración técnica acotada

G2 determina si la arquitectura candidata puede avanzar a planificación detallada y ejecución incremental; no equivale a aprobación de producción ni fija anticipadamente una tecnología. La exploración DEBE tener hipótesis, alcance, responsable, duración y criterios de salida definidos antes de comenzar. Debe usar un entorno aislado y datos sintéticos.

**Evidencias mínimas (3)**:

1. ADR-001 revisado y aprobado por ingeniería, seguridad de TI, responsables clínicos y jurídico.
2. Reporte del spike con hipótesis, umbrales firmados antes de ejecutar, resultados y decisión continuar/ajustar/detener.
3. Matriz requisito-prueba preliminar que cubra privacidad, consentimiento, disponibilidad, consistencia clínica e integraciones.

**Evidencias complementarias**:

- Mapa de contexto y dependencias con propietario, contrato/versión, ANS conocidos, ventanas de cambio, límites de confianza, modos de falla y contacto de escalamiento para monolito/agenda, HCE, facturación, repositorio documental, mensajería, autenticación, pagos, mesa de ayuda clínica y el servicio de audio/video para teleconsulta si aplica.
- Comparación documentada de alternativas de arquitectura y decisiones diferidas identificadas con responsable, evidencia, criterio de reversibilidad y condición para reabrir ADR-001.
- Alcance técnico del spike: conectividad segura con el centro de datos, capacidades y límites de las interfaces de HCE/legado, exposición de interfaces de programación de aplicaciones (API), tratamiento de latencia/falla, comportamiento de mensajería o colas asincrónicas si se evalúan y viabilidad del servicio de audio/video; el reporte incluye alcance, duración efectiva, uso de datos sintéticos, límites observados, defectos y recomendación, sin presuponer la alternativa seleccionada.
- Escenarios Dado–Cuando–Entonces ligados a pruebas controladas de alta latencia, indisponibilidad, respuesta repetida, recuperación, autorización ausente/revocada, SMS/WhatsApp fallido, interrupción de teleconsulta, resultado no publicado y conectividad satélite intermitente, con resultados y defectos registrados; extensión de la matriz a accesibilidad, notificaciones y estados degradados.
- Flujos y control de datos de agenda, consentimiento, teleconsulta y resultados: clasificación, mínimo de datos, reglas de acceso, base legal aplicable, flujos transfronterizos si aplican, tratamiento en colas, auditoría y aprobación de jurídico/seguridad para la opción cloud propuesta.
- Parámetros operativos aprobados por operaciones y seguridad: línea base, definición, fuente, periodo, responsable y metas propuestas para métricas de operación, flujo/entrega y calidad/estabilidad (incluida disponibilidad urbana de al menos 99,9 % por capacidad y sede), presupuestos de latencia y retraso de colas, perfil de carga pico, límites de acceso y retención y umbrales de CI. Si aún no hay medición, se registra baseline pendiente, responsable, método y fecha de decisión.
- Registro priorizado de riesgos con responsable, mitigación, evidencia pendiente, fecha de revisión y criterio de aceptación, incluyendo regulación, seguridad clínica, proveedor HCE, legado, APIs, colas, sedes satélites, coordinación entre áreas y contratación pública. Ningún acceso de pacientes ni uso de datos reales se autoriza por aprobar G2.

**Criterio de salida G2**: arquitectura y riesgos revisados por ingeniería, seguridad de TI, responsables clínicos y jurídico; dependencias críticas validadas con evidencia o con un plan de resolución aceptado; ninguna exposición a pacientes ni compromiso de producción durante el spike; y todo riesgo crítico pendiente con responsable, mitigación y fecha. Las metas operativas pendientes de línea base deben quedar aprobadas antes de iniciar su medición como criterio de éxito.

## Supuestos

- Las aproximadamente 4.000 citas diarias representan un promedio, no un límite de carga; el dimensionamiento se valida con datos operativos y escenarios de campañas de vacunación y picos imprevistos.
- El módulo de agenda del monolito es la fuente autorizada para disponibilidad y reservas; las reservas digitales solo se confirman tras su aceptación. La HCE externa continúa siendo la fuente institucional para los datos clínicos que administra.
- El proveedor de HCE puede restringir las interfaces o sus tiempos de respuesta; su alcance, contrato y ANS deben validarse en G2. La especificación no presupone que exista una interfaz estable para toda información clínica.
- La reducción de no-shows del 20 % se interpreta como una reducción relativa frente a una línea base comparable, no como 20 puntos porcentuales.
- La institución definirá, con jurídico y responsables clínicos, cuándo se exige consentimiento y qué bases legales aplican; no se presume que todo tratamiento de información clínica dependa exclusivamente del consentimiento.
- La meta numérica de satisfacción digital y las metas para lead time, frecuencia de despliegue y ejecuciones exitosas en CI se acordarán en G2 después de definir instrumentos y líneas base.
- El alcance inicial prioriza agenda omnicanal, teleconsulta con soporte documental y portal de resultados de laboratorio. No incluye sustituir la HCE, modernizar integralmente el monolito ni comprometer fechas de contratación o producción.
- Los canales transaccionales iniciales de agenda son autoservicio web adaptable a móviles y asistencia de admisiones; reservas por teléfono y por conversaciones SMS/WhatsApp quedan fuera del alcance inicial.
- La teleconsulta inicial incluye interacción sincrónica de audio/video y documentos; G2 determinará si existe un servicio institucional aprobado que pueda integrarse. No se presupone que haya proveedor ni que deba construirse una plataforma propia.
- Los ambientes no productivos utilizarán datos sintéticos o adecuadamente anonimizados y no contendrán datos sensibles reales de pacientes.
- Dirección médica, enfermería, admisiones, TI, seguridad de la información, jurídico, atención al usuario y representantes de pacientes participan en validación según sus responsabilidades; el proveedor HCE y otros proveedores se coordinan para validar sus dependencias.
