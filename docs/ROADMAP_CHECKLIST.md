# Publikeno: checklist de ejecución por etapas

Este checklist acompaña a `docs/LOVABLE_AGENT_PLATFORM_PLAN.md`. La regla de trabajo es **una etapa abierta a la vez**: no se inicia la siguiente hasta que los criterios de aceptación de la actual estén verificados en preview y documentados en GitHub.

## Etapa 0 — Confirmar fuente de verdad

| Estado | Tarea | Evidencia de cierre |
| --- | --- | --- |
| [ ] | Confirmar cuál proyecto de Lovable contiene la aplicación que se quiere evolucionar | URL o identificador del proyecto, confirmado por el propietario |
| [ ] | Confirmar qué repositorio generó Lovable para ese proyecto | Repositorio y rama activa visibles en la configuración de Lovable |
| [ ] | Diferenciar el sitio público estático `Publikeno/Publikenoweb` de la aplicación fuente | Nota técnica en el repositorio |
| [ ] | Definir `main` como rama de producción y una rama de funcionalidad para la base | Rama creada sin tocar producción |
| [ ] | Verificar que no haya secretos en el historial ni en los archivos públicos | Revisión de variables, bundle y commits |

**Criterio de aceptación:** sabemos con certeza dónde vive el código editable de la aplicación y qué rama sincroniza Lovable. Si esto no se confirma, el trabajo se limita a documentación y no se implementan agentes.

## Etapa 1 — Base de aplicación y onboarding

| Estado | Tarea | Evidencia de cierre |
| --- | --- | --- |
| [ ] | Crear autenticación de usuario | Registro, inicio y cierre de sesión probados |
| [ ] | Crear aislamiento por workspace | Un usuario no puede consultar datos de otro workspace |
| [ ] | Crear perfil del negocio | Nombre, industria, oferta, ubicación, moneda, objetivo y URL |
| [ ] | Crear navegación privada | Inicio, Mi negocio, Conexiones, agentes, borradores, aprobaciones, campañas, reportes y configuración |
| [ ] | Mostrar estados vacío, carga, error y demo | Prueba visual en móvil y escritorio |
| [ ] | Añadir aviso de privacidad, términos y consentimiento | Enlaces y consentimiento antes de conectar cuentas |

**Criterio de aceptación:** un usuario puede crear su workspace y completar el contexto que los agentes necesitan, sin conexión real a plataformas publicitarias.

## Etapa 2 — Núcleo de campaña y seguridad

| Estado | Tarea | Evidencia de cierre |
| --- | --- | --- |
| [ ] | Crear esquema común de campaña y borrador versionado | Migración o tablas documentadas |
| [ ] | Implementar estados `DRAFT`, `VALIDATING`, `READY_FOR_REVIEW`, `APPROVED`, `CREATING_PAUSED`, `CREATED_PAUSED`, `ACTIVE`, `FAILED`, `REJECTED` y `CANCELLED` | Pruebas de transición |
| [ ] | Implementar roles y permisos | Matriz de permisos por usuario y workspace |
| [ ] | Crear validadores de presupuesto, fechas, URL, moneda, objetivo y tracking | Mensajes de error legibles |
| [ ] | Crear auditoría de recomendaciones, aprobaciones y ejecuciones | Registro con actor, fecha, acción, resultado e identificadores externos |
| [ ] | Definir idempotencia y reintentos | Prueba sin duplicar recursos |

**Criterio de aceptación:** el sistema puede generar y revisar borradores internos sin depender aún de APIs publicitarias.

## Etapa 3 — Conexiones en modo lectura

| Estado | Tarea | Evidencia de cierre |
| --- | --- | --- |
| [ ] | Registrar una conexión segura por proveedor | Estado de conexión y proveedor |
| [ ] | Implementar autorización del lado servidor | Ningún token en frontend, URL pública o `localStorage` |
| [ ] | Mostrar cuentas publicitarias disponibles | Cuentas asociadas al workspace |
| [ ] | Permitir reconectar y revocar | Estados de token vencido, revocado y renovado |
| [ ] | Implementar snapshot normalizado de cuenta | Fecha de lectura y fuente |
| [ ] | Manejar permisos insuficientes y límites de API | Error técnico protegido y mensaje de usuario |

**Criterio de aceptación:** se puede conectar y consultar una cuenta en modo lectura, con scopes mínimos y sin escribir cambios externos.

