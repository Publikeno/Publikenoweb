# Publikeno: orden lógico de la plataforma de agentes publicitarios

**Documento de trabajo para GitHub y Lovable**
**Versión:** 0.1
**Estado:** propuesta técnica inicial, pendiente de confirmar el proyecto fuente de Lovable

## 1. Decisión de producto

Publikeno dejará de presentarse únicamente como una agencia con un chatbot y evolucionará hacia una plataforma de operación publicitaria asistida por IA. El usuario deberá poder conectar sus cuentas, describir su negocio y objetivo, recibir un plan de campaña específico por canal, revisar una vista previa, aprobar cambios y consultar resultados desde un solo lugar.

La plataforma tendrá dos agentes especialistas desde la primera versión funcional: **Agente Google Ads** y **Agente Meta Ads**. Más adelante se incorporará **Agente TikTok Ads** utilizando la misma arquitectura. No se deben crear tres aplicaciones separadas ni duplicar la lógica de negocio. La lógica común vivirá en un orquestador y cada canal implementará un adaptador independiente.

> **Regla de seguridad:** ningún agente puede publicar, activar, aumentar presupuesto o modificar una campaña en una cuenta real sin una aprobación explícita del usuario. La IA propone; el sistema valida; el usuario autoriza; el adaptador ejecuta; el registro de auditoría conserva la evidencia.

## 2. Orden lógico de construcción

| Etapa | Resultado | Alcance | No se debe hacer todavía |
| --- | --- | --- | --- |
| 0. Fuente de verdad | Proyecto fuente de Lovable vinculado a su repositorio propio | Confirmar el proyecto de Lovable que será la aplicación y separarlo del repositorio estático `Publikeno/Publikenoweb` | Intentar convertir la copia estática en backend |
| 1. Base de aplicación | Autenticación, workspace, onboarding y navegación privada | Crear cuenta, iniciar sesión, crear workspace, completar perfil de negocio y elegir canal | Conectar tokens publicitarios en el navegador |
| 2. Modelo común | Esquema de negocio, objetivos, campañas, activos, métricas y auditoría | Definir contratos internos y estados de campaña independientes del proveedor | Escribir directamente contra un endpoint específico desde la UI |
| 3. Conexión segura | OAuth y cuentas publicitarias conectadas | Conectar primero en modo lectura, mostrar cuentas disponibles y guardar tokens solo del lado servidor | Pedir tokens pegados en formularios o almacenarlos en `localStorage` |
| 4. Agente Meta Ads | Diagnóstico y recomendaciones de Meta Ads | Leer campañas, conjuntos, anuncios, métricas y configuración; explicar hallazgos en español | Crear o activar campañas automáticamente |
| 5. Agente Google Ads | Diagnóstico y recomendaciones de Google Ads | Leer campañas, grupos, anuncios, conversiones, presupuesto y métricas; explicar diferencias con Meta | Mezclar recursos de Google con la jerarquía de Meta |
| 6. Constructor de campañas | Borrador normalizado y vista previa | Convertir la conversación en una especificación revisable con objetivos, público, creativos, presupuesto, fechas y tracking | Publicar desde una respuesta de texto sin validación estructurada |
| 7. Ejecución controlada | Crear recursos externos pausados | Crear campañas pausadas o equivalentes, validar presupuesto, fechas, políticas y dependencias, y mostrar IDs externos | Activar automáticamente o cambiar presupuesto sin aprobación individual |
| 8. Reportes y optimización | Panel de resultados y recomendaciones | Unificar métricas, explicar variaciones y proponer acciones con impacto estimado y nivel de confianza | Presentar ROAS/ROI sin definir atribución y ventana de medición |
| 9. TikTok Ads | Tercer adaptador de canal | Reutilizar el modelo común, permisos, aprobaciones, auditoría y reporting | Diseñar TikTok como excepción que rompa el núcleo |

## 3. Arquitectura funcional

La aplicación tendrá cinco capas. La interfaz privada mostrará onboarding, conexiones, agentes, borradores, aprobaciones, campañas y reportes. El orquestador recibirá el contexto del workspace, el canal elegido y la intención del usuario; decidirá qué especialista debe responder y exigirá que la salida tenga una estructura validable. El núcleo de dominio contendrá los objetos comunes de campaña y las reglas de permisos, presupuesto, estados y aprobación. Los adaptadores de proveedor traducirán esos objetos al modelo de Google Ads, Meta Ads o TikTok Ads. Finalmente, la capa de persistencia y auditoría guardará conexiones, borradores, resultados, errores, aprobaciones y eventos de sincronización.

El frontend no debe llamar directamente a Google, Meta o TikTok. Toda llamada a APIs publicitarias debe pasar por funciones de servidor protegidas. Las claves, tokens, secretos OAuth y credenciales de aplicación deben configurarse como secretos del entorno; nunca deben entrar al bundle público ni al repositorio.

### 3.1. Agentes

