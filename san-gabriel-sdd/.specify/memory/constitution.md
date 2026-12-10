<!--
Sync Impact Report
Version change: 1.0.0 → 1.0.1 (PATCH: aclaraciones editoriales)
Modified principles:
- II. "Entrega ágil híbrida gobernada por evidencia" → "Entrega con Kanban y
  gates proporcionales, gobernada por evidencia": nombra el método ya adoptado
  en plan.md (Kanban con límites de WIP, clases de servicio y gates).
- V. Aclara que el README del repositorio es la entrega, que el límite de
  1.200–1.600 palabras aplica solo a él y que se permiten enlaces relativos
  internos; se mantienen excluidos datos sensibles y enlaces externos.
Added sections: none
Removed sections: none
Templates requiring updates: none (plan.md y README.md ya reflejan Kanban)
Follow-up TODO: none; fecha de ratificación tomada del commit 2f533ab
-->

# Red Hospitalaria Metropolitana San Gabriel Constitution

## Core Principles

### I. Cumplimiento regulatorio, confidencialidad y seguridad clínica

Toda decisión de arquitectura y proceso MUST tratar la protección de datos
personales en Colombia, la confidencialidad de la información de salud, la
trazabilidad de consentimientos y la seguridad clínica como restricciones
prioritarias. Los requisitos y pruebas MUST demostrar cómo se protegen los
datos y cómo se previenen o detectan riesgos clínicos; una entrega no pasa su
puerta de calidad si queda sin evidencia una obligación aplicable o un riesgo
clínico crítico. La disponibilidad de las dos sedes urbanas MUST alcanzar al
menos 99,9 % según el objetivo operativo del caso.

### II. Entrega con Kanban y gates proporcionales, gobernada por evidencia

El trabajo MUST fluir mediante Kanban, con límites de trabajo en curso (WIP)
explícitos, clases de servicio (expedito, fecha fija y estándar) e incrementos
pequeños y verificables, con controles y puertas de calidad proporcionales al
riesgo. Cada gate MUST exigir
artefactos comprobables adecuados al cambio (por ejemplo, pruebas, revisión de
riesgos, evidencia de integración o aprobación clínica cuando corresponda);
no se exigirán ceremonias ni documentos que no reduzcan un riesgo ni aporten
evidencia útil. Los criterios de salida se acuerdan antes de cada incremento
y se verifican antes de promoverlo.

### III. Reversibilidad y desacoplamiento por defecto

Las capacidades nuevas MUST proteger el monolito hospitalario on-premises y
la HCE externa mediante interfaces y orquestación desacopladas, contratos
explícitos y límites de responsabilidad. Las integraciones MUST ser
asíncronas cuando el caso de uso lo permita sin comprometer seguridad clínica,
consistencia requerida ni experiencia del paciente. Los feature toggles MUST
tener responsable, propósito, condición de retiro y fecha de vencimiento; no
se mantendrán toggles vencidos sin una excepción documentada. Los spikes
técnicos MUST tener hipótesis, alcance y duración acotados, resultado
registrado y decisión de continuar, adaptar o descartar antes de escalar.

### IV. Trazabilidad de decisiones y métricas acopladas

Cada decisión arquitectónica y criterio de aceptación MUST enlazarse a
evidencia verificable, a una matriz requisito-prueba y, cuando afecte
arquitectura, a un ADR vigente. La evaluación MUST acoplar métricas de flujo y
entrega (incluidos lead time y frecuencia de despliegue, con metas operativas
definidas para el incremento) con métricas de calidad y estabilidad
(ejecuciones exitosas en CI, defectos críticos posintegración y
disponibilidad). Las métricas MUST incluir definición, fuente, periodo de
medición y responsable; ninguna mejora de velocidad justifica incumplir
seguridad clínica, privacidad o calidad.

### V. Alineación académica y manejo responsable de información

