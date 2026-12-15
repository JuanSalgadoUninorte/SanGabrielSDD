# ADR-001: Orquestación desacoplada en nube pública

**Estado**: Propuesta seleccionada; aprobación de avance pendiente de G2  
**Fecha**: 2026-12-09  
**Especificación relacionada**: [spec.md](../spec.md)  
**Decisores requeridos**: arquitectura/ingeniería, seguridad de TI, jurídico y responsables clínicos

## Contexto

La Red tiene dos sedes urbanas, cinco puntos satélites, aproximadamente 4.000
citas diarias y picos no dimensionados. El módulo de agenda del monolito
on-premises es la autoridad para reservas pero no expone APIs modernas; sus
integraciones punto a punto son frágiles. El proveedor externo de HCE tiene
ANS para interfaces, pero limita la exposición estable de datos clínicos. Se
requieren agenda web/asistida, teleconsulta sincrónica con documentos y
resultados de laboratorio, bajo alta exigencia de privacidad y seguridad
clínica.

## Decisión

Introducir una capa de orquestación en nube pública con servicios
independientes por capacidad, conectividad segura y segmentada hacia el centro
de datos, y adaptadores aislados para agenda, HCE y otros proveedores.
Procesamiento asincrónico/colas se usa donde el flujo admita demora y estado
pendiente. Reservas y cambios esperan aceptación de la agenda monolítica;
ningún mensaje encolado equivale a confirmación.

Este ADR selecciona una dirección arquitectónica para validación, no un
proveedor cloud, un producto de colas, protocolo, base de datos ni aprobación
de producción. No autoriza datos reales ni exposición de pacientes antes de
los gates definidos.

## Vista de contexto y contenedores

La vista muestra los límites de confianza propuestos. Los canales solo hablan
con la orquestación; únicamente los adaptadores cruzan hacia sistemas
externos. La línea discontinua indica la ruta asincrónica, que nunca produce
una confirmación de reserva.

```mermaid
flowchart LR
    subgraph Canales
        WEB["Autoservicio web adaptable a móviles"]
        ADM["Asistencia de admisiones"]
    end
    subgraph Nube["Capa de orquestación (nube pública)"]
        AG["Servicio de agenda"]
        CA["Consentimiento y acceso"]
        TC["Teleconsulta"]
        LAB["Resultados de laboratorio"]
        NT["Notificaciones"]
        Q[("Cola y ruta de reproceso")]
        AD["Adaptadores por sistema externo"]
    end
    subgraph CD["Centro de datos on-premises"]
        MON["Monolito: agenda autoritativa, facturación, repositorio documental"]
    end
    subgraph EXT["Proveedores externos"]
        HCE["HCE (con ANS)"]
        MSG["SMS/WhatsApp"]
        IDP["Autenticación corporativa"]
        PAY["Pasarela de pagos"]
        VID["Servicio de audio/video"]
    end
    WEB --> AG & CA & TC & LAB
    ADM --> AG
    AG -->|"reserva síncrona: espera aceptación"| AD
    CA & TC & LAB --> AD
    AG -. "eventos tolerantes a demora" .-> Q
    Q -.-> NT
    NT --> AD
    AD -->|"conectividad segura y segmentada"| MON
    AD --> HCE & MSG & IDP & PAY & VID
```

## Tácticas y patrones aplicados

- **Capa anticorrupción** mediante adaptadores por sistema: traduce el modelo
  y los modos de falla del legado y de la HCE sin propagarlos a los canales.
- **Fuente única de autoridad**: la agenda del monolito decide disponibilidad
  y reservas; la orquestación guarda solo estado de coordinación.
- **Clave de idempotencia y consumidor idempotente**: repetir una solicitud o
  un mensaje no repite el efecto de negocio.
- **Timeout con estado pendiente y conciliación**: ante resultado incierto se
  consulta el estado antes de reintentar, nunca se confirma por defecto.
- **Ruta controlada de mensajes no procesables** con reproceso observable; los
  mensajes no se descartan en silencio.
- **Toggles con responsable y fecha de retiro** como mecanismo de
  reversibilidad por cohorte.
- **Outbox/inbox**: se decide en G2, solo si la agenda y la HCE no ofrecen
  garantías equivalentes de idempotencia y lectura de estado.

## Escenarios de atributos de calidad

Cada escenario sigue la forma fuente → estímulo → artefacto → entorno →
respuesta → medida. Las medidas que aún no tienen valor aprobado se fijan
en G2 a partir de la línea base.

