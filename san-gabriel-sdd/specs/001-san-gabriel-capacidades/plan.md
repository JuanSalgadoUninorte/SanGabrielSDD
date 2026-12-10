# Plan de implementación: Capacidades digitales integradas San Gabriel

**Rama**: `001-san-gabriel-capacidades` | **Fecha**: 2026-12-09 | **Especificación**: [spec.md](spec.md)

**Entrada**: aclaraciones y requisitos de [spec.md](spec.md)

## Resumen

Construir por incrementos una experiencia web adaptable a móviles para agenda,
teleconsulta sincrónica con documentos y resultados de laboratorio, más los
flujos asistidos por admisiones. La solución propuesta introduce una capa de
orquestación desacoplada en nube pública, conectada de forma segura al centro
de datos, con adaptadores hacia la agenda monolítica y la HCE y procesamiento
asincrónico donde no se requiera confirmación clínica inmediata.

La agenda del monolito conserva la autoridad de disponibilidad y reservas:
ningún canal comunica una reserva confirmada antes de recibir su aceptación.
La salida a pacientes depende de pruebas en ambientes controlados, evidencia
de privacidad y seguridad clínica, y gates proporcionales al riesgo. ADR-001
propone la arquitectura; su aprobación de avance queda condicionada a G2 y a
la evidencia del spike.

## Contexto técnico

**Lenguaje/versión**: No aplica a los artefactos de planificación. El runtime y
lenguajes de los servicios nuevos se deciden después de verificar estándares
hospitalarios, competencias del equipo, soporte del proveedor y contratación
en G2.

**Dependencias principales**: Módulo de agenda del monolito on-premises como
autoridad de reservas; HCE externa y su ANS de interfaces; facturación y
repositorio documental del legado; autenticación corporativa; pasarela de pago
cuando aplique; SMS/WhatsApp para recordatorios; servicio sincrónico de
audio/video por validar; mesa de ayuda clínica; conectividad segura con el
centro de datos.

**Almacenamiento**: El monolito conserva agenda y reservas; la HCE conserva los datos
clínicos que administra. La orquestación guarda solo el estado operacional
mínimo necesario para idempotencia, conciliación y auditoría. Tecnología,
retención, recuperación y residencia de esos datos se validan en G2 con
seguridad, jurídico y operaciones.

**Pruebas**: CI con pruebas unitarias, de contrato, integración y recorrido
completo; pruebas de concurrencia, latencia, interrupción y recuperación;
verificación de privacidad, control de acceso y seguridad clínica. Los
ambientes preproductivos usan datos sintéticos o adecuadamente anonimizados.
Las pruebas con proveedores usan entornos y credenciales de prueba aprobados.

**Plataforma objetivo**: Aplicación web adaptable a móviles y servicios de
orquestación en nube pública, con conectividad segura hacia el centro de datos.
Proveedor de nube, regiones, servicios administrados, dispositivos soportados
y diseño detallado de red se validan en G2 y contratación.

**Tipo de proyecto**: Capacidad digital distribuida: interfaz de paciente,
herramientas asistidas, servicios de orquestación, adaptadores de integración
y controles operativos.

**Objetivos de desempeño**: Disponibilidad de extremo a extremo de al menos 99,9 %
por capacidad y por sede urbana en horario crítico; reducción de al menos 30 %
en tiempos de registro/admisión y 20 % relativa en inasistencias. Presupuestos
de latencia, carga pico, retraso máximo de mensajes y metas de lead time,
frecuencia de despliegue y éxito en CI se acuerdan en G2 con línea base.

**Restricciones**: Protección de datos personales en Colombia, confidencialidad,
mínimo privilegio, trazabilidad de consentimientos, integridad clínica,
contratos y ANS externos, agenda monolítica como autoridad, ventanas de cambio
de contratación pública, 8 personas internas de ingeniería, conectividad
intermitente y dispositivos heterogéneos en 5 puntos satélites. Ninguna
prueba o liberación usa datos sensibles reales sin aprobación expresa y
controles adecuados.

**Escala y alcance**: 2 sedes urbanas, 5 puntos satélites y promedio aproximado de
4.000 citas diarias, con estacionalidad de vacunación y picos imprevistos en
urgencias. El promedio no equivale a carga pico; concurrencia, crecimiento,
límites por dependencia y dimensionamiento se miden y aprueban en G2.

## Contexto operativo y señal dominante

