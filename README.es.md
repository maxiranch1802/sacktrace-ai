# SackTrace AI

**IA local de código abierto para la verificación y trazabilidad de embarques industriales.**

[English](README.md) · [Arquitectura](docs/es/ARCHITECTURE.md) · [Hoja de ruta](docs/es/ROADMAP.md) · [Contribuir](CONTRIBUTING.md)

## Por qué existe
Busca cerrar la brecha entre la orden digital de despacho y la carga física de productos ensacados. Las plantas industriales pequeñas y medianas necesitan una verificación accesible y reproducible sin depender de procesar video en la nube o de plataformas propietarias de visión industrial.

Un futuro piloto evaluaría un andén industrial con datos autorizados. El diseño genérico contempla carga manual, bandas y montacargas, distintos pesos de empaque y visibilidad variable en industrias de ensacados.

## Estado: diseño y planificación
El responsable reporta pruebas iniciales de integración con Odoo. Sus resultados aún no se han publicado ni verificado independientemente. La visión artificial, precisión de conteo, conservación de evidencias, autorización y operación del piloto completo no están validadas. El repositorio inicial contiene diseño y planificación, no una aplicación funcional. No se afirman usuarios externos, descargas ni mejoras medidas.

## Capacidades previstas
- Recibir órdenes y asignaciones de andén versionadas desde un ERP; adaptador inicial propuesto: Odoo; versión y contratos por validar.
- Mostrar la orden, imprimir el folio y ofrecer pantalla exterior respetuosa de la privacidad.
- Detectar, identificar y contar sacos localmente; conciliar SKU y cantidad contra la orden.
- Admitir carga manual, bandas y montacargas; tratar expresamente oclusiones e incertidumbre.
- Alertar discrepancias, conservar autorización supervisada por humanos y evidencias restringidas con retención configurable (sujeta a una política de retención aprobada).
- Registrar eventos y KPI de carga, productividad, espera y discrepancias.
- Continuar procesamiento local ante cortes de red cuando sea posible, sin liberar con autorización ausente o desactualizada.

## Diseño y colaboración
Hardware, alojamiento central, reconocimiento y umbrales cuantitativos quedan por decidir. Consulta [requisitos](docs/es/REQUIREMENTS.md), [pruebas](docs/es/TESTING.md), [privacidad](docs/es/PRIVACY.md) e [indicadores](docs/es/KPIS.md). No publicar videos, datos empresariales ni credenciales. Consulta [CONTRIBUTING.md](CONTRIBUTING.md).

## Licencia
Apache-2.0. Véase [LICENSE](LICENSE). Las dependencias, modelos y datos de terceros requieren revisión independiente de licencia. No implica afiliación ni respaldo de Odoo ni de proveedores de IA.
