# Proyecto integrador - AI Automation Avanzado

Autor: Agustin Rivero Fanzolato. Caso: soporte posventa de una tienda de informática con datos ficticios.

## Checkpoint 1
Chat Trigger → AI Agent → Gmail de auditoría. Google Sheets Tool y Chat Model se conectan lateralmente. El agente tiene un System Prompt modular, máximo 5 iteraciones y registro de herramientas ejecutadas.

### Validación realizada
Se ejecutó una consulta real sobre el plazo de envío. La herramienta leyó cuatro filas de una FAQ ficticia y el agente respondió: entre 3 y 5 días hábiles desde la confirmación. Se autorizó y validó un único correo ficticio de auditoría al propietario. No se leyó la bandeja ni se modificaron correos existentes. Gmail se desactivó después de esa prueba y el workflow quedó sin publicar.

### Importación y privacidad
El JSON conserva los nodos y sus conexiones, pero omite las referencias de credenciales, el identificador de la planilla y el destinatario real. Después de importar, asignar credenciales propias, indicar el ID de una FAQ de prueba y configurar el correo de pruebas. La exportación deja Gmail desactivado deliberadamente. No activar sin revisar destinatario y contenido.

FAQ: id,categoria,pregunta,respuesta,fuente,tipo_dato. Usar solo datos ficticios y una planilla dedicada.

## Checkpoint 7
Informe de diseño de Customer Success: arquitectura, permisos, escalado humano y rúbrica. Los números de baseline, ahorro y metas son hipótesis de planificación, no resultados observados.