El hospital opera atención de alta complejidad con responsabilidades
asistenciales, administrativas, jurídicas y públicas. Participan dirección
médica, enfermería, admisiones, TI, seguridad de la información, jurídico,
atención al usuario, representantes de pacientes, seguridad de TI y el
proveedor externo de HCE. El equipo interno de desarrollo e integración tiene
8 personas. Las ventanas de contratación y cambio, la conectividad satélite y
la capacidad limitada del proveedor afectan el orden y duración de cada
incremento.

**Señal dominante**: riesgo regulatorio y clínico alto combinado con
dependencias externas y legado frágiles. La agenda on-premises no ofrece
interfaces modernas; sus integraciones punto a punto con facturación,
mensajería y documentos amplifican el impacto de cambios. La HCE tiene ANS
para interfaces, pero restricciones para exponer datos clínicos de forma
estable. Una falla de proveedor cuenta como indisponibilidad cuando impide al
paciente completar un recorrido crítico en una sede urbana.

Los siguientes puntos se registran como entradas verificables de G2, no como
valores asumidos:

| Punto diferido | Evidencia requerida en G2 | Responsable de validar |
|---|---|---|
| Verificación, alcance, vigencia, retiro y ciclo de vida de autorizaciones de representantes | Reglas de identidad/autoridad, fuentes aceptadas, estados y pruebas de acceso permitido/denegado | Jurídico, seguridad de TI y responsables clínicos |
| Accesibilidad y localización | Criterios de accesibilidad y necesidades lingüísticas aprobados; pruebas con usuarios representativos | Atención al usuario y representantes de pacientes |
| Latencia, carga y retraso de colas | Línea base y presupuestos por recorrido/dependencia; perfil de concurrencia y carga pico observada | Operaciones, ingeniería y proveedor pertinente |
| ANS y contratos de integraciones | Contrato/versión, límites, disponibilidad, ventanas, soporte y responsabilidades documentadas | Integración, jurídico, compras y proveedor |
| Dimensionamiento ante campañas y urgencias | Datos agregados de demanda, escenarios de pico y margen de capacidad aprobado | Operaciones clínicas e ingeniería |
| Metas sin valor en la consigna | Instrumento, línea base, periodo, responsable y meta para satisfacción digital, lead time, frecuencia de despliegue y ejecuciones exitosas en CI | Responsable de producto, ingeniería y atención al usuario |

Latencia, concurrencia, volumen pico, ANS de proveedores y satisfacción se
fijan solo con valores medidos o aprobados.

## Enfoque operativo y trade-offs

**Decisión**: Kanban con límites de WIP, clases de servicio y gates
proporcionales al riesgo, gobernado por evidencia. Entregar incrementos
pequeños, independientes y reversibles, con controles de arquitectura,
privacidad y seguridad clínica proporcionales al riesgo. Cada gate consume
evidencia verificable; no se producen documentos ni reuniones sin una
decisión o riesgo asociado. SDD/Spec Kit no es el método de gestión, sino la
práctica de ingeniería que produce la trazabilidad (constitución → spec →
plan → ADR → pruebas) y es compatible con Scrum o Kanban.

La primera tabla conserva el contraste predictivo vs. adaptativo como
contexto; la segunda compara los dos métodos candidatos.

| Aspecto | Plan-driven / predictivo | Kanban con límites de WIP, clases de servicio y gates proporcionales al riesgo |
|---|---|---|
| Trazabilidad y contratación | Favorece una línea base documental formal y alineación contractual/regulatoria inicial. | Mantiene matriz requisito-prueba, ADR, aprobaciones y evidencia por incremento; exige disciplina para que lo incremental siga siendo auditable. |
| Integraciones inciertas | Secuencia y alcance se fijan temprano; cambios tardíos en monolito, HCE o satélites pueden provocar retrabajo amplio. | Prueba contratos y fallas temprano en lotes acotados; adapta el alcance con base en resultados, respetando acuerdos y ventanas públicas. |
| Aprendizaje y riesgo | Descubrimientos suelen llegar después de inversión considerable. | Spikes limitados prueban hipótesis antes de escalar; la evidencia permite continuar, ajustar o detener. |
| Velocidad y coordinación | Hitos formales hacen visibles aprobaciones y dependencias, pero pueden elevar el tiempo de respuesta. | Reduce tamaño de lote y acelera retroalimentación; requiere coordinación explícita entre áreas y proveedores. |
| Control técnico | Baseline y diseño inicial pueden reducir cambios; aun así, un diseño equivocado puede consolidarse. | Automatización y revisión temprana limitan regresiones; sin control de deuda, WIP y límites de contexto puede crecer la erosión arquitectónica. |
| Riesgo y mitigación | Adecuado para compromisos fijos, dependencias conocidas y aprobación previa. | Adecuado para interfaces frágiles y requisitos que se validan progresivamente; no sustituye aprobación jurídica, clínica ni de seguridad. |