| Componente | Responsabilidad | Puede leer | Puede proponer | Puede ejecutar |
| --- | --- | --- | --- | --- |
| Orquestador Publikeno | Recibir intención, seleccionar especialista, reunir contexto y validar formato de salida | Contexto autorizado del workspace | Flujo de trabajo | No ejecuta cambios de proveedor |
| Agente Google Ads | Diagnosticar, planificar y explicar campañas de Google | Recursos de Google autorizados | Campañas, grupos, anuncios, pujas, presupuestos y tracking | Solo mediante una aprobación y el adaptador |
| Agente Meta Ads | Diagnosticar, planificar y explicar campañas de Meta | Cuenta, campañas, conjuntos, anuncios, creativos y métricas autorizadas | Campañas, conjuntos, anuncios, audiencias, creativos y presupuesto | Solo mediante una aprobación y el adaptador |
| Agente TikTok Ads | Futuro especialista del tercer canal | Recursos de TikTok autorizados | Planes equivalentes al modelo común | Se habilitará después de validar el flujo de Google y Meta |
| Validador de seguridad | Aplicar reglas de permisos, presupuesto, política, estado y aprobación | Borrador y contexto de cuenta | Errores, advertencias y bloqueos | Puede bloquear; no publica |

El agente no debe inventar métricas, conversiones, políticas aprobadas, disponibilidad de funciones ni resultados esperados. Si no existe información suficiente, debe mostrar qué dato falta y pedirlo. Todas las recomendaciones deben indicar la fuente de datos, la fecha de actualización y si son observación, inferencia o propuesta.

## 4. Modelo de datos común

El esquema inicial deberá contemplar, como mínimo, `users`, `workspaces`, `business_profiles`, `provider_connections`, `ad_accounts`, `campaigns`, `campaign_drafts`, `ad_groups_or_sets`, `ads`, `creatives`, `audiences`, `conversion_sources`, `recommendations`, `approvals`, `sync_runs`, `usage_events` y `audit_logs`.

`provider_connections` debe guardar proveedor, estado, scopes concedidos, fecha de autorización, fecha de expiración o renovación, usuario que autorizó y referencia segura al secreto. No debe guardar tokens en texto plano accesible desde el cliente. `ad_accounts` debe relacionarse con el workspace y con la conexión, conservar el identificador externo y el nombre visible, y registrar cuándo se confirmó el acceso.

`campaign_drafts` será el centro del constructor. Su contenido deberá ser versionado y tener una representación normalizada como la siguiente:

```json
{
  "channel": "meta | google | tiktok",
  "objective": "leads | sales | traffic | awareness | app_installs",
  "name": "string",
  "offer": "string",
  "landing_url": "string",
  "location_targets": [],
  "audience_strategy": "string",
  "creative_brief": [],
  "budget": {
    "amount": 0,
    "currency": "MXN",
    "period": "daily | lifetime"
  },
  "schedule": {
    "start_at": "ISO-8601",
    "end_at": "ISO-8601 | null"
  },
  "conversion_event": "string",
  "tracking": {
    "utm_source": "string",
    "utm_medium": "paid",
    "utm_campaign": "string",
    "utm_content": "string"
  },
  "external_constraints": [],
  "status": "draft"
}
```

El esquema es interno y no debe enviarse sin transformación a ningún proveedor. Google Ads, Meta Ads y TikTok Ads tienen jerarquías, objetivos, campos y políticas diferentes. Cada adaptador debe convertir desde el borrador común hacia sus propios recursos y devolver IDs externos, estado, advertencias y errores normalizados.

## 5. Máquina de estados

El flujo de un borrador será: `DRAFT` → `VALIDATING` → `READY_FOR_REVIEW` → `APPROVED` → `CREATING_PAUSED` → `CREATED_PAUSED`. Después de crear recursos pausados, el usuario podrá solicitar una segunda aprobación para `ACTIVATING` → `ACTIVE`. Los estados `REJECTED`, `FAILED` y `CANCELLED` deben conservar el motivo, el actor y la fecha. Un error parcial no debe crear duplicados al reintentar; cada operación necesita una clave de idempotencia y una relación clara con los recursos externos creados.

La pantalla de aprobación debe mostrar canal, cuenta, objetivo, presupuesto, calendario, segmentación, creativos, URL, evento de conversión, UTMs, cambios respecto de la versión anterior, advertencias y acción exacta que se ejecutará. El botón nunca debe llamarse solo “Aplicar”; debe indicar, por ejemplo, “Crear campaña pausada en Meta Ads” o “Activar campaña en Google Ads”.

## 6. Contratos de los adaptadores

Los adaptadores deben exponer contratos equivalentes, aunque internamente usen APIs distintas:

```text
connect(provider, authorization_code) -> connection
list_ad_accounts(connection) -> ad_account[]
get_account_snapshot(ad_account) -> normalized_snapshot
list_campaigns(ad_account, filters) -> normalized_campaign[]
validate_draft(ad_account, draft) -> validation_result
create_paused(ad_account, draft, idempotency_key) -> execution_result
activate(ad_account, external_resource_ids, approval_id) -> execution_result
pause_or_update(ad_account, external_resource_ids, approved_changes) -> execution_result
get_insights(ad_account, date_range, breakdowns) -> normalized_insights
```

