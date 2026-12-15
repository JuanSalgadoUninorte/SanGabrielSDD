# Límites y contratos de integración

## Principios contractuales

- El monolito es autoridad para disponibilidad y reservas; HCE para datos
  clínicos que administra.
- El contrato expresa capacidades y estados de negocio, no endpoints,
  protocolos ni formatos concretos. El formato/versión se acuerda con cada
  proveedor en G2.
- Los canales llaman a la capa de orquestación; solo los adaptadores acceden a
  sistemas externos. No se permiten conexiones directas desde web o puntos
  satélites a bases de datos del legado.
- Cada solicitud de cambio lleva clave idempotente, identificador de
  correlación y contexto mínimo. Repetirla no repite la operación de negocio.
- Respuesta aceptada por la agenda = reserva confirmable. Rechazo explícito =
  no reservada. Timeout/resultado incierto = pendiente, nunca confirmada;
  consultar/conciliar antes de reintentar un cambio.
- Retries son acotados y observables. Mensajes no procesables van a una ruta
  controlada de revisión/reproceso; nunca se descartan silenciosamente.
- Datos sensibles se minimizan en mensajes y se protegen en tránsito y
  almacenamiento; identidad de servicio, acceso y auditoría son verificables.
- Versionar cambios de contrato y probar compatibilidad antes de promoverlos.

## Límites por sistema

| Sistema | Operaciones de negocio previstas | Responsabilidad/contrato por validar |
|---|---|---|
| Monolito: agenda | Consultar disponibilidad, solicitar reserva/cambio y obtener estado autorizado | Método soportado, idempotencia, concurrencia, consulta tras timeout, ventanas y ANS operativo |
| HCE externa | Consultar/actualizar solo datos permitidos por interfaz estable | API/versión, alcance de datos, autorización, límites, disponibilidad, soporte y ANS |
| Facturación/pagos | Confirmar estado de cobro cuando el procedimiento lo requiera | No inferir pago por timeout; conciliación y compensación acordadas |
| Mensajería SMS/WhatsApp | Solicitar y consultar estado de recordatorio permitido | Consentimiento/preferencia, entrega, reintentos, contenido mínimo y límites |
| Autenticación corporativa | Validar identidad de pacientes, empleados y representantes | Fuente de identidad, autenticación, vigencia y revocación |
| Servicio de teleconsulta | Crear/consultar sesión sincrónica y participantes autorizados | Existencia, proveedor, identidad, documentos, seguridad, continuidad y ANS |
| Repositorio documental | Recuperar/registrar documento autorizado, si la interfaz lo soporta | Referencias, versiones, metadatos, integridad, acceso y retención |
| Mesa de ayuda clínica | Escalar incidentes de atención y dependencias según proceso aprobado | Horarios, severidad, ruta de escalamiento y datos mínimos permitidos |

## Contratos lógicos

### Agenda

- `ConsultarDisponibilidad`: criterios de servicio/sede/horario; respuesta con
  disponibilidad y marca temporal de origen.
- `SolicitarReserva` y `SolicitarCambio`: identificador idempotente,
  referencia de paciente, opción solicitada y datos mínimos necesarios.
- `ResultadoReserva`: `aceptada`, `rechazada` o `indeterminada`; solo
  `aceptada` confirma. La respuesta incluye referencia autorizada y estado,
  no datos clínicos ajenos al flujo.
- `ConsultarEstado/Conciliar`: resuelve resultado incierto con la misma
  referencia/idempotencia antes de otro intento.

### Mensajería y trabajo asincrónico

- Mensaje lógico: tipo/versionado, identificador único, correlación,
  referencia de entidad, momento, actor/servicio y payload mínimo aprobado.
- El consumidor registra el efecto de forma idempotente y emite resultado
  medible. La orden de recordatorio no cambia la agenda ni lleva el contenido
  completo de la historia clínica.
- Definir límites de reintento, retraso máximo, alerta, retención y
  reprocesamiento en G2 con operación y proveedor. No decidir valores por
  defecto sin baseline.

### HCE, resultados y documentos

- Las lecturas y actualizaciones se limitan a operaciones/atributos incluidos
  en contrato autorizado.
- La respuesta identifica origen, estado de publicación, versión y momento
  aplicable. Resultado pendiente no se presenta como final.
- No crear un espejo clínico completo en la capa de orquestación.

### Teleconsulta

- Contrato para sesión programada, identidad/rol de participantes, estado de
  sesión, referencias a documentos, interrupción y finalización.
- La selección del servicio de audio/video, protocolo y tokenización queda en
  G2; no registrar credenciales ni enlaces de sesión en telemetría general.

## Requisitos para formalizar contratos en G2

Para cada dependencia registrar propietario, entorno de prueba, versión,
autenticación, autorización, formato, límites, ANS, modo degradado, contacto
de escalamiento, compatibilidad, pruebas de contrato y evidencia del
proveedor. Sin contrato o sandbox verificable, marcar el alcance dependiente
como bloqueado/inconcluso y no declarar aprobada la integración.