**Comparación de métodos: Scrum vs. Kanban con gates de riesgo**:

| Criterio situado | Scrum (sprints de 2 semanas) | Kanban con WIP, clases de servicio y gates |
|---|---|---|
| Cadencia vs. ventanas de contratación pública y del proveedor HCE | Las ventanas externas no coinciden con el sprint; el compromiso se rompe o se infla. | El trabajo entra cuando la ventana se abre; clase "fecha fija" para hitos de contratación. |
| Esperas externas | Ítems bloqueados por HCE o agenda dejan el sprint incompleto. | Bloqueo visible en el tablero; el WIP liberado se dedica a lo no bloqueado. |
| WIP con 8 personas | Implícito en la capacidad del sprint. | Explícito por columna; máximo un spike de alto riesgo activo. |
| Previsibilidad de fechas | Mayor para alcance estable (velocidad por sprint). | Probabilística a partir de lead time; menos apta para fechas contractuales cerradas. |
| Spikes acotados (≤ 5 días hábiles) | Deben encajar en el sprint o partirse. | Entran como ítem con límite de tiempo propio. |
| Costo de ceremonias para jurídico y clínica | Planning, review y retro recurrentes con áreas no técnicas. | Participan solo en gates proporcionales y revisión quincenal de métricas. |

**Reglas de flujo**:

- Cada incremento empieza con alcance, criterios de aceptación, riesgos y
  evidencia de salida acordados.
- Mantener como máximo un spike de integración de alto riesgo activo a la vez;
  no iniciar otro sobre la misma dependencia hasta cerrar la decisión del
  spike actual.
- Limitar WIP por equipo a la capacidad real disponible; fijar el valor en G2
  a partir de disponibilidad clínica, ventanas de proveedor y carga de
  contratación, y revisarlo con métricas de flujo.
- Clases de servicio: "expedito" para defectos críticos (salta la cola y
  respeta su propio límite de WIP), "fecha fija" para ventanas de
  contratación pública o del proveedor HCE, y "estándar" para el resto. Los
  ítems bloqueados por dependencias externas se marcan visiblemente y cuentan
  dentro del WIP.
- Revisión quincenal de métricas (lead time y defectos críticos
  posintegración) para sostener la retroalimentación sin cadencia de sprint.
- Integrar cambios pequeños con CI; revisar ADR y matriz requisito-prueba en
  los cambios que alteran límites, contratos o tratamiento de datos.
- No promover una liberación con defecto crítico, control de privacidad sin
  evidencia, riesgo clínico no aceptado o dependencia crítica sin responsable
  y mitigación.

## ADR-001: Orquestación desacoplada en nube pública

**Estado**: Decisión propuesta para aprobación en G2; no autoriza exposición a
pacientes ni producción antes de superar el gate.

**Contexto**: La agenda del monolito es la autoridad de reservas y no expone
interfaces modernas. La HCE externa limita interfaces clínicas; las
integraciones punto a punto son frágiles. Se requiere evolucionar agenda,
teleconsulta y resultados sin reemplazar fuentes institucionales ni
propagar acoplamiento a cada canal.

**Decisión propuesta**: Introducir una capa de orquestación en nube pública
formada por servicios independientes por capacidad, conectividad segura y
segmentada hacia el centro de datos, y adaptadores aislados para la agenda
monolítica, HCE y proveedores externos. Usar procesamiento asincrónico y
colas para notificaciones, actualizaciones y trabajo que admita consistencia
eventual. La creación o cambio de una reserva debe esperar la aceptación
explícita de la agenda monolítica; un mensaje encolado nunca equivale a
confirmación clínica. Mantener proveedores, protocolos y tecnologías
concretas pendientes de evidencia y contratación en G2.

**Alternativas evaluadas**:

| Alternativa | Beneficio | Motivo de selección/rechazo |
|---|---|---|
| Conectar cada canal directamente al monolito, HCE y proveedores | Menos componentes iniciales | Rechazada: replica acoplamiento punto a punto, credenciales y manejo de errores en cada canal. |
| Añadir todas las capacidades al monolito | Mantiene despliegue y datos próximos al sistema actual | No seleccionada: la agenda limita la experiencia móvil y el monolito carece de interfaces modernas; cambios clínicos amplían radio de impacto. No se descarta para correcciones internas necesarias. |
| Reemplazar ahora HCE y agenda por una nueva fuente maestra | Simplifica control futuro si la migración tuviera éxito | Fuera de alcance: alto riesgo clínico, contractual y de migración; contradice la autoridad de agenda acordada. |
| Orquestación cloud con servicios y adaptadores desacoplados | Permite aislar contratos, fallas y evolución de canales | Seleccionada como hipótesis arquitectónica; depende de G2, seguridad, ANS y spike exitoso. |

