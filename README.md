# Red Hospitalaria Metropolitana San Gabriel: selección de método y gobierno por evidencia

- **Asignatura**: Metodologías para el Desarrollo de Software, Actividad Sumativa de la Unidad 2
- **Autores**: Deissy Gómez Puentes y Juan Salgado Ariza
- **Estado**: especificación y planificación con Spec Kit; implementación no iniciada

Esta entrega justifica qué método de gestión conviene al caso San Gabriel,
qué trade-offs se aceptan, cómo se medirá con una pareja de métricas acopladas
y qué evidencia exige la próxima gate (G2). Los artefactos de Spec Kit del
repositorio respaldan cada afirmación mediante enlaces relativos.

## Cómo leer esta entrega en 10 minutos

1. Este README completo (5 min): señal dominante, comparación, selección,
   métricas, gate y trazabilidad.
2. [Constitución](san-gabriel-sdd/.specify/memory/constitution.md): principios I (cumplimiento) y IV (métricas acopladas).
3. [spec.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/spec.md): FR-003, FR-007, historias 1 y 2 y sección "Próxima gate: G2".
4. [plan.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/plan.md): "Enfoque operativo y trade-offs", "Spike técnico controlado" y "Trazabilidad, métricas y gates".
5. [Matriz de trazabilidad](san-gabriel-sdd/specs/001-san-gabriel-capacidades/matriz-trazabilidad.md): cobertura de cada requisito y brechas abiertas.
6. [ADR-001](san-gabriel-sdd/specs/001-san-gabriel-capacidades/adr/ADR-001-cloud-orchestration.md): vista de contexto, tácticas y escenarios de atributos de calidad; y [quickstart.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/quickstart.md), escenarios 2 y 4.

| Criterio de la rúbrica | Sección de este README |
|---|---|
| 1. Encaje contextual y razonamiento comparativo | Señal dominante; Comparación de dos métodos |
| 2. Selección justificada y trade-offs asumidos | Selección justificada |
| 3. Evidencia mínima y métrica en pareja | Pareja de métricas acopladas; Trazabilidad de punta a punta |
| 4. Gate próxima y trazabilidad | Gate próxima G2; Trazabilidad de punta a punta |
| 5. Forma | Todo el documento; Referencias |

## 1. Señal dominante

El rasgo que domina el caso es un **riesgo regulatorio y clínico alto
combinado con dependencias externas y legado frágiles**. La red atiende
alrededor de 4.000 citas diarias con información de salud protegida; una
reserva confirmada falsamente o un resultado visto por quien no corresponde
son fallas clínicas y legales, no simples defectos. Al mismo tiempo, la agenda
del monolito no ofrece interfaces modernas, sus integraciones punto a punto
son frágiles y el proveedor de la historia clínica electrónica (HCE) limita
la exposición estable de datos.

**Efecto en la arquitectura.** La señal obliga a aislar lo frágil y a no
duplicar autoridades. Por eso [ADR-001](san-gabriel-sdd/specs/001-san-gabriel-capacidades/adr/ADR-001-cloud-orchestration.md)
propone una capa de orquestación con adaptadores por sistema externo, de modo
que ningún canal se conecte directamente al monolito o a la HCE. La agenda del
monolito sigue siendo la única autoridad de disponibilidad y reservas: ningún
canal comunica una reserva confirmada sin su aceptación (FR-003). Las colas se
usan solo donde no hay confirmación clínica, como recordatorios y
conciliación; un mensaje encolado nunca equivale a una reserva. El punto de
compensación es explícito: en reservas se privilegia la consistencia sobre la
disponibilidad, y se acepta que una caída de la agenda impida confirmar y
cuente contra el 99,9 % del recorrido.

**Efecto en el flujo.** La misma señal determina cómo avanza el trabajo. Las
dudas sobre interfaces se resuelven con spikes acotados de máximo cinco días
hábiles, con umbrales firmados antes de ejecutar. Los gates se dimensionan
según el riesgo: un cambio de contrato con la HCE exige más evidencia que un
ajuste visual. El ritmo no lo fija el equipo, sino las ventanas de cambio de
la contratación pública y la capacidad limitada del proveedor HCE. Con un
equipo interno de ocho personas, cada espera externa inmoviliza una fracción
importante de la capacidad, por lo que el trabajo en curso debe ser visible y
limitado.

## 2. Comparación de dos métodos: Scrum vs. Kanban con gates de riesgo