| Atributo | Fuente y estímulo | Artefacto y entorno | Respuesta | Medida |
|---|---|---|---|---|
| Integridad de reservas | La agenda responde tarde, con error o repite la respuesta | Servicio de agenda y adaptador; operación normal | Mostrar estado pendiente o rechazado; conciliar con la misma clave idempotente | 0 confirmaciones sin aceptación y 0 reservas duplicadas |
| Disponibilidad | La HCE u otra dependencia crítica cae | Recorrido completo por capacidad; sede urbana en horario crítico | Degradación segura e información del estado real | ≥ 99,9 % por capacidad y sede; la caída cuenta si bloquea el recorrido |
| Confiabilidad de mensajería | El consumidor se reinicia y recibe mensajes repetidos | Cola y servicio de notificaciones; entorno controlado | Procesar cada efecto una sola vez; desviar los no procesables a reproceso | 0 pérdidas y 0 efectos duplicados; antigüedad bajo el presupuesto aprobado en G2 |
| Seguridad y privacidad | Un representante vencido, revocado o fuera de alcance consulta un resultado | Consentimiento y acceso; operación normal | Denegar sin exponer datos y registrar el evento de auditoría | 0 accesos no autorizados; toda denegación queda registrada |
| Continuidad satélite | Un punto satélite pierde y recupera conectividad | Canal y servicio de agenda; conectividad intermitente | No confirmar sin aceptación; reconciliar al recuperar | 0 confirmaciones inválidas; toda solicitud queda reconciliada o explícitamente pendiente o rechazada |
| Modificabilidad | El proveedor HCE publica una nueva versión de interfaz | Adaptador HCE; ventana de cambio acordada | Confinar el cambio al adaptador con contrato versionado | Ningún canal ni servicio de capacidad se modifica; pruebas de contrato en CI aprobadas antes de promover |

**Punto de compensación principal.** Para reservas se privilegia la
consistencia sobre la disponibilidad: la confirmación espera a la agenda del
monolito. Se acepta que una caída de la agenda impida confirmar y cuente
contra el 99,9 % del recorrido; a cambio se elimina el riesgo de reservas
falsas o duplicadas. La asincronía se reserva para recordatorios y
conciliación, donde la demora no tiene impacto clínico.

## Alternativas evaluadas

1. **Conexiones directas desde cada canal a cada dependencia**: descartada por
   propagar acoplamiento, credenciales y manejo de fallas.
2. **Añadir todas las capacidades al monolito**: no seleccionada porque el
   módulo actual limita experiencia móvil y carece de interfaces modernas;
   se mantiene para correcciones internas necesarias.
3. **Reemplazar agenda/HCE por una nueva fuente maestra**: fuera de alcance por
   riesgo de migración, contrato y continuidad clínica.
4. **Orquestación cloud con adaptadores**: seleccionada para explorar por
   aislamiento, reversibilidad y evolución incremental; su viabilidad debe
   evidenciarse en G2.

## Criterios de decisión

- Fuentes de autoridad explícitas y sin escrituras paralelas.
- Cero confirmaciones falsas, reservas duplicadas o pérdida de operaciones
  aceptadas en escenarios de falla.
- Conectividad segura y límites de confianza verificables.
- Datos clínicos minimizados; identidad y acceso auditables.
- Recuperación segura con reintentos, conciliación y compatibilidad
  contractuales.
- Disponibilidad de extremo a extremo por capacidad y sede urbana.
- Operabilidad por el equipo de 8 personas y compatibilidad con ANS,
  contratación y ventanas de cambio.

## Consecuencias

**Positivas**:

- Cada canal se desacopla de la topología y fallas particulares de los
  sistemas externos.
- Los límites por capacidad permiten entregas, pruebas y reversión por etapas.
- La mensajería desacopla tareas tolerantes a demora y permite medir retraso y
  reproceso.
- La agenda y HCE conservan autoridad de sus respectivos dominios.

**Negativas**:

- Añade servicios, red, monitoreo, almacenamiento operacional, costos cloud
  y una superficie de seguridad que debe gobernarse.
- Mensajes duplicados, retrasados o reordenados requieren idempotencia,
  conciliación, límites y alerta.
- Dependencias externas participan en el SLO cuando impiden completar un
  recorrido; contratos débiles pueden impedir cumplirlo.
- Ubicación, acceso y retención cloud requieren revisión jurídica y de
  seguridad antes de datos reales.

## Métricas y riesgos

Asociar este ADR a disponibilidad de al menos 99,9 % por capacidad/sede
urbana; cero reservas falsas/duplicadas; cero pérdida y cero efectos
duplicados de mensajes aceptados; tiempo de fallo/recuperación y retraso de
cola contra presupuestos aprobados en G2; CI aprobado; defectos críticos
posintegración; lead time y frecuencia de despliegue. Los umbrales que
el caso no define se fijan en G2 a partir de la línea base.

Riesgos principales: interfaces inestables o sin sandbox; conectividad
satélite; exposición de datos en logs/colas; residencia/retención cloud;
límites contractuales; carga pico y operación de nuevos componentes. Cada
riesgo debe tener responsable, mitigación y evidencia antes de cerrar G2.

## Condiciones de revisión

G2 revisa este ADR tras el spike. Aprobar solo si la evidencia valida
conectividad, interfaces, privacidad, consistencia, recuperación, presupuesto
de latencia y operación. Si un invariante falla, actualizar la decisión con
alternativa, consecuencias y métricas; no extender el spike para ocultar el
fallo.