**Criterios de decisión**: autoridad del dato explícita; cero reservas
duplicadas o confirmaciones falsas en escenarios de falla; aislamiento de
credenciales y límites de confianza; minimización de datos clínicos en
mensajes; operación recuperable ante duplicados/reintentos; disponibilidad
de extremo a extremo por capacidad y sede; integración soportable por ANS y ventanas
públicas; reversibilidad y evidencia en CI.

**Consecuencias positivas**:

- Protege el monolito y la HCE de conexiones directas desde cada canal.
- Permite liberar agenda, teleconsulta y portal por etapas y aplicar cohortes
  controladas.
- Aísla reintentos, deduplicación, observabilidad y fallas de proveedor.
- Permite mantener el registro clínico y la reserva en sus fuentes
  institucionales.

**Consecuencias negativas y riesgos**:

- Agrega servicios, red, almacenamiento operativo, costos cloud y una nueva
  superficie que seguridad debe gobernar.
- Mensajería asincrónica puede duplicar, retrasar o reordenar eventos; exige
  idempotencia, conciliación, monitoreo de antigüedad y tratamiento explícito
  de mensajes no procesables.
- Una HCE o agenda sin contrato estable puede impedir completar el spike; no
  se simulará una integración exitosa con un stub como evidencia de contrato
  real.
- La disponibilidad de extremo a extremo hereda fallas de proveedores; contratos y
  mecanismos de degradación deben acordarse antes de comprometer SLO.
- Custodia, ubicación, acceso, retención y eliminación de datos cloud requieren
  aprobación de seguridad y jurídico antes de uso con información real.

**Métricas asociadas**: disponibilidad 99,9 % por capacidad/sede urbana;
reservas perdidas, duplicadas o confirmadas sin aceptación (umbral cero);
mensajes aceptados y no procesados; antigüedad y reintentos de cola; tiempo de
indicación de falla y recuperación comparado con presupuestos G2; ejecuciones
exitosas en CI; defectos críticos posintegración; lead time y frecuencia de
despliegue. Los presupuestos de tiempo y carga se fijan después de observar la
línea base y antes de aprobar el spike.

**Condición de aprobación**: G2 valida arquitectura, conectividad,
contratos/ANS y resultado del spike; registra decisión y responsables. Si el
spike contradice los criterios, se reabre ADR-001 y se elige ajustar o
detener; no se escala por inercia.

## Spike técnico controlado

**Hipótesis**: Una orquestación desacoplada con adaptadores y mensajería
controlada permite aislar latencia y fallas sin crear reservas falsas,
duplicadas ni perder trabajo aceptado, incluso al recuperar conectividad
intermitente.

**Alcance y duración**: Propuesta de máximo 5 días hábiles de trabajo efectivo
en un ambiente aislado, con datos sintéticos y contratos de prueba aprobados.
Esperas de proveedor se registran aparte y no extienden el spike
automáticamente. G2 confirma responsable, calendario, dependencias y acceso
antes de iniciar. No se conecta a producción ni se usan datos reales.

**Experimentos y umbrales de éxito**:

| Experimento | Métrica | Umbral de éxito |
|---|---|---|
| Agenda responde normalmente, tarde, con error o respuesta repetida | Reservas confirmadas sin aceptación del monolito; reservas duplicadas | Cero en todos los escenarios definidos; toda confirmación corresponde a aceptación única de agenda. |
| Cola interrumpida, reiniciada y recuperada | Mensajes aceptados perdidos; efectos funcionales duplicados; antigüedad de mensajes | Cero pérdida y cero efecto duplicado; antigüedad y retraso bajo presupuestos aprobados por operaciones en G2. |
| HCE/proveedor demora o se desconecta | Tiempo hasta comunicar estado seguro; p95 de recorrido frente al presupuesto | No presentar éxito falso; cumplir presupuesto T_fail y presupuesto de latencia aprobados antes de ejecutar. Si no existen, G2 no puede declarar éxito de latencia. |
| Punto satélite pierde y recupera conectividad | Solicitudes reconciliadas; confirmaciones inválidas; divergencia de agenda | Cero confirmaciones inválidas o reservas duplicadas; todas las solicitudes de prueba quedan reconciliadas o explícitamente pendientes/rechazadas. |
| Inspección de flujo de datos y registros | Datos sensibles en logs o mensajes no necesarios; accesos fuera de rol | Cero datos sensibles innecesarios y cero accesos no autorizados en los casos probados. |