Boehm y Turner (2004) sostienen que, en contextos con alta criticidad y
regulación, conviene combinar agilidad con la disciplina justa que el riesgo
exige, en lugar de elegir un extremo. La pregunta no es, entonces, ágil o
predictivo, sino qué método ágil absorbe mejor la disciplina regulatoria y
las esperas externas de San Gabriel. La comparación se hace entre Scrum y
Kanban con gates de riesgo, situada en las restricciones del caso.

| Criterio situado en el caso | Scrum (sprints de 2 semanas) | Kanban con WIP, clases de servicio y gates |
|---|---|---|
| Cadencia vs. ventanas de cambio de contratación pública y del proveedor HCE | Las ventanas externas no coinciden con el sprint: el compromiso se rompe o se infla con holgura. | El trabajo entra cuando la ventana se abre; la clase "fecha fija" protege los hitos de contratación. |
| Manejo de esperas externas | Un ítem bloqueado por la HCE o la agenda deja el sprint incompleto y distorsiona la velocidad. | El bloqueo queda visible en el tablero, cuenta dentro del WIP y la capacidad se dirige a lo no bloqueado. |
| Límite de WIP con 8 personas | Implícito en la capacidad comprometida del sprint; no limita spikes paralelos. | Explícito por columna; el plan ya fija un solo spike de integración de alto riesgo activo a la vez. |
| Previsibilidad de fechas | Mayor cuando el alcance es estable: la velocidad permite proyectar. | Probabilística, basada en lead time; menos apta para fechas contractuales cerradas. |
| Ajuste a spikes de duración acotada | El spike de cinco días debe encajar en el sprint o partirse. | El spike entra como ítem con su propio límite de tiempo y decisión continuar/ajustar/detener. |
| Costo de ceremonias para áreas no técnicas (jurídico, clínica) | Planning, review y retrospectiva cada dos semanas, aunque no haya decisión que tomar. | Jurídico y clínica participan en gates proporcionales y en la revisión quincenal de métricas. |

**SDD/Spec Kit no es el método de gestión.** Spec Kit es la práctica de
ingeniería que produce la trazabilidad (constitución → spec → plan → ADR →
pruebas). Define qué se construye y con qué evidencia, pero no cómo se
organiza el trabajo en el tiempo. Funciona igual con Scrum o con Kanban; la
elección entre ambos depende de las restricciones de flujo, no de la práctica
de especificación.

## 3. Selección justificada

Se selecciona **Kanban con límites de WIP, clases de servicio y gates
proporcionales al riesgo**. Anderson (2010) plantea Kanban como un método de
cambio evolutivo que parte del proceso existente, hace visible el trabajo y
limita el trabajo en curso; esto encaja con una entidad pública que no puede
reorganizar de inmediato a jurídico, clínica ni contratación. Las clases de
servicio son tres: **expedito** para defectos críticos, que salta la cola con
su propio límite; **fecha fija** para ventanas de contratación pública o del
proveedor HCE; y **estándar** para el resto.

**Qué mejora**

1. Las esperas de la HCE y de la agenda dejan de ocultarse dentro de un sprint
   fallido: el bloqueo es visible y se puede escalar con el proveedor.
2. El límite de un spike de alto riesgo activo protege a las ocho personas del
   equipo de abrir frentes paralelos contra la misma dependencia frágil.
3. Los defectos críticos que afectan a pacientes entran por la clase expedita
   sin esperar al fin de una iteración, lo que acelera la contención de un
   riesgo clínico.

**Límites que aceptamos.** Aceptamos una menor previsibilidad de fechas
comprometidas frente a la contratación pública, que suele pedir hitos
cerrados; la mitigamos con pronósticos basados en lead time y con la clase
"fecha fija". Aceptamos depender de la disciplina del equipo para mantener
actualizados la matriz requisito-prueba y el ADR, porque ninguna ceremonia lo
fuerza. Aceptamos el costo de coordinar a jurídico y clínica en cada gate.
Por último, sin cadencia fija existe el riesgo de perder el ritmo de
retroalimentación; lo mitigamos con una revisión quincenal de métricas.

**Cuándo cambiaríamos de método.** Evaluaríamos Scrum con sprints de dos
semanas si se cumplen dos condiciones verificables: los contratos y ANS de la
agenda y de la HCE quedan firmados y sin cambios durante dos revisiones
quincenales consecutivas, sin ítems bloqueados por dependencias externas; y
el alcance del siguiente tramo queda fijado por contrato.

