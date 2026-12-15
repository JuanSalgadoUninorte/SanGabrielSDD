# Research y decisiones técnicas para G2

## Alcance

Este análisis es una síntesis de las restricciones explícitas del caso y de
las alternativas de diseño necesarias para ADR-001. No certifica cumplimiento
legal, capacidad de proveedores ni rendimiento productivo. Las decisiones
dependientes de contratos, entorno cloud, red y datos medidos se validan en
G2; no se asignan protocolos, proveedores ni umbrales de latencia no
aprobados.

## Decisiones y alternativas

### Capa de orquestación

**Decisión**: proponer servicios de orquestación en nube pública, conectados de
forma segura al centro de datos y con adaptadores por sistema externo.

**Razón**: separa los canales y reglas de negocio de las interfaces frágiles
del monolito y la HCE; mantiene la autoridad de agenda en el monolito y evita
que cada capacidad gestione credenciales, contratos y fallas por separado.

**Alternativas consideradas**: integrar cada canal punto a punto; ampliar el
monolito para alojar nuevas capacidades; reemplazar las fuentes maestras.
Las dos primeras mantienen o aumentan el acoplamiento; reemplazar la agenda o
HCE amplía el riesgo, el alcance contractual y la migración clínica.

**Condición**: ADR-001 solo se aprueba para avanzar si G2 evidencia
conectividad, seguridad, contratos y reversibilidad, y el spike supera sus
invariantes de integridad.

### Sincronía y mensajería

**Decisión**: reservar operaciones que requieren confirmación clínica
sincrónicamente contra la autoridad correspondiente. Usar procesamiento
asincrónico para recordatorios, conciliación y otras tareas que toleren demora
y estado pendiente.

**Razón**: los mensajes pueden reintentarse o llegar más de una vez; el
paciente no puede interpretar una solicitud encolada como reserva confirmada.
La deduplicación, identificadores de correlación, reintentos acotados,
conciliación y manejo de mensajes no procesables son requisitos del contrato.

**Alternativas consideradas**: sincronía para todo el intercambio, que
propaga lentitud y caídas de cada dependencia; o asincronía para toda reserva,
que puede ofrecer confirmación prematura. Ninguna satisface los criterios de
claridad y consistencia del caso.

**Pendiente de G2**: validar si la agenda y el proveedor HCE admiten
operaciones idempotentes, lectura de estado y recuperación compatibles; elegir
si se requiere outbox/inbox u otro mecanismo solo tras comprobar las
capacidades reales.

### Límites de datos y seguridad

**Decisión**: tratar datos clínicos en su sistema institucional de autoridad;
en nube y colas usar referencias y datos operativos mínimos cuando sea
posible. No incluir contenido clínico en logs o notificaciones si no es
necesario para la finalidad.

**Razón**: reduce el impacto de exposición y duplicación, y permite controlar
acceso, retención, residencia y auditoría en las fronteras entre sistemas.

**Pendiente de G2**: jurídico y seguridad determinan bases legales, retención,
ubicación, controles de identidad, cifrado y evidencias requeridas para
cualquier dato procesado por servicios cloud o proveedores.

### Teleconsulta y resultados

**Decisión**: definir contratos por capacidad, sin seleccionar proveedor ni
protocolo: sesión sincrónica de audio/video y documentos autorizados; acceso
solo a resultados de laboratorio validados y publicados.

**Razón**: el caso confirma la experiencia requerida, pero no identifica un
servicio institucional de teleconsulta ni una interfaz estable de HCE para
todos los datos clínicos.

**Pendiente de G2**: comprobar servicio existente o requisitos de contratación,
ANS, identidad de participantes, interrupción segura y publicación/corrección
de resultados.

### Métricas y umbrales

**Decisión**: conservar como invariantes cero confirmaciones falsas, cero
reservas duplicadas, cero pérdidas de mensajes aceptados y cero accesos
autorizados indebidamente. Medir p50/p95 y carga observada, pero fijar
presupuestos de latencia, cola, carga y CI con baseline y aprobación de
operaciones/seguridad antes de declarar éxito.

**Razón**: estos valores dependen de ventanas clínicas, ANS y
estacionalidad; solo una línea base medida permite una aceptación válida.

**Fuentes que G2 debe consolidar**: métricas agregadas de agenda y admisión,
inasistencias, tráfico de mensajería, ejecuciones CI, defectos
posintegración, disponibilidad de los recorridos y datos de demanda pico que
puedan compartirse de forma autorizada y sin identificadores personales.