El perfil de carga usa mediciones disponibles de campañas y urgencias; el
volumen y la concurrencia objetivo los aprueba operaciones en G2. El spike
reporta p50/p95 y máximos observados, pero no presenta el resultado como
garantía de producción si falta un presupuesto aprobado.

**Regla de decisión**:

- **Continuar**: todos los invariantes de integridad, privacidad y no-falsa
  confirmación pasan; límites de latencia/carga acordados se cumplen; y
  dependencias críticas tienen contrato/ANS y responsable.
- **Ajustar**: no hay pérdida, duplicación ni exposición de datos, pero un
  límite operativo o contrato requiere una modificación aislada y comprobable;
  registrar cambio, repetir casos afectados y actualizar ADR-001.
- **Detener**: existe reserva duplicada o falsa, pérdida de mensaje aceptado,
  acceso no autorizado, exposición de datos, dependencia sin contrato que
  impida el SLO, o no se pueden aprobar presupuestos antes de la prueba.
  Registrar evidencia y alternativa; no ampliar el alcance del spike para
  ocultar el fallo.

Entregables: protocolo y configuración de prueba; resultados crudos sin datos
personales; resumen de métricas; defectos y límites; riesgos residuales;
recomendación continuar/ajustar/detener; actualización de ADR-001.

## Inventario y política de feature toggles

Los cohortes y fechas calendario se registran en el ticket de liberación antes
de habilitar cada toggle; las condiciones siguientes no autorizan exposición
a pacientes por sí solas.

| Identificador | Propósito | Ámbito/servicio | Cohorte/exposición | Condición de retiro | Responsable |
|---|---|---|---|---|---|
| `agenda-web-booking` | Habilitar el flujo digital que solicita confirmación al monolito | Agenda/orquestación | Datos sintéticos, equipo interno, luego cohorte aprobada por operaciones | Retirar al completar el despliegue aprobado y cerrar la ruta de reversión temporal; registrar fecha límite antes de activarlo | Líder de integración |
| `reminders-sms-wa` | Activar recordatorios por canal permitido sin datos clínicos innecesarios | Notificaciones | Pruebas y pacientes con preferencia/base legal confirmada | Retirar si cambia el contrato/canal o al terminar la fase de despliegue gradual; fecha límite registrada antes de activarlo | Responsable de atención al usuario |
| `representative-portal-access` | Habilitar consultas de representantes verificados con autorización vigente | Identidad y portal | Solo cohortes verificadas y alcance aprobado por jurídico/seguridad | Retirar al consolidar la política de autorización como control estándar o si la verificación falla; fecha límite registrada antes de activarlo | Seguridad de TI |
| `teleconsult-live-session` | Habilitar audio/video y soporte documental tras validar el servicio | Teleconsulta | Prueba controlada; luego cohorte clínica aprobada | Retirar al cambiar/cerrar el servicio integrado o al finalizar el despliegue gradual; fecha límite registrada antes de activarlo | Responsable clínico de teleconsulta |
| `lab-results-patient-portal` | Habilitar resultados publicados para pacientes autorizados | Portal de laboratorio | Resultados sintéticos y cohortes habilitadas por operación clínica | Retirar al reemplazar la ruta de publicación o si falla integridad/permisos; fecha límite registrada antes de activarlo | Responsable de laboratorio |

**Política obligatoria**:

- Toggle nuevo requiere identificador, responsable por rol, propósito, cohorte,
  fecha de activación, condición y fecha límite de retiro, procedimiento de
  rollback y referencia al gate que autorizó su uso.
- Empieza desactivado; solo se activa después de CI, prueba de contrato y
  aprobación del gate correspondiente. La exposición a pacientes requiere
  G2 cerrado y gate de liberación.
- Revisar estado y fecha en cada gate de liberación. Un toggle vencido se
  desactiva y se convierte en acción correctiva; no se renueva sin decisión y
  nueva fecha registrada.
- Ningún toggle puede convertirse en control de seguridad permanente. Si se
  necesita un interruptor operativo de emergencia, se documenta como control
  de operación separado, con propietario, acceso y auditoría.
- Eliminar código, pruebas y configuración del toggle al cumplirse su
  condición; verificar que no queden rutas inactivas ni valores residuales.

## Trazabilidad, métricas y gates