## Etapa 4 — Agente Meta Ads

| Estado | Tarea | Evidencia de cierre |
| --- | --- | --- |
| [ ] | Crear adaptador Meta separado del núcleo | Contrato de proveedor documentado |
| [ ] | Leer campañas, conjuntos, anuncios, creativos y métricas permitidas | Datos normalizados |
| [ ] | Crear diagnóstico con fuente y fecha de datos | Respuesta reproducible |
| [ ] | Generar recomendaciones estructuradas | Recomendación, impacto esperado, riesgo y confianza |
| [ ] | Crear borrador de campaña Meta | Vista previa con jerarquía campaña–conjunto–anuncio |
| [ ] | Bloquear publicación sin aprobación | Prueba de bloqueo |

**Criterio de aceptación:** el Agente Meta Ads puede explicar una cuenta real y generar un borrador, pero no puede activar nada sin aprobación.

## Etapa 5 — Agente Google Ads

| Estado | Tarea | Evidencia de cierre |
 | --- | --- | --- |
| [ ] | Crear adaptador Google separado del núcleo | Contrato de proveedor documentado |
| [ ] | Leer campañas, grupos, anuncios, conversiones, presupuestos y métricas permitidas | Datos normalizados |
| [ ] | Crear diagnóstico con fuente y fecha de datos | Respuesta reproducible |
| [ ] | Generar recomendaciones estructuradas | Recomendación, impacto esperado, riesgo y confianza |
| [ ] | Crear borrador con jerarquía propia de Google | Cuenta–presupuesto–campaña–grupo–anuncio y demás recursos necesarios |
| [ ] | Bloquear publicación sin aprobación | Prueba de bloqueo |

**Criterio de aceptación:** el Agente Google Ads puede explicar una cuenta real y generar un borrador sin mezclar conceptos o campos de Meta Ads.

## Etapa 6 — Ejecución y aprobación

| Estado | Tarea | Evidencia de cierre |
| --- | --- | --- |
| [ ] | Mostrar diff entre versión anterior y nueva | Cambios visibles antes de aprobar |
| [ ] | Crear primero recursos pausados | ID externo y estado pausado |
| [ ] | Exigir una segunda aprobación para activar | Actor y marca de tiempo |
| [ ] | Validar límites de presupuesto y permisos | Bloqueo comprobado |
| [ ] | Registrar toda llamada de escritura sin exponer secretos | Audit log y correlación de ejecución |
| [ ] | Implementar rollback operativo | Pausar o revertir cambios permitidos |

**Criterio de aceptación:** el usuario entiende exactamente qué se va a crear o activar y puede detener el flujo.

## Etapa 7 — Reportes y TikTok Ads

| Estado | Tarea | Evidencia de cierre |
 | --- | --- | --- |
| [ ] | Definir atribución, ventanas y moneda | Diccionario de métricas |
| [ ] | Unificar métricas sin ocultar diferencias entre proveedores | Reporte con fuente por dato |
| [ ] | Crear recomendaciones de optimización | Recomendaciones auditables |
| [ ] | Verificar acceso y documentación actuales de TikTok for Business API | Registro de permisos y endpoints aprobados |
| [ ] | Implementar adaptador TikTok reutilizando el contrato común | Pruebas de lectura |
| [ ] | Incorporar creación pausada y aprobación | Pruebas de seguridad |

**Criterio de aceptación:** TikTok se añade como tercer canal sin modificar la lógica central de usuarios, borradores, aprobaciones, auditoría y reportes.

## Regla de trabajo en GitHub y Lovable

Cada etapa debe producir un cambio pequeño y trazable. El cambio se trabaja en una rama de funcionalidad, se revisa con diff, se prueba en preview y se fusiona solo cuando cumple su criterio de aceptación. Lovable sincroniza una rama activa a la vez; por eso cualquier cambio desde GitHub debe dirigirse a la rama que esté efectivamente sincronizada y no debe hacerse un push concurrente desde Lovable y GitHub sin coordinación.

## Primera etapa que se ejecutará

La primera entrega recomendada es **Etapa 0 + Etapa 1**, limitada a confirmar la fuente de verdad, crear la base de aplicación, autenticación, workspace, onboarding y navegación privada. No incluirá todavía OAuth de Google/Meta, creación de campañas, activación, cobros ni secretos.
