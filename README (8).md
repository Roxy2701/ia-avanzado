# Checkpoint 4 · Integraciones avanzadas e interconexión de sistemas

**Alumna:** Fiorella Fornera · **Curso:** AI Automation Avanzado

Este workflow evoluciona el proyecto integrador (Manager–Worker con memoria del Módulo 3) y le suma tres integraciones reales: una casilla de correo (Gmail), un CRM (HubSpot) y un canal del equipo (Slack). Archivo para importar en n8n: [`checkpoint4_fiorella_fornera.json`](checkpoint4_fiorella_fornera.json).

## Conexiones activas (sección Credentials de n8n)

![Credentials de n8n](credenciales_n8n.png)

| Rol | Herramienta | Autenticación | Permisos acotados (mínimo privilegio) |
|---|---|---|---|
| Casilla de correo | Gmail | OAuth2 | El workflow solo lee correos no leídos y usa **Create Draft**. No usa la operación de envío. |
| CRM | HubSpot | Service Key (clave de servicio) | Solo `crm.objects.contacts.read` y `crm.objects.contacts.write` |
| Canal del equipo | Slack | OAuth2 | Solo `chat:write` y `channels:read`. La app está en un único canal (`#alertas-rrhh`). |
| Memoria del proyecto | Google Sheets | OAuth2 | Planilla "Consultas RRHH" (pestañas Consulta y Memoria) |

**Nota sobre HubSpot:** HubSpot ya no permite crear aplicaciones OAuth desde el panel en cuentas nuevas (las "aplicaciones anteriores" fueron reemplazadas por claves de servicio y proyectos con CLI). Por eso el CRM se conecta con una clave de servicio con scopes mínimos, que es el método que recomienda la documentación de n8n para el nodo de HubSpot. Gmail y Slack sí usan OAuth2.

## Flujo

```
[Gmail Trigger: email entrante]
        │
        ▼
① [IF: ¿es auto-reply?] ── Sí ─▶ [Stop: corta el bucle infinito]
        │ No
        ▼
[Entrada unificada] → memoria por Session ID → clasificador → Worker 1 / Worker 2 → consolidar
        │
        ▼
[¿Entrada por email?] ─ No ─▶ log y memoria (el chat sigue funcionando para pruebas)
        │ Sí
        ▼
④ [Set: limpia el payload (email, asunto, texto, respuesta)]
        │
[¿Email válido?] ─ No ─▶ log (evita Error 400)
        │ Sí
        ▼
② [HubSpot: Look up por email]
        │
[¿Existe en el CRM?] ── Sí ─▶ [Actualizar contacto]
        │ No
        └─────────────▶ [Crear contacto]
        │
        ▼
③ [Gmail: Create Draft (aprobación humana)]
        │
        ▼
[Set: payload mínimo para Slack] → [Slack: aviso a #alertas-rrhh]
```

## Los 4 controles que evalúa la rúbrica

1. **IF anti auto-reply** (inmediatamente después del trigger de Gmail). Condición determinista sobre el asunto y el remitente: ignora `Auto-reply`, `Automatic reply`, `Out of office`, `Undeliverable`, `Delivery status`, "respuesta automática", "fuera de la oficina" y remitentes `no-reply@`, `noreply@`, `mailer-daemon`, `postmaster@`. Neutraliza el bucle infinito de respuestas.
2. **Look up antes del Create.** Se busca el contacto por email en HubSpot; si existe se actualiza y si no se crea. Evita el Error 409 por duplicados. El update no pisa datos del contacto.
3. **Create Draft** (Gmail). El mensaje que redacta la IA se guarda como borrador. No se envía nada solo: la persona aprueba antes de enviar (Human-in-the-loop).
4. **Set de limpieza de payload.** Deja solo `email`, `subject`, `body_text` (máx. 500 caracteres) y la respuesta, y valida que el email no esté vacío antes de llamar al CRM (evita el Error 400). Antes de Slack, otro Set arma un texto corto sin cuerpos largos ni binarios.

## Cambios heredados y mejoras sobre el Módulo 3

- Clasificador y Worker 1 con regla explícita: las dudas y reclamos habituales sobre recibos se **registran**; solo los reclamos formales o legales, indemnizaciones, modificación de recibos emitidos y oficios judiciales se **escalan a revisión humana**.
- Corrección de saltos de línea literales (`\n`) en las respuestas.
- El nombre del usuario en la memoria no se pisa con uno más corto.

## Pruebas de regresión realizadas

| Prueba | Entrada | Resultado esperado y obtenido |
|---|---|---|
| A. Contacto nuevo | Correo "Consulta recibo de octubre" | Contacto creado en HubSpot, borrador en Gmail, ticket en la hoja Consulta y aviso en Slack ("creado") |
| B. Contacto existente | Segundo correo del mismo remitente | No se duplica: aviso en Slack ("actualizado") y nuevo borrador |
| C. Auto-reply | Asunto "Out of office: respuesta automática" | El flujo termina en "Stop - correo automático ignorado", sin borrador, sin CRM y sin Slack |

## Cómo importarlo

1. En n8n: **Workflow → Import from file** y elegir `checkpoint4_fiorella_fornera.json`.
2. Asignar las credenciales de Gmail, Google Sheets, HubSpot (Service Key) y Slack a los nodos que lo pidan.
3. En los nodos **Execute Workflow - Worker 1 / Worker 2**, seleccionar los workflows de los workers (Worker 1 v2 con memoria y Worker 2 redactor de comunicados).
4. En el nodo de Slack, elegir el canal de avisos.