Google Ads requiere mantener su propia jerarquía de cuenta, presupuesto, campaña, grupo de anuncios, anuncio, palabras clave y pujas. Meta requiere separar campaña, conjunto de anuncios, creativo y anuncio; su guía de creación comienza con una campaña en estado pausado. TikTok deberá conectarse al mismo contrato cuando se valide su acceso y documentación correspondiente. Las diferencias de cada proveedor deben permanecer dentro del adaptador, no en los componentes visuales.

## 7. Primera versión funcional aceptable

La primera versión no debe prometer autonomía total. Será válida cuando un usuario pueda registrarse, crear un workspace, completar el perfil del negocio, conectar una cuenta en modo lectura, ver un diagnóstico con datos reales, conversar con el agente correspondiente, generar un borrador estructurado y aprobar la creación de una campaña pausada. Antes de activar o editar presupuesto, el sistema deberá exigir una aprobación separada y registrar quién la realizó.

El sistema debe manejar errores de autorización, cuenta sin permisos, token vencido, moneda no soportada, objetivo no disponible, presupuesto fuera de límites, creativos faltantes, URL inválida, evento de conversión ausente, políticas pendientes, rate limits y respuestas parciales. Cada error debe ser legible para un usuario no técnico y conservar el detalle técnico en los logs protegidos.

## 8. Instrucción de implementación para Lovable

Construir la base como una aplicación privada con autenticación y backend seguro, no como una modificación de HTML estático. Crear primero un shell de producto con navegación autenticada: `Inicio`, `Mi negocio`, `Conexiones`, `Agente Google Ads`, `Agente Meta Ads`, `Borradores`, `Aprobaciones`, `Campañas`, `Reportes` y `Configuración`.

En esta primera entrega se debe implementar únicamente el shell, el onboarding y el modelo de datos inicial con datos simulados claramente marcados cuando todavía no exista una conexión real. La interfaz debe dejar visible qué funciones son “modo demo” y cuáles usan datos reales. No se deben insertar tokens, llamadas de proveedor ni publicación de campañas en esta etapa.

La UI debe conservar la identidad de Publikeno, pero corregir la confusión actual entre agencia, consultor y SaaS. El producto debe explicar: qué hace el agente, qué datos necesita, qué puede cambiar, qué nunca cambia sin aprobación y cómo se calcula cada métrica. El badge de edición de Lovable no debe aparecer en producción. La aplicación debe ser usable en móvil, accesible mediante teclado y clara en español.

## 9. Estrategia de ramas y sincronización

El repositorio estático actual `Publikeno/Publikenoweb` no contiene el código fuente editable ni backend de los agentes. Lovable documenta que la sincronización conecta un proyecto de Lovable con el repositorio que ese proyecto exporta y sincroniza, una rama activa a la vez; no se debe asumir que un repositorio estático existente puede importarse directamente como proyecto fuente.

La secuencia recomendada es:

| Paso | Acción |
| --- | --- |
| A | Confirmar el proyecto de Lovable que contiene o contendrá la aplicación real |
| B | Activar su sincronización con el repositorio que Lovable genere, sin renombrarlo ni moverlo |
| C | Trabajar en una rama de funcionalidad para la base de aplicación y mantener `main` como producción |
| D | Revisar cambios, probar en preview y fusionar solo después de validar |
| E | Cambiar la rama activa de Lovable únicamente de forma deliberada y documentada |

El repositorio `Publikeno/Publikenoweb` se conservará como referencia del sitio público y no se utilizará para guardar secretos. Si el usuario confirma que ese es el repositorio sincronizado con el proyecto de Lovable, se debe detener la implementación y comprobar primero el estado de la conexión, porque su contenido actual es una exportación estática.

## 10. Criterios de no avance

No se debe avanzar a creación real de campañas si no existe autenticación, aislamiento por workspace, almacenamiento seguro de credenciales, scopes mínimos, aprobación explícita, idempotencia, auditoría, límites de gasto y manejo de errores. Tampoco se debe afirmar que una campaña está “publicada” si solo se generó texto o un borrador interno.

## Referencias técnicas

[1]: https://developers.google.com/google-ads/api/docs/campaigns/create-campaigns "Google Ads API: Create Campaigns"

[2]: https://developers.facebook.com/documentation/ads-commerce/marketing-api/get-started/basic-ad-creation/create-an-ad-campaign "Meta Marketing API: Create an ad campaign"

[3]: https://business-api.tiktok.com/portal "TikTok API for Business"

[4]: https://docs.lovable.dev/integrations/github "Lovable: Sync your project with GitHub"

[5]: https://docs.lovable.dev/integrations/git-sync-overview "Lovable: Git sync overview"