| Criterio | Práctica | Evidencia verificable | Punto del flujo |
|---|---|---|---|
| Agenda autorizada y sin duplicados | Adaptador al monolito; idempotencia, conciliación y estado pendiente separado de confirmado | Pruebas de contrato/integración; casos Dado-Cuando-Entonces; cero confirmaciones falsas/duplicadas | Spike, CI, gate de integración |
| Consentimiento y mínimo privilegio | Verificar representante, alcance y vigencia; separar consentimiento de otras bases legales | Matriz de autorización, casos permitidos/denegados, auditoría con datos sintéticos | G2, pruebas de seguridad, gate de liberación |
| Resultado/teleconsulta íntegros | Restringir documentos/resultados publicados y sesión a participantes permitidos | Pruebas de estado/versiones, permisos y recuperación; revisión clínica | CI controlada, validación clínica |
| Continuidad y 99,9 % | Medir recorrido completo por capacidad y sede, contando dependencia caída si bloquea | Definición SLI/SLO, fuente, periodo, reportes de disponibilidad y pruebas de fallas | G2, observabilidad, gate operativo |
| Integraciones frágiles | Contratos versionados, adaptadores aislados, reintento idempotente y evidencia de ANS | Inventario de interfaces, contrato/ANS, resultados de spike, alertas y conciliación | G2, cambio de contrato, CI |
| Reducción de admisión ≥30 % y no-shows ≥20 % relativo | Baseline comparable, seguimiento por tipo de atención/sede y ajuste de estacionalidad | Datos agregados aprobados, definiciones de inicio/fin, análisis de periodos equivalentes | Baseline, incremento y evaluación de resultado |
| Flujo y calidad equilibrados | Revisar lead time y frecuencia junto con CI, defectos críticos y disponibilidad | Tablero/registro con definición, fuente, periodo, responsable, línea base y meta | Cada ciclo y gate de liberación |
| Toggle temporal y reversible | Toggle desactivado por defecto con responsable, cohorte, fecha y condición de retiro | Inventario vigente, decisión de gate y evidencia de retirada | Antes de habilitar, cada release y cierre |

| Métrica | Definición y fuente | Objetivo/umbral | Responsable y cadencia |
|---|---|---|---|
| Tiempo de registro/admisión | Línea base comparable desde inicio del proceso de registro acordado hasta admisión completada; fuente operacional aprobada | Reducir ≥30 % frente a baseline validado | Operaciones/admisiones; periodos equivalentes |
| No-shows | Inasistencias / citas elegibles según definición aprobada, comparadas por categoría y estacionalidad | Reducir ≥20 % relativo; no 20 puntos porcentuales | Operaciones clínicas; periodo acordado en G2 |
| Satisfacción digital | Instrumento consistente y medición de canales definidos | Aumentar respecto de baseline; meta numérica aprobada en G2 | Atención al usuario; cadencia acordada |
| Lead time | Tiempo desde compromiso de trabajo acordado hasta disponibilidad de incremento verificado | Baseline y meta numérica aprobados en G2; reportar por incremento | Ingeniería; cada ciclo |
| Frecuencia de despliegue | Liberaciones que superan gates por periodo acordado | Baseline y meta aprobados en G2; nunca premiar despliegue sin calidad | Ingeniería/operaciones; cada periodo |
| Ejecuciones exitosas en CI | Ejecuciones aprobadas / ejecuciones completas por conjunto de pruebas identificado | Baseline, alcance y umbral aprobados en G2; evidencia accesible antes de gate | Ingeniería; cada cambio y gate |
| Defectos críticos posintegración | Defectos de severidad crítica encontrados tras integrar dependencias | Cero abiertos al liberar; medir encontrados por periodo y tendencia | Ingeniería, seguridad y responsable clínico; cada integración |
| Disponibilidad de extremo a extremo | Recorrido de cada capacidad que concluye correctamente por sede urbana; fallas de dependencia que bloquean cuentan como no disponible | ≥99,9 % en horario crítico por capacidad y sede; horario/periodo/sonda aprobados en G2 | Operaciones y seguridad; periodo aprobado |
| Resiliencia de cola y fallas | Pérdidas, efectos duplicados, retraso y tiempo de recuperación en pruebas controladas | Cero pérdidas/efectos duplicados; presupuestos de tiempo/carga definidos en G2 | Integración/operaciones; spike y pruebas de recuperación |

Los criterios de medición deben conservar fuente, periodo, responsable, línea base,
meta y supuestos. Lead time y frecuencia no se optimizan aislados de calidad,
seguridad clínica ni cumplimiento.

