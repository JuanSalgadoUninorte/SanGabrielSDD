# Guía de validación rápida

## Estado

Guía de aceptación para el spike G2 y las primeras pruebas controladas. No
hay una aplicación ni comandos de prueba implementados en este plan. Los
comandos concretos de CI se agregarán cuando G2 elija el entorno y el
framework; no ejecutar pruebas contra producción.

## Prerrequisitos

- La revisión de entrada a G2 autorizó el spike y aprobó hipótesis,
  responsables, duración y presupuestos de latencia/carga necesarios. ADR-001
  sigue propuesto hasta que G2 revise los resultados.
- Ambiente aislado conectado a un entorno de prueba autorizado de la agenda,
  HCE y servicios externos que se puedan probar; los stubs se identifican
  como tales y no sustituyen evidencia de contrato real.
- Datos sintéticos/anonimizados, identidades de prueba para paciente,
  representante verificado/no verificado y personal autorizado/no autorizado.
- Relojes, correlación de solicitudes y métricas disponibles sin datos
  clínicos identificables.
- Casos de prueba revisados por integración, seguridad de TI y responsables
  clínicos; canal de parada y registro de defectos habilitados.

## Escenarios

1. **Reserva autorizada**: consultar un horario disponible y reservar desde
   web y admisiones. Esperado: la agenda monolítica acepta, se confirma una
   sola reserva y ambos canales reflejan el estado.
2. **Demora o caída de agenda**: inyectar timeout, rechazo y respuesta tardía.
   Esperado: no se presenta confirmación falsa; la solicitud queda pendiente o
   rechazada con mensaje claro; al recuperarse, se concilia sin duplicados.
3. **Recordatorio**: crear una cita de prueba con canal autorizado, activar
   SMS/WhatsApp y forzar una entrega fallida. Esperado: mensaje mínimo, estado
   auditable, no se tramita una reserva desde la conversación ni se altera la
   cita por falla del proveedor.
4. **Representante**: consultar con representante verificado dentro de
   vigencia/alcance y repetir vencido, revocado, no verificado y fuera de
   alcance. Esperado: acceso únicamente para el caso autorizado; cada
   denegación queda trazada sin exponer datos.
5. **Teleconsulta**: iniciar audio/video sincrónico y acceder a documentos
   sintéticos por participantes autorizados; interrumpir y recuperar la
   conexión. Esperado: estado visible y trazable, sin afirmar completada una
   acción clínica no confirmada.
6. **Resultado**: probar estados pendiente, validado/publicado y corregido.
   Esperado: el paciente y representante autorizado ven solo la versión
   publicada que les corresponde y las correcciones se identifican.
7. **Satélite**: interrumpir y recuperar conectividad durante consulta y
   agenda. Esperado: no se confirma una reserva sin aceptación de la agenda;
   solicitudes conocidas se reconcilian o permanecen explícitamente
   pendientes/rechazadas.
8. **Cola y recuperación**: reiniciar consumidor y repetir mensajes en un
   entorno controlado. Esperado: ningún mensaje aceptado se pierde, el efecto
   de negocio no se duplica y los atrasos se miden contra el límite aprobado
   en G2.

## Registro de resultado

Por cada caso, registrar identificador de prueba, versión del contrato,
dependencia/entorno, precondiciones, hora, resultado esperado/observado,
métricas, defectos, severidad, responsable y evidencia sin datos sensibles. La
prueba pasa solo si se cumplen los invariantes de integridad y privacidad y
los presupuestos firmados; si un presupuesto no existe, el resultado queda
inconcluso y G2 no se aprueba por ese criterio.
