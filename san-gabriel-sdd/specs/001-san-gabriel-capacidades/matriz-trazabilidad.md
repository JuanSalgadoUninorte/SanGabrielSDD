# Matriz de trazabilidad requisito-prueba (preliminar)

**Estado**: preliminar, evidencia mínima n.º 3 de la gate G2  
**Fecha**: 2026-12-09  
**Especificación relacionada**: [spec.md](spec.md)

## Propósito y alcance

La matriz enlaza cada requisito funcional (FR) y de calidad (QR) de la
especificación con su criterio de aceptación, la prueba controlada que lo
verifica, el experimento del spike que lo pone a prueba, la métrica con su
umbral y la decisión o principio que lo justifica. Es preliminar: G2 la revisa
junto con los umbrales pendientes y la completa con los resultados del
spike.

## Convenciones

| Código | Significado | Fuente |
|---|---|---|
| HU*n*-*m* | Historia de usuario *n*, escenario de aceptación *m* (Dado–Cuando–Entonces) | [spec.md](spec.md) |
| SC-*nnn* | Criterio de éxito medible | [spec.md](spec.md) |
| QS*n* | Escenario *n* de la guía de validación: 1 reserva autorizada, 2 demora o caída de agenda, 3 recordatorio, 4 representante, 5 teleconsulta, 6 resultado, 7 satélite, 8 cola y recuperación | [quickstart.md](quickstart.md) |
| E*n* | Experimento *n* del spike: E1 agenda normal, tarde, con error o repetida; E2 cola interrumpida y recuperada; E3 HCE o proveedor con demora o desconexión; E4 satélite sin conectividad; E5 inspección de datos y registros | [plan.md](plan.md), "Spike técnico controlado" |
| ADR-001 | Orquestación desacoplada con adaptadores y agenda como autoridad | [ADR-001](adr/ADR-001-cloud-orchestration.md) |
| P-I a P-V | Principios de la constitución | [constitution.md](../../.specify/memory/constitution.md) |

Estado de cobertura: **Cubierto** = hay aceptación, prueba y métrica;
**Parcial** = falta uno de los tres o el umbral está pendiente de G2;
**Documental** = se verifica con un artefacto o una aprobación, no con una
prueba ejecutable.

## Requisitos funcionales

| Req. | Qué exige | Aceptación | Prueba | Spike | Métrica y umbral | Decisión o principio | Estado |
|---|---|---|---|---|---|---|---|
| FR-001 | Buscar citas y procedimientos por servicio, sede y disponibilidad | HU1-1 | QS1 | E1 (respuesta normal) | Disponibilidad de extremo a extremo ≥ 99,9 % por capacidad y sede | ADR-001: agenda como autoridad | Cubierto |
| FR-002 | Reservar, cancelar y reprogramar desde web y admisiones con estado consistente | HU1-1, HU1-2 | QS1 | E1 | Reservas duplicadas = 0 | ADR-001 | Cubierto |
| FR-003 | No presentar una reserva como confirmada sin aceptación de la agenda | HU1-1, HU1-4 | QS2 | E1 | Confirmaciones sin aceptación = 0 | ADR-001: la cola no equivale a confirmación | Cubierto |
| FR-004 | Prevenir duplicados y conservar evidencia para conciliar | HU1-4 | QS2, QS8 | E1, E2 | Reservas duplicadas = 0; efectos de negocio duplicados = 0 | ADR-001: clave de idempotencia y conciliación | Cubierto |
| FR-005 | Recordatorios SMS/WhatsApp con permiso, registro del resultado y sin datos clínicos innecesarios | HU1-3 | QS3 | E5 | Datos sensibles innecesarios en mensajes = 0; resultado de cada envío registrado | ADR-001: asincronía solo para tareas tolerantes a demora | Cubierto |
| FR-006 | Registrar, consultar, modificar y retirar consentimientos con trazabilidad | HU2-1, HU2-2 | Prueba independiente de HU2; sin escenario propio en quickstart | E5 | Tratamientos ejecutados sin consentimiento exigible = 0 (umbral por aprobar en G2) | P-I | Parcial |
| FR-007 | Control de acceso por identidad, rol, autorización vigente y propósito | HU2-3, HU4-3 | QS4 | E5 | Accesos no autorizados = 0 | P-I | Cubierto |
| FR-008 | Teleconsulta sincrónica de audio/video con documentos solo para participantes autorizados | HU3-1, HU3-2 | QS5 | Alcance técnico del spike: viabilidad del servicio de audio/video | Accesos fuera de rol = 0; servicio por validar en G2 | [research.md](research.md): sin proveedor preseleccionado | Parcial |
| FR-009 | Mostrar solo resultados validados y publicados e identificar correcciones | HU4-1, HU4-2, HU4-3 | QS6 | E5 | Pruebas de estado y versión aprobadas; umbral numérico por definir en G2 | P-I; revisión clínica | Parcial |
| FR-010 | Registrar cambios, accesos, autorizaciones, consentimientos y notificaciones para auditoría | HU2-1, HU2-2, HU2-3 | QS3, QS4 | E5 | Toda denegación y todo acceso a información protegida quedan registrados | P-I, P-IV | Cubierto |
| FR-011 | Minimizar datos por flujo y proteger confidencialidad e integridad | HU1-3 | QS3 | E5 | Datos sensibles innecesarios en registros o mensajes = 0 | [research.md](research.md): límites de datos | Cubierto |
| FR-012 | Ante falla o latencia, informar el estado real y permitir conciliación segura | HU1-4, HU1-5, HU3-2 | QS2, QS5, QS7 | E3, E4 | Éxitos falsos = 0; tiempo hasta estado seguro dentro del presupuesto aprobado en G2 | ADR-001 | Parcial (presupuesto pendiente) |
| FR-013 | Identificar y gestionar las dependencias externas | Casos límite de [spec.md](spec.md) | Mapa de dependencias (evidencia complementaria de G2) | E3 | Toda dependencia crítica con contrato, ANS y responsable | [Contratos de integración](contracts/interface-boundaries.md); P-III | Documental |
| FR-014 | Demostrar pruebas en ambientes controlados antes de exponer a pacientes, sin datos reales | SC-007 | QS1 a QS8 (prerrequisitos de [quickstart.md](quickstart.md)) | E1 a E5 | Escenarios de aceptación aprobados en ambiente controlado | P-I | Cubierto |
| FR-015 | Mantener matriz requisito-prueba, evidencia de CI y registro de defectos críticos | SC-005, SC-006 | Este documento; ejecuciones de CI | No aplica | Defectos críticos posintegración abiertos al liberar = 0; umbral de CI por aprobar en G2 | P-IV | Parcial |
| FR-016 | Respaldar cada decisión con evidencia y ADR, y mantener trazabilidad | No aplica | Este documento; ADR-001 | Todos | ADR-001 aprobado en G2 | P-IV | Documental |
| FR-017 | Respetar ventanas de cambio, aprobaciones y coordinación con contratación y proveedores | Casos límite de [spec.md](spec.md) | No aplica | No aplica | Lead time por incremento; clase de servicio "fecha fija" | P-II: Kanban con gates | Documental |

