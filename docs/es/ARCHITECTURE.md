# Arquitectura propuesta
Estado: diseño, no desplegada. Registrar ADR antes de decisiones irreversibles.

```mermaid
flowchart TD
  ERP[ERP / Adaptador Odoo] -->|Orden y asignación versionadas| API[Coordinador y registro de eventos]
  API <-->|Sincronización autenticada y acuses| EDGE[Terminal local de andén]
  EDGE --> UI[Pantalla e impresora]
  CAM[Cámara u otro sensor] --> EDGE
  EDGE --> EV[Almacén restringido de evidencias]
  API --> KPI[Panel KPI y pantalla exterior]
  API --> AUTH[Autorización y revisión humana]
  AUTH --> CTRL[Controlador de barrera independiente]
```

**Responsabilidades:** ERP es fuente de órdenes, SKU e inventario; coordinador gestiona sesiones, eventos y solicitudes de liberación; terminal gestiona detección local, cola durable e interacción. Evidencias con acceso restringido. El controlador de salida es responsable de actuación física y enclavamientos independientes. La IA nunca opera directamente la barrera. Pantalla exterior con proyección mínima de datos.

**Ciclo:** asignado → recibido → cargando → revisión o conciliado → autorizado → salido. Estados separados cancelado y suspendido. Revisión de orden, carga/descarga adicional, pérdida de confianza crítica o autorización obsoleta invalidan salida pendiente. Eventos inmutables y correcciones explícitas. La actualización ERP debe corresponder a la revisión correcta sin descontar inventario dos veces. Confirmar salida física por separado.

**Contratos:** orden/asignación, acuse, observación, discrepancia, corrección, autorización, salida y salud de dispositivos, versionados. ID único, folio, revisión, andén, sesión, dispositivo, tiempo UTC y recepción, secuencia y versión de esquema. Observaciones: modelo/versión, SKU o desconocido, dirección, confianza y referencia de evidencia. Deduplicación, detección de huecos, outbox transaccional/reintentos, reproducción y conciliación. [Ejemplo sintético](../../examples/assignment.json), no es un payload real de Odoo.

**Sin red:** conexión saliente autenticada o red privada, almacenamiento y cola durables. Seguir observando órdenes confirmadas si es seguro; indicar desconexión y no liberar hasta conciliación vigente y autorización. Definir contingencia supervisada independiente de IA. Recuperar eventos sin duplicar efectos.

**Decisiones abiertas:** comparar Jetson, mini PC GPU/iGPU y SBC con acelerador, medir latencia, FPS sostenidos, energía, tolerancia a polvo/temperatura, suministro, costo y soporte. Evaluar servidor local, nube e híbrido con residencia, conectividad, respaldos y costo total. Comparar diseño de empaque, OCR/códigos, seguimiento y sensores auxiliares; tarimas con sacos ocultos pueden requerir escaneo y conteo verificado. Inspeccionar acceso y resolución CCTV, luz, montaje y puntos ciegos; no asumir que las cámaras sirven para IA. Registrar decisiones con razones y mediciones.