## 4. Pareja de métricas acopladas

Forsgren et al. (2018) muestran que el desempeño de entrega se
entiende al medir juntas la velocidad y la estabilidad: optimizar una sola
produce incentivos perversos. Por eso esta entrega fija una pareja principal:

- **Flujo/valor: lead time**, definido en [plan.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/plan.md)
  como el tiempo desde el compromiso de trabajo acordado hasta la
  disponibilidad del incremento verificado; lo reporta ingeniería en cada
  ciclo.
- **Calidad/defecto: defectos críticos posintegración**, es decir, defectos de
  severidad crítica encontrados tras integrar dependencias; los reportan
  ingeniería, seguridad y el responsable clínico en cada integración.

Valores de referencia para interpretar la pareja:

- Lead time ≤ 10 días hábiles por incremento. *Supuesto ilustrativo
  (pendiente de baseline en G2).*
- 0 defectos críticos abiertos al liberar. Este umbral no es un supuesto: ya
  lo exigen SC-006 y la constitución. Lo que queda como *Supuesto ilustrativo
  (pendiente de baseline en G2)* es la tendencia esperada de defectos
  encontrados por periodo.

**Lectura prevista** (se revisa en la revisión quincenal):

| Lead time | Defectos críticos | Lectura | Acción |
|---|---|---|---|
| ↓ | ↓ | Flujo sano: el incremento sale antes sin degradar calidad. | Mantener WIP; ampliar cohortes solo con gate de liberación. |
| ↓ | ↑ | Velocidad comprada con calidad. | Endurecer el gate, bajar WIP y analizar causa raíz antes de iniciar trabajo nuevo. |
| ↑ | ↓ | Calidad sostenida, pero flujo frenado por esperas externas o gates sobredimensionados. | Revisar bloqueos y clases de servicio; escalar con proveedor o contratación; ajustar la proporcionalidad del gate. |
| ↑ | ↑ | Deterioro del sistema: más espera y más fallas. | Dejar de iniciar trabajo, concentrar al equipo en defectos y revisar ADR-001 y contratos. |

Las demás métricas de [plan.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/plan.md)
(frecuencia de despliegue, CI, disponibilidad, resiliencia de colas,
admisión, no-shows y satisfacción) son de soporte.

## 5. Gate próxima G2 con tres evidencias mínimas

G2 decide si la arquitectura candidata puede pasar a ejecución incremental;
no autoriza producción ni exposición a pacientes. Es coherente con Kanban
porque funciona como política explícita de una columna del tablero: nada
avanza sin estas evidencias, idénticas en [spec.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/spec.md)
y [plan.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/plan.md).

| Evidencia mínima | Decisión que respalda | Dónde está |
|---|---|---|
| 1. ADR-001 revisado y aprobado por ingeniería, seguridad de TI, responsables clínicos y jurídico | Adoptar la orquestación desacoplada con adaptadores y la agenda como autoridad | [ADR-001](san-gabriel-sdd/specs/001-san-gabriel-capacidades/adr/ADR-001-cloud-orchestration.md) (estado: propuesta) |
| 2. Reporte del spike con hipótesis, umbrales firmados antes de ejecutar, resultados y decisión continuar/ajustar/detener | Continuar, ajustar o detener ADR-001 con datos, no por inercia | Protocolo y umbrales en [plan.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/plan.md); casos en [quickstart.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/quickstart.md); el reporte se produce al ejecutar |
| 3. Matriz requisito-prueba preliminar (privacidad, consentimiento, disponibilidad, consistencia clínica, integraciones) | Que las obligaciones regulatorias y clínicas son verificables antes de construir | [Matriz de trazabilidad](san-gabriel-sdd/specs/001-san-gabriel-capacidades/matriz-trazabilidad.md): 17 FR y 5 QR con estado de cobertura y brechas |

## 6. Trazabilidad de punta a punta

Esta tabla recorre dos requisitos críticos de punta a punta; cada celda abre
el archivo donde está el elemento citado. La [matriz completa](san-gabriel-sdd/specs/001-san-gabriel-capacidades/matriz-trazabilidad.md) aplica
el mismo recorrido a todos los requisitos.

