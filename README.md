# Northwind: qué vende, quién compra y dónde crecer

Análisis de ventas con SQL sobre la base de ejemplo Northwind (1996-1998), con recomendaciones de negocio.

![Portada del proyecto](images/portada.png)

## Pregunta de negocio
¿Qué productos y clientes generan los ingresos, cómo evolucionan las ventas y dónde conviene crecer?

## Datos
- **Fuente:** base de datos de ejemplo Northwind (Microsoft), versión SQLite.
- **Tamaño:** 830 órdenes y 89 clientes con compras, entre 1996 y 1998.
- Son datos de práctica, no pertenecen a una empresa real.

## Herramientas
SQL (SQLite) con 39 consultas: JOINs, agregaciones, subconsultas y funciones de ventana. Presentación de resultados en PowerPoint.

## Hallazgos principales
- Los 3 mejores clientes concentran **25.2%** de las ventas.
- Un solo producto, Côte de Blaye, representa **11.2%** de las ventas.
- EE. UU. y Alemania concentran **37.6%** de los ingresos.
- Las ventas mensuales de enero a abril de 1998 (105.6 K) casi duplican el promedio mensual de 1997 (51.4 K). Compara cuatro meses de 1998 contra el promedio de un año completo, así que conviene leerlo con cautela.
- Un vendedor, Margaret Peacock, lidera en ventas.

## Recomendaciones
1. **Proteger lo que funciona:** reforzar inventario y promoción de Beverages y Dairy Products, y vigilar la dependencia de Côte de Blaye.
2. **Diversificar clientes y mercados:** activar a los clientes registrados que aún no compran y crecer fuera de EE. UU. y Alemania.
3. **Replicar al mejor equipo:** documentar las prácticas de Margaret Peacock y de los empleados top.

## Contenido del repositorio
```
northwind-analisis-ventas-sql/
├── README.md
├── sql/consultas.sql        # las 39 consultas, comentadas
├── docs/Northwind_Analisis_de_ventas.pdf   # presentación completa
└── images/                  # capturas de las diapositivas
```

## Cómo reproducirlo
1. Descarga la base Northwind en formato SQLite.
2. Ábrela con [DB Browser for SQLite](https://sqlitebrowser.org/).
3. Ejecuta las consultas de `sql/consultas.sql` y compara con la presentación.

## Autor
**Héctor David Medina Ruiz**, analista de datos junior
[LinkedIn](https://www.linkedin.com/in/h%C3%A9ctor-david-medina-ruiz-784467406/) · hectordavidmedinaruiz@gmail.com