## Requisitos de calidad, seguridad e integración

| Req. | Qué exige | Aceptación | Prueba | Spike | Métrica y umbral | Decisión o principio | Estado |
|---|---|---|---|---|---|---|---|
| QR-001 | Disponibilidad ≥ 99,9 % por capacidad y sede urbana, de extremo a extremo | SC-004 | QS2 | E3 | ≥ 99,9 % en horario crítico; horario, periodo y fuente por acordar en G2 | ADR-001: punto de compensación consistencia vs. disponibilidad | Parcial (medición por acordar) |
| QR-002 | Continuidad satélite sin perder confidencialidad, integridad ni claridad de estado | HU1-5 | QS7 | E4 | Confirmaciones inválidas = 0; solicitudes reconciliadas o explícitamente pendientes | ADR-001 | Cubierto |
| QR-003 | Integraciones con responsables, contratos y comportamiento verificable ante fallas | HU1-4 | QS8 | E2, E3 | Pérdida de mensajes aceptados = 0; pruebas de contrato aprobadas en CI | [Contratos de integración](contracts/interface-boundaries.md); P-III | Cubierto |
| QR-004 | Cumplir la normativa colombiana de datos personales y de información en salud | HU2-1, HU2-3 | QS4 | E5 | Obligaciones aplicables con evidencia antes de liberar (SC-006) | P-I; validación de jurídico, seguridad y responsables clínicos | Documental |
| QR-005 | Acoplar métricas de flujo y de calidad con definición, fuente, periodo y meta | SC-005, SC-006 | Revisión quincenal de métricas | No aplica | Lead time y defectos críticos posintegración, leídos juntos | P-IV; [README](../../../README.md), sección 4 | Cubierto |

## Brechas para cerrar antes de G2

1. **FR-006, consentimiento**: no hay escenario propio en
   [quickstart.md](quickstart.md). Hace falta uno con consentimiento vigente,
   ausente y retirado, como pide la prueba independiente de HU2.
2. **FR-008 y FR-009, teleconsulta y resultados**: falta definir el servicio
   de audio/video y un umbral explícito para resultados no publicados
   visibles; ambos quedan para G2.
3. **FR-012, FR-015 y QR-001, umbrales**: el presupuesto de tiempo hasta
   estado seguro, el umbral de CI y las reglas de medición de disponibilidad
   deben aprobarse en G2 antes de ejecutar las pruebas que dependen de ellos.
4. **Requisitos documentales** (FR-013, FR-016, FR-017 y QR-004): se cierran
   con artefactos y aprobaciones, no con pruebas automatizadas; su evidencia
   es el mapa de dependencias, ADR-001 aprobado y la validación jurídica.
