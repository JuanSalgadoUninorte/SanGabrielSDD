# Red Hospitalaria Metropolitana San Gabriel

## Información académica

- **Asignatura**: METODOLOGÍAS PARA EL DESARROLLO DE SOFTWARE
- **Autores**: Juan David Salgado Ariza y Deissy Yomara Gómez Puentes
- **Tipo de entrega**: análisis y diseño de arquitectura/proceso basado en
  prácticas de Spec Kit
- **Estado del proyecto**: especificación y planificación; implementación no
  iniciada

## Descripción del caso

La Red Hospitalaria Metropolitana San Gabriel es una entidad pública de alta
complejidad con dos sedes urbanas y cinco puntos satélites en municipios
aledaños. Atiende aproximadamente 4.000 citas diarias, con variación por
campañas de vacunación y picos imprevistos en urgencias. Los puntos satélites
operan con conectividad intermitente y dispositivos heterogéneos; las ventanas
de cambio dependen también de procesos administrativos y de contratación
pública.

La operación actual depende de un sistema hospitalario monolítico
on-premises. Su módulo de agenda limita la experiencia móvil y las
integraciones con facturación, mensajería y repositorio documental son
frágiles. La historia clínica electrónica (HCE) es provista externamente y
sus interfaces están sujetas a un acuerdo de niveles de servicio (ANS) y a
restricciones de exposición. También existen dependencias de autenticación
corporativa, pagos cuando aplican, mensajería SMS/WhatsApp y mesa de ayuda
clínica.

## Objetivo y alcance

Analizar y planificar, de forma incremental y gobernada por evidencia, tres
capacidades digitales prioritarias:

1. Agenda omnicanal de citas y procedimientos, mediante autoservicio web
   adaptable a móviles y asistencia de admisiones.
2. Teleconsulta sincrónica de audio/video con soporte documental.
3. Portal para que pacientes y representantes legales verificados, con
   autorización vigente y dentro de su alcance, consulten resultados de
   laboratorio validados y publicados.

SMS/WhatsApp se consideran canales de recordatorios, no de reserva o cambio
de citas en la primera versión. La agenda del monolito permanece como
autoridad para disponibilidad y reservas: una solicitud solo se confirma
después de su aceptación. El alcance no propone reemplazar la HCE ni
modernizar integralmente el monolito.

## Criterios de éxito

- Reducir al menos 30 % los tiempos de registro y admisión frente a una línea
  base validada y comparable.
- Reducir al menos 20 % relativo la tasa de inasistencia a citas frente a una
  línea base que considere categorías y estacionalidad.
- Elevar la satisfacción en canales digitales; el instrumento, la línea base,
  el periodo y la meta numérica se definirán en G2.
- Mantener disponibilidad de extremo a extremo de al menos 99,9 % por
  capacidad y sede urbana durante el horario crítico acordado. Una falla de
  dependencia cuenta como indisponibilidad si impide completar el recorrido.
- Evaluar junto con estos resultados lead time, frecuencia de despliegue,
  ejecuciones exitosas en CI, defectos críticos posintegración y resiliencia
  de integraciones.

## Enfoque y dirección arquitectónica

Se selecciona un enfoque ágil/híbrido: ciclos cortos, entregas verificables,
controles proporcionales al riesgo y puertas de calidad basadas en evidencia.
El plan compara este enfoque con uno predictivo y explicita la necesidad de
automatización, límites de trabajo en curso, control de deuda técnica y
trazabilidad contractual/regulatoria.

ADR-001 propone una capa de orquestación con servicios independientes en nube
pública, conectividad segura hacia el centro de datos, adaptadores aislados
hacia el monolito y la HCE, y procesamiento asincrónico cuando el flujo tolere
demora. La propuesta queda pendiente de validación y aprobación en G2. La
selección de proveedor, protocolos, presupuestos de latencia/carga y contratos
se hará con evidencia, sin asumir valores no medidos.

## Artefactos del proyecto

| Ruta | Contenido | Estado |
|---|---|---|
| `.specify/memory/constitution.md` | Principios de gobernanza y calidad del caso | Versión 1.0.0 |
| `specs/001-san-gabriel-capacidades/spec.md` | Alcance, historias, requisitos, criterios de éxito y aclaraciones | Borrador aclarado; cinco preguntas integradas |
| `specs/001-san-gabriel-capacidades/checklists/requirements.md` | Revisión de calidad de la especificación | 16 de 16 criterios marcados completos |
| `specs/001-san-gabriel-capacidades/plan.md` | Plan operativo, arquitectura propuesta, métricas, toggles, trazabilidad y gate G2 | Elaborado; sujeto a validación G2 |
| `specs/001-san-gabriel-capacidades/adr/ADR-001-cloud-orchestration.md` | Registro de decisión de arquitectura | Propuesta seleccionada; aprobación pendiente |
| `specs/001-san-gabriel-capacidades/research.md` | Decisiones, alternativas y condiciones técnicas pendientes | Síntesis del caso para G2 |
| `specs/001-san-gabriel-capacidades/data-model.md` | Entidades, fuentes de autoridad y estados | Modelo inicial |
| `specs/001-san-gabriel-capacidades/contracts/interface-boundaries.md` | Límites y contratos lógicos de integración | Pendiente de contratos y ANS verificables |
| `specs/001-san-gabriel-capacidades/quickstart.md` | Escenarios de validación para pruebas controladas | Guía para G2; aún no hay comandos de ejecución |

## Gate próxima: G2

G2 valida la dirección arquitectónica mediante una exploración técnica
acotada, en un entorno aislado y con datos sintéticos. Sus evidencias mínimas
incluyen ADR-001 revisado y aprobado, reporte del spike, mapa de dependencias,
matriz requisito-prueba preliminar, escenarios Dado–Cuando–Entonces, pruebas
de resiliencia y parámetros operativos acordados con operaciones y seguridad.

Quedan como entradas verificables de G2:

- Proceso para verificar, mantener y revocar autorizaciones de representantes.
- Criterios de accesibilidad y necesidades de localización.
- Presupuestos de latencia, carga, retraso de colas y dimensión de picos.
- Contratos, versiones, ANS y modos de falla de cada integración.
- Línea base y metas numéricas aún no especificadas, incluyendo satisfacción,
  lead time, frecuencia de despliegue y éxito en CI.

No se han iniciado implementaciones ni se autoriza exposición a pacientes por
el solo hecho de aprobar el plan. Las pruebas previas a producción deben usar
ambientes controlados y datos sintéticos o adecuadamente anonimizados; el
cuerpo de los entregables no contiene datos sensibles.

## Próximo paso

Completar G2 con los responsables clínicos, de operaciones, ingeniería,
seguridad y jurídico; aprobar o revisar ADR-001 según la evidencia del spike
y, una vez superado el gate, desglosar el trabajo en tareas con
`/speckit-tasks`.