Los análisis y diseños MUST conservar rigor técnico de posgrado y distinguir
hechos del caso, supuestos, riesgos y decisiones. Los entregables de la
actividad MUST cubrir los cinco formatos obligatorios indicados por la
consigna, sin inventar sus nombres o campos. El README del repositorio es la
entrega principal y MUST mantenerse entre 1.200 y 1.600 palabras sin contar
tablas; ese límite no aplica a los artefactos de soporte. Los entregables MUST
excluir datos sensibles y enlaces externos; se permiten enlaces relativos a
archivos del propio repositorio para que la evidencia sea verificable, sin
exponer información de pacientes ni credenciales.

## Restricciones y atributos de calidad

El contexto de referencia comprende dos sedes urbanas, cinco puntos
satélites y aproximadamente 4.000 citas diarias. Las decisiones MUST validar
estos supuestos con evidencia antes de convertirlos en dimensionamiento o
compromisos de capacidad. Las capacidades prioritarias son agenda
omnicanal, teleconsulta con soporte documental y portal de resultados de
laboratorio; sus especificaciones MUST incluir flujos, roles, privacidad,
consentimiento, seguridad clínica, dependencias e integración con los
sistemas existentes.

La disponibilidad objetivo de al menos 99,9 % aplica a las sedes urbanas.
Cada especificación MUST hacer verificable ese objetivo mediante una
definición de disponibilidad, fuente y periodo de medición, además de
identificar dependencias externas y modos degradados seguros. Los servicios
satélites y externos MUST tener expectativas de continuidad explícitas; no
se presumirá que las dependencias frágiles del legado satisfacen los
objetivos de las capacidades nuevas.

El tratamiento de datos MUST limitarse al mínimo necesario para cada flujo,
con acceso autorizado y registro auditable de accesos y consentimientos
según corresponda. Los documentos de teleconsulta y resultados de
laboratorio MUST protegerse durante su transmisión y almacenamiento y
entregarse únicamente a destinatarios autorizados. Los mecanismos de
contingencia MUST preservar la seguridad clínica, la confidencialidad y la
trazabilidad, incluso ante indisponibilidad de integraciones.

## Flujo de trabajo y puertas de calidad

Cada incremento MUST definir alcance, riesgos, criterios de aceptación y
evidencia requerida antes de su implementación. La matriz requisito-prueba
MUST cubrir requisitos funcionales y no funcionales, incluyendo privacidad,
consentimiento, seguridad clínica, disponibilidad e integraciones
relevantes. Los cambios en contratos o flujos integrados MUST incluir pruebas
de contrato e integración apropiadas; las pruebas automatizadas y sus
resultados MUST quedar disponibles en CI.

Antes de liberar un incremento, el gate correspondiente MUST revisar
evidencia de pruebas, defectos críticos posintegración, disponibilidad y
riesgos residuales. Un defecto crítico, una obligación de privacidad no
demostrada o un riesgo clínico no aceptado bloquea la liberación. Las
excepciones requieren responsable, justificación, mitigación, aprobación
proporcional al riesgo y fecha de expiración. Las métricas y decisiones se
revisan tras la integración para ajustar el siguiente ciclo, no para añadir
ceremonias sin propósito.

## Governance

Esta constitución gobierna el análisis, diseño y evolución de arquitectura y
procesos del caso San Gabriel; las especificaciones, ADR, planes de prueba y
criterios de liberación MUST demostrar conformidad con ella. Una enmienda
requiere registrar la motivación, el impacto en principios y artefactos
vigentes, la evidencia que la respalda y la aprobación de las personas
responsables de arquitectura y cumplimiento. Los cambios que reduzcan
protecciones de privacidad, seguridad clínica o disponibilidad requieren
revisión explícita de riesgos y aprobación de los responsables pertinentes
antes de entrar en vigor.

La versión usa SemVer: MAJOR para retirar o redefinir de forma incompatible
un principio; MINOR para añadir principios o ampliar materialmente las
obligaciones; PATCH para aclaraciones editoriales sin cambiar obligaciones.
Cada cambio aprobado actualiza la versión y la fecha de enmienda, y conserva
la fecha de ratificación original. Las revisiones de cumplimiento se harán
en cada gate proporcional al riesgo y en revisiones periódicas de arquitectura;
hallazgos y excepciones se registrarán con responsable, evidencia y fecha de
cierre.

**Version**: 1.0.1 | **Ratified**: 2026-12-09 | **Last Amended**: 2026-12-09
