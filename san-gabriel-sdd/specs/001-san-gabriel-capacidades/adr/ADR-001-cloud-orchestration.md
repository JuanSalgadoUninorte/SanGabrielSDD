# ADR-001: Orquestación desacoplada en nube pública

**Estado**: Propuesta seleccionada; aprobación de avance pendiente de G2  
**Fecha**: 2026-12-09  
**Contexto**: specs/001-san-gabriel-capacidades/spec.md  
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
posintegración; lead time y frecuencia de despliegue. Los umbrales no
proporcionados se derivan de baseline y acuerdo en G2, no de cifras
inventadas.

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
