Caso de estudio: Plataforma de Business Intelligence para Grupo Arizona Gastronómica

Contexto

Grupo Arizona Gastronómica opera dos empresas restauranteras (Alfa y Beta) sobre FoxPro como sistema transaccional, sin ninguna capa analítica sobre esos datos. Toda la información gerencial dependía de reportes manuales en Excel, generados de forma puntual y sin trazabilidad histórica, lo que dificultaba el análisis de tendencias y la auditoría de operaciones.

Solución implementada

Infraestructura de datos (ETL)

Construí un pipeline ETL en Python que extrae directamente de los archivos DBF de FoxPro, que son la fuente de verdad operativa del negocio. El pipeline normaliza la información y la carga en PostgreSQL 15, desplegado en Docker.

El ETL soporta tres modos de ejecución: incremental, full y sync, adaptándose a distintas necesidades de actualización. Para tablas de gran volumen (más de un millón de filas), implementé lectura binaria vectorizada con NumPy, ya que la librería estándar dbfread solo capturaba alrededor del 45% de los registros en archivos de ese tamaño. La carga a PostgreSQL se realiza mediante COPY nativo, evitando inserciones fila por fila.

Capa de visualización

Desplegué Metabase como capa de visualización, accesible públicamente mediante Cloudflare Tunnel con dominio propio (metabase.arizona-bi.com). El servicio corre como servicio de Windows con inicio automático, permitiendo acceso desde cualquier dispositivo o ubicación sin exponer la infraestructura local directamente a internet.

Arquitectura de dashboards

Diseñé una estructura de colecciones replicada para cada empresa del grupo y consolidada a nivel corporativo, organizada en los siguientes módulos:


Ventas: facturación, formas de pago, rubros, evolución histórica y drill-through hasta el detalle de factura individual.
Compras: análisis por artículo, costo ponderado, comparativo de variación de precios entre periodos y análisis por proveedor.
Semáforo de costos: clasificación de productos del menú según su food cost frente al precio de venta, categorizados en verde, amarillo y rojo.
Inventario: drill-down de tres niveles (categoría, artículo, movimientos), con snapshots archivados automáticamente.
Producción y transformaciones: trazabilidad de subproductos derivados de materia prima.
Variación de costos de compra: evolución mensual del costo ponderado por artículo, con indicador de tendencia.


Reglas de negocio modeladas

El sistema encapsula lógica contable real del negocio, incluyendo conversión bolívar-dólar según la tasa de cambio aplicable a cada transacción, IVA al 16% sobre precio base, clasificación de movimientos de inventario en 18 tipos de salida distintos (consumo, requisiciones internas, transferencias entre empresas, mermas y desperdicio), y deduplicación de facturas con cobros de firma.

Resultado

El grupo pasó de reportes manuales en Excel, actualizados de forma esporádica, a una plataforma con datos prácticamente en tiempo real, accesible desde móvil o PC, con capacidad de drill-through hasta el nivel de transacción individual. La plataforma funciona tanto como herramienta operativa diaria para auditoría como base para decisiones gerenciales sobre costos y rentabilidad.

Tecnologías utilizadas

Python, NumPy, PostgreSQL 15, Docker, Metabase, Cloudflare Tunnel.

Rol

Diseñé y construí la infraestructura completa de forma íntegra como iniciativa propia: el pipeline ETL, el modelado de datos, el despliegue de la plataforma y la arquitectura de dashboards, dentro de mi rol de auditoría de operaciones y sistemas.
