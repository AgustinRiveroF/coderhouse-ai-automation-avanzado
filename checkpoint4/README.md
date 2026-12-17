# Checkpoint 4 — Integración OAuth de soporte

Agustin Rivero Fanzolato · 17/12/2026. Tienda de informática ficticia.

## Comportamiento
Manual Trigger + fixtures locales → normalización → IF anti_auto_reply → memoria y clasificación del Manager → payload mínimo → búsqueda exacta de contacto HubSpot → IF existente → contacto nuevo → borrador Gmail → aviso Slack. Las auto-respuestas y no-reply se descartan. El correo nunca se envía: solo se crea un borrador. El contacto existente termina la rama para evitar acciones repetidas.

Los conectores reciben solo email, nombre, asunto, categoría, respuesta y request_id. El canal Slack se fija por ID. No se utiliza Code ni HTTP genérico. El Gmail Trigger tiene filtro label:CODERHOUSE_PRUEBAS, permanece desactivado y no fue ejecutado; la prueba usa un correo local ficticio.

## Evidencia de conexiones
Capturas de los diálogos individuales de las credenciales del curso, sin tokens ni listado general:

![HubSpot conectado](hubspot_oauth.png)

![Gmail conectado](gmail_oauth.png)

![Slack conectado](slack_oauth.png)

En las tres, Allowed HTTP Request Domains = None. Esta restricción impide reutilizarlas en HTTP genérico; no limita por sí sola los scopes OAuth. No se verificó el inventario exacto de scopes.

## Validación real
- Ejecución 52: fixtures Auto-reply y no-reply descartados; normal continúa. Conectores externos desactivados.
- Ejecución 55: búsqueda exacta de coderhouse-entrega4-001@example.com sin coincidencias; creado un contacto ficticio (ID 271082547343; portal 52473171), un borrador Gmail (r3969431819834428855; mensaje 1a2863aae4b9ea36, DRAFT) y un post Slack (ok=true; canal dedicado C0CTP3ANU30; ts 1797548322.822019). Sin lectura de inbox o historial Slack.
- Ejecución 58: búsqueda aislada del mismo email encontró ese contacto. La rama IF de contacto existente no se probó de punta a punta. No se repitieron borrador ni post.

El test interno posterior de Slack informó OAuth no conectado, en contradicción con el POST exitoso y el diálogo actual Connected as. Se conserva esta limitación; no se declara resuelta ni se repitió el post. HubSpot y Gmail reportaron Connection Successful.

## Importación
1. Importar worker_memoria.json y worker_faq.json. Asignar credenciales propias de Google Sheets y modelo.
2. Crear planillas dedicadas: FAQ con id,categoria,pregunta,respuesta,fuente,tipo_dato; Memoria con Session_ID,Nombre del usuario,Fecha de actualización,Resumen consolidado,Estado del caso,Datos clave. Sustituir CONFIGURAR_ID_FAQ y CONFIGURAR_ID_MEMORIA.
3. Importar checkpoint4_agustin_rivero_fanzolato.json y seleccionar los dos subflujos importados en Worker memoria contexto y Worker FAQ; Wait for completion permanece activo.
4. Asignar OAuth propios de HubSpot, Gmail y Slack, Google Sheets y modelo compatible. Configurar canal por ID dedicado. No se incluyen tokens ni referencias de credenciales.
5. Revisar destinatarios y presupuesto antes de probar. Los cinco nodos externos siguen desactivados y todos los flujos sin publicar. No reejecutar el fixture original: los objetos ya existen. Una prueba nueva requiere identidad ficticia nueva y autorización de sus efectos.

## Límites y costos
La memoria persiste por sesión en Sheets y resume al superar cinco turnos; >5 usa JSON validado y fallback preserva resumen previo. Los datos de prueba permanecen en los recursos exclusivos del curso. No se borró información. No hay suscripciones ni recargas nuevas: se utilizó saldo promocional existente. La importación requiere credenciales y disponibilidad de modelos propios; no se promete operación gratuita ilimitada. Esta entrega no incluye RAG ni voz.
