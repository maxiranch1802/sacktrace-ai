# Requisitos / previstos, no implementados
| ID | Requisito | Verificación |
|---|---|---|
| F01 | Recibir folio ERP, SKU, unidad, peso de presentación, cantidad, asignación y revisión | Pruebas sintéticas y ERP de pruebas |
| F02 | Acusar asignación; rechazar obsoletas o conflictivas | Reenvío, revisión, reasignación |
| F03 | Mostrar e imprimir orden; identificar reimpresiones | Recorrido operador; falla impresora |
| F04 | Registrar inicio, pausa, reanudación, término y salida por separado | Auditoría de eventos |
| F05 | Detectar, seguir y contar localmente por SKU y movimiento neto | Conteo independiente y seguimiento |
| F06 | Diferentes pesos, empaques y métodos; no inferir SKU solo por peso | SKU mixtos, tarimas y bandas |
| F07 | Alertar SKU desconocido, exceso, faltante, duplicado, retorno o baja confianza | Inyectar discrepancias y oclusión |
| F08 | Conciliar por SKU y revisión; desconocido nunca equivale a validado | Pruebas negativas y auditoría |
| F09 | Liberación digital e interfaz futura de barrera; excepciones manuales con rol, motivo, tiempo y auditoría | Simulador de enclavamientos y permisos; sin actuación real |
| F10 | Evidencias autorizadas con retención configurable definida por una política aprobada | Vencimiento, acceso y retención excepcional por reclamación |
| F11 | Pantalla exterior: andén, alias público, inicio y estado | Aprobación privacidad; indicar datos obsoletos |
| F12 | Eventos operativos, tablero e indicadores | Recalcular con datos sintéticos |
| F13 | Cola sin red, sincronización idempotente, recuperación y alertas de salud | Cortes de red/energía |
| F14 | Corrección de operador, bitácora aditiva y reporte excepciones | Roles y auditoría |

**No funcionales:** inferencia local; precisión, latencia, productividad, mantenibilidad y costo medibles; robustez industrial; credenciales seguras, roles de mínimo privilegio, comunicación autenticada, logs sin datos sensibles, cifrado y respaldos; manejo de fallas, observabilidad e instalación reproducible. Objetivos cuantitativos por definir tras línea base. Escrituras Odoo solo en pruebas hasta autorización expresa. Barrera bajo control de seguridad independiente; el prototipo no es sistema certificado de seguridad.
