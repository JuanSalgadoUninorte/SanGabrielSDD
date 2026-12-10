# Modelo de datos inicial

## Principios y fuentes de autoridad

- El módulo de agenda del monolito es la fuente de verdad para disponibilidad
  y reservas. La orquestación conserva referencias y estado de coordinación,
  no una segunda agenda autorizada.
- La HCE conserva los datos clínicos que administra. Su disponibilidad,
  operaciones de lectura/escritura y formatos se limitan a interfaces
  soportadas por contrato y ANS.
- El servicio de identidad institucional es la fuente de autenticación; el
  hospital define la fuente de verificación para representantes en G2.
- Los servicios nuevos almacenan el mínimo operacional necesario para
  deduplicar, conciliar, auditar y continuar un flujo. La retención y
  ubicación se aprueban antes de producción.
- Las pruebas no productivas usan datos sintéticos o adecuadamente
  anonimizados. No se incluyen valores de personas reales en este modelo.

## Entidades

| Entidad | Atributos lógicos | Relaciones y reglas |
|---|---|---|
| Paciente | Referencia institucional, estado de identidad, canales de contacto permitidos | No crea una identidad clínica paralela; los identificadores se minimizan en la capa de orquestación. |
| Representante legal | Referencia del representante y paciente representado, estado de verificación, alcance, vigencia, fuente/fecha de validación, revocación | Solo concede acceso cuando identidad y autorización están vigentes y cubren la acción solicitada. Evidencias documentales no se replican sin aprobación. |
| Consentimiento | Referencia de sujeto, propósito, alcance, versión informativa, actor, canal, momento, estado, referencia de base legal cuando aplique | La base legal y el consentimiento se modelan por separado; retirar consentimiento bloquea los tratamientos que dependan de él. |
| Cita/procedimiento | Referencia de paciente, servicio, sede, horario, estado, referencia de reserva monolítica, versión de cambio, correlación | La agenda del monolito decide disponibilidad y confirma. Evitar doble reserva; una solicitud pendiente no equivale a reserva. |
| Teleconsulta | Referencia de cita, participantes, proveedor/sesión, estado, inicio/fin, resultado de interrupción | Audio/video sincrónico; acceso a documentos según identidad, autorización y reglas clínicas. |
| Documento clínico | Referencia de origen, tipo, versión, autoría, estado, clasificación, referencia a consulta/resultado | Acceso restringido y auditable; no mostrar versión sustituida como vigente. |
| Resultado de laboratorio | Referencia de paciente, origen, estado de validación/publicación, versión/corrección, momento de publicación | Portal muestra solo resultado validado y publicado al paciente o representante elegible. |
| Notificación | Referencia de cita, canal, autorización/base legal, ventana, estado de envío/entrega/falla, correlación | SMS/WhatsApp son solo recordatorios; mensajes no incluyen contenido clínico innecesario. |
| Registro de integración | Sistema y contrato de origen, clave de idempotencia, correlación, estado, intentos, marcas de tiempo | Payload minimizado; reintentos y conciliación sin repetir efectos de negocio. Retención por aprobar. |
| Evento de auditoría | Actor, acción, referencia de entidad, propósito, resultado, fecha/hora, correlación | Solo accesible a roles autorizados; proteger integridad y limitar datos registrados. |

## Estados y transiciones críticas

### Reserva

`solicitada → pendiente de respuesta del monolito → confirmada | rechazada`

Una reserva confirmada solo existe tras aceptación del monolito. Un timeout
deja estado pendiente/no confirmado; una respuesta tardía se concilia con la
misma clave idempotente antes de ofrecer otra reserva. Cancelación y
reprogramación requieren aceptación del sistema autorizado y conservan
trazabilidad.

### Autorización de representante

`pendiente de verificación → verificada y vigente → vencida | revocada |
suspendida`

Solo el estado verificado/vigente y el alcance compatible permiten acceder.
Los criterios de identidad, fuente, ciclos de renovación y evidencia de
revocación son entradas de G2 para jurídico y seguridad.

### Consentimiento

`registrado → vigente → retirado | vencido`

El efecto del retiro depende de la base legal y finalidad aprobadas por
jurídico y responsables clínicos; la especificación no presume que todo
tratamiento dependa de consentimiento.

### Resultado de laboratorio

`en preparación → validado → publicado → corregido | retirado`

El portal no presenta estados no publicados como finales. La versión
corregida se identifica y conserva referencia a la versión que reemplaza.

### Notificación

`programada → pendiente → enviada → entregada | fallida | cancelada`

El estado de entrega no modifica el estado de una cita. Una falla de SMS o
WhatsApp no confirma ni cancela reservas.

## Validaciones pendientes en G2

- Fuente y proceso de verificación, vigencia y revocación de representantes.
- Retención, clasificación, ubicación y minimización de datos operacionales.
- Contratos/ANS y claves de idempotencia disponibles en monolito y HCE.
- Estados de publicación/corrección de laboratorio y ciclo de vida de
  documentos de teleconsulta.
- Campos permitidos en mensajes, registros, métricas y eventos de auditoría.