**Pareja principal de métricas acopladas**: lead time (flujo/valor) y
defectos críticos posintegración (calidad/defecto); las demás métricas de la
tabla son de soporte. Referencia para lectura: lead time ≤ 10 días hábiles
por incremento, marcado como *Supuesto ilustrativo (pendiente de baseline en
G2)*, no como meta aprobada; cero defectos críticos abiertos al liberar ya es
exigencia de SC-006. Se revisan juntas en la revisión quincenal de métricas.

| Lead time | Defectos críticos | Lectura | Acción |
|---|---|---|---|
| ↓ | ↓ | Flujo sano: el incremento sale antes sin degradar calidad. | Mantener WIP; evaluar ampliar cohorte solo con gate de liberación. |
| ↓ | ↑ | Velocidad comprada con calidad. | Endurecer gate, bajar WIP y analizar causa raíz antes de iniciar trabajo nuevo. |
| ↑ | ↓ | Calidad sostenida, pero flujo frenado por esperas externas o gates sobredimensionados. | Revisar bloqueos por dependencia y clases de servicio; escalar con proveedor/contratación; ajustar proporcionalidad del gate. |
| ↑ | ↑ | Deterioro del sistema: más espera y más fallas. | Dejar de iniciar trabajo, concentrar al equipo en defectos y revisar ADR-001 y contratos de integración. |

## Gate próxima G2: arquitectura validada / exploración técnica acotada

**Objetivo**: confirmar que la arquitectura propuesta es segura,
contractualmente viable, observable y reversible antes de ampliar desarrollo o
exponer flujos a pacientes.

**Evidencias mínimas (3)**:

1. ADR-001 revisado y aprobado por ingeniería, seguridad de TI, responsables
   clínicos y jurídico.
2. Reporte del spike con hipótesis, umbrales firmados antes de ejecutar,
   resultados y decisión continuar/ajustar/detener.
3. Matriz requisito-prueba preliminar que cubra privacidad, consentimiento,
   disponibilidad, consistencia clínica e integraciones.

**Evidencias complementarias**:

- Mapa de contexto y dependencias con propietario, contrato/versión, ANS
  conocidos, ventanas de cambio, límites de confianza, modos de falla y
  contacto de escalamiento para monolito/agenda, HCE, facturación,
  repositorio documental, mensajería, autenticación, pagos, mesa de ayuda
  clínica y el servicio de audio/video para teleconsulta si aplica.
- Comparación documentada de alternativas de arquitectura y decisiones
  diferidas identificadas con responsable, evidencia, criterio de
  reversibilidad y condición para reabrir ADR-001.
- Alcance técnico del spike: conectividad segura con el centro de datos,
  capacidades y límites de las interfaces de HCE/legado, exposición de
  interfaces de programación de aplicaciones (API), tratamiento de
  latencia/falla, comportamiento de mensajería o colas asincrónicas si se
  evalúan y viabilidad del servicio de audio/video; el reporte incluye
  alcance, duración efectiva, uso de datos sintéticos, límites observados,
  defectos y recomendación, sin presuponer la alternativa seleccionada.
- Escenarios Dado–Cuando–Entonces ligados a pruebas controladas de alta
  latencia, indisponibilidad, respuesta repetida, recuperación, autorización
  ausente/revocada, SMS/WhatsApp fallido, interrupción de teleconsulta,
  resultado no publicado y conectividad satélite intermitente, con resultados
  y defectos registrados; extensión de la matriz a accesibilidad,
  notificaciones y estados degradados.
- Flujos y control de datos de agenda, consentimiento, teleconsulta y
  resultados: clasificación, mínimo de datos, reglas de acceso, base legal
  aplicable, flujos transfronterizos si aplican, tratamiento en colas,
  auditoría y aprobación de jurídico/seguridad para la opción cloud propuesta.
- Parámetros operativos aprobados por operaciones y seguridad: línea base,
  definición, fuente, periodo, responsable y metas propuestas para métricas de
  operación, flujo/entrega y calidad/estabilidad (incluida disponibilidad
  urbana de al menos 99,9 % por capacidad y sede), presupuestos de latencia y
  retraso de colas, perfil de carga pico, límites de acceso y retención y
  umbrales de CI. Si aún no hay medición, se registra baseline pendiente,
  responsable, método y fecha de decisión.
- Registro priorizado de riesgos con responsable, mitigación, evidencia
  pendiente, fecha de revisión y criterio de aceptación, incluyendo
  regulación, seguridad clínica, proveedor HCE, legado, APIs, colas, sedes
  satélites, coordinación entre áreas y contratación pública. Ningún acceso de
  pacientes ni uso de datos reales se autoriza por aprobar G2.