| Requisito | Aceptación | Prueba | Experimento | Métrica | Decisión |
|---|---|---|---|---|---|
| [FR-003](san-gabriel-sdd/specs/001-san-gabriel-capacidades/spec.md): no confirmar sin aceptación de la agenda | [HU1, escenario 4](san-gabriel-sdd/specs/001-san-gabriel-capacidades/spec.md): falla o latencia → reserva no confirmada, sin duplicado | [Quickstart, escenario 2](san-gabriel-sdd/specs/001-san-gabriel-capacidades/quickstart.md): demora o caída de agenda | [Spike](san-gabriel-sdd/specs/001-san-gabriel-capacidades/plan.md): agenda responde tarde, con error o repetida | [Confirmaciones sin aceptación / duplicadas = 0](san-gabriel-sdd/specs/001-san-gabriel-capacidades/plan.md) | [ADR-001](san-gabriel-sdd/specs/001-san-gabriel-capacidades/adr/ADR-001-cloud-orchestration.md): reservas esperan aceptación; cola ≠ confirmación |
| [FR-007](san-gabriel-sdd/specs/001-san-gabriel-capacidades/spec.md): acceso por identidad, rol y autorización vigente | [HU2, escenario 3](san-gabriel-sdd/specs/001-san-gabriel-capacidades/spec.md): sin autorización → acceso denegado y registrado | [Quickstart, escenario 4](san-gabriel-sdd/specs/001-san-gabriel-capacidades/quickstart.md): representante verificado, vencido o revocado | [Spike](san-gabriel-sdd/specs/001-san-gabriel-capacidades/plan.md): inspección de flujo de datos y registros | [Accesos no autorizados = 0](san-gabriel-sdd/specs/001-san-gabriel-capacidades/plan.md) | [Constitución, principio I](san-gabriel-sdd/.specify/memory/constitution.md) |

## 7. Evidencia de proceso

El trabajo siguió la secuencia de Spec Kit; cada paso dejó un artefacto
revisable en el repositorio:

| Paso de Spec Kit | Artefacto producido | Commit |
|---|---|---|
| `constitution` | [constitution.md](san-gabriel-sdd/.specify/memory/constitution.md): cinco principios y gates | `2f533ab` (2026-12-09) "specify constitution" |
| `specify` | [spec.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/spec.md) y [checklist de requisitos](san-gabriel-sdd/specs/001-san-gabriel-capacidades/checklists/requirements.md) | `366f0a5` (2026-12-09) "specify" |
| `clarify` | Sección "Aclaraciones" de [spec.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/spec.md): cinco preguntas integradas | `fcaa373` (2026-12-09) "clarify" |
| `plan` | [plan.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/plan.md), [research.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/research.md), [data-model.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/data-model.md), [contratos](san-gabriel-sdd/specs/001-san-gabriel-capacidades/contracts/interface-boundaries.md), [quickstart.md](san-gabriel-sdd/specs/001-san-gabriel-capacidades/quickstart.md) y [ADR-001](san-gabriel-sdd/specs/001-san-gabriel-capacidades/adr/ADR-001-cloud-orchestration.md) | `432a052` (2026-12-09) "plan" |

Los commits posteriores, `0fde093` ("requirements.txt") y `6bd7658` ("Readme con definición y particiantes"), agregan la dependencia de la herramienta y la primera versión del README. El desglose en tareas (`/speckit-tasks`) se hará después de superar G2.

## 8. Mapa del repositorio

```text
san-gabriel-sdd/
├── .specify/memory/constitution.md      # Principios de gobernanza (v1.0.1)
└── specs/001-san-gabriel-capacidades/
    ├── spec.md                          # Historias, FR/QR, criterios de éxito, gate G2
    ├── plan.md                          # Método, spike, toggles, métricas y gate G2
    ├── research.md                      # Decisiones técnicas y alternativas
    ├── data-model.md                    # Entidades, autoridades y estados
    ├── quickstart.md                    # Escenarios de validación controlada
    ├── matriz-trazabilidad.md           # Requisito → aceptación → prueba → métrica → decisión
    ├── adr/ADR-001-cloud-orchestration.md  # Decisión de arquitectura propuesta
    ├── contracts/interface-boundaries.md   # Límites y contratos lógicos
    └── checklists/requirements.md       # Calidad de la especificación
```

## Referencias

Anderson, D. J. (2010). *Kanban: Successful evolutionary change for your
technology business*. Blue Hole Press.

Boehm, B., & Turner, R. (2004). *Balancing agility and discipline: A guide
for the perplexed*. Addison-Wesley.

Forsgren, N., Humble, J., & Kim, G. (2018). *Accelerate: The science of lean
software and DevOps*. IT Revolution Press.