**Criterio de salida**: evidencia reproducible para los invariantes de
integridad, no duplicación, autorización, privacidad y continuidad; ADR-001
aprobado o revisado con alternativa; y todos los umbrales pendientes asignados
a responsables antes de ejecutar pruebas que dependan de ellos. Un fallo de
integridad, privacidad, seguridad clínica o dependencia sin contrato bloquea
la aprobación.

## Fases de entrega después de G2

| Fase | Entrega incremental | Gate / condición |
|---|---|---|
| G2 | ADR-001, reporte del spike y matriz preliminar (mínimas); mapa de dependencias y baseline (complementarias) | Aprobar solo con las tres evidencias mínimas y el criterio de salida |
| Fundación de integración | Conectividad, identidad de servicio, auditoría, adaptador de agenda y CI de contratos | Prueba de aceptación monolito; no registrar reserva fuera de fuente autorizada |
| Agenda y recordatorios | Búsqueda/reserva/cambios web y asistencia de admisiones; SMS/WhatsApp solo como recordatorio | No-falsa confirmación, privacidad y conciliación demostradas |
| Acceso y teleconsulta | Representantes legales verificados, sesión sincrónica y documentos autorizados | Servicio aprobado por G2; permisos, interrupción y auditabilidad demostrados |
| Portal de laboratorio | Mostrar resultados validados/publicados y correcciones | Integridad/versión y autorización confirmadas por responsables clínicos |
| Ampliación y optimización | Cohortes y sedes según evidencia, picos y evaluación operativa | Cumplir SLO por sitio/capacidad y revisar beneficios medidos |

Las fechas de cada fase se acuerdan con contratación pública, operaciones y
proveedores; no se infieren del tamaño del equipo ni de un calendario de
desarrollo idealizado.

## Estructura del proyecto

### Documentación (esta funcionalidad)

```text
specs/001-san-gabriel-capacidades/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── matriz-trazabilidad.md
├── contracts/
│   └── interface-boundaries.md
└── adr/
    └── ADR-001-cloud-orchestration.md
```

### Código fuente (estructura lógica objetivo; no se crea en esta fase)

```text
patient-web/
admission-workflows/
orchestration/
├── agenda/
├── consent-access/
├── teleconsultation/
├── lab-results/
└── notifications/
adapters/
├── monolith-agenda/
├── ehr/
└── external-providers/
tests/
├── contract/
├── integration/
├── resilience/
└── privacy-clinical-safety/
```

**Decisión de estructura**: Mantener límites lógicos por capacidad y adaptadores
por sistema externo. El árbol no describe directorios existentes ni obliga a
separar repositorios; la distribución física se decide después de G2 y de
revisar capacidades reales del equipo.

## Verificación constitucional

*Resultado: aprobada para planificación. Este plan no autoriza por sí solo
exposición a pacientes ni despliegue productivo; se verifica de nuevo después
de G2 y antes de cada liberación.*

| Principio constitucional | Comprobación en este plan | Estado |
|---|---|---|
| Cumplimiento, confidencialidad y seguridad clínica | Control de acceso y consentimientos, uso de datos sintéticos, revisión jurídica/clínica y disponibilidad urbana de extremo a extremo | Cumple con gate |
| Entrega con Kanban y gates proporcionales, gobernada por evidencia | Lotes pequeños, WIP explícito, clases de servicio, CI, criterios de salida y gate G2 | Cumple |
| Reversibilidad y desacoplamiento | Adaptadores, colas donde son seguras, autoridad del monolito, toggles con retiro y spike antes de escalar | Cumple con validación G2 |
| Trazabilidad y métricas acopladas | ADR, matriz requisito-prueba y métricas de flujo, calidad, clínica y disponibilidad | Cumple |
| Rigor académico y manejo responsable de información | Distingue hechos, propuestas y pendientes; no contiene datos sensibles ni enlaces externos | Cumple |

**Revisión posterior al diseño**: Las decisiones de proveedor, protocolos,
almacenamiento, residencia, presupuestos de latencia/carga y ciclo de vida de
autorizaciones permanecen bajo control de G2. La aprobación de ADR-001 no
exime de revisar seguridad, clínica, jurídico ni contratación.

## Seguimiento de complejidad

No hay excepción a la constitución. La capa de orquestación y los adaptadores
añaden complejidad deliberada para aislar dependencias frágiles; G2 debe
demostrar que esa complejidad reduce riesgo y puede operarse por el equipo de
8 personas. No se propone reemplazar la HCE ni el monolito.
