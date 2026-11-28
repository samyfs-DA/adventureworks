# AdventureWorks
Financial Performance Analysis

<img width="48" height="48" src="https://img.icons8.com/fluency/48/sql.png" alt="sql" title="SQL"/></br>
AdventureWorks is a financial enterprise. This project involved analyzing revenue, campaigns, ROI, and ROMI.

To resolve this project, we need the following tables:
- ventas_2017: Transaction table from 2017.
- productos: Catalog with attributes, cost, and price with ClaveProducto.
- productos_categorias: Product category and subcategory.
- clientes: Location and segment.
- territorios: Continent and country.
- campanas: Marketing spend for territory/campaign.

**Key Questions**
- How much are we earning per country?
- How profitable is each market considering the marketing expenses?

**Methology**
- **Data processing**: First, explore the database and check the join keys. Then, familiarize yourself with the database diagram. 
 
Some screenshots:

Code on ventas 2017:
```sql
SELECT
    *
FROM
    ventas_2017
LIMIT 10;
```
<img width="873" height="263" alt="image" src="https://github.com/user-attachments/assets/a7b8d75b-0f1b-4916-bdc3-bc32aa643c55" />

 
  - Second cleaning of data: this means removing null values and duplicates, then building a database for the join.
 
  Code:
```sql
  SELECT 
    v.numero_pedido AS numero_pedido, 
    v.clave_producto AS clave_producto, 
    p.nombre_producto AS producto, 
    pc.clave_categoria AS categoria, 
    v.cantidad_pedido AS cantidad,
    t.pais AS pais, 
    t.continente AS continente, 
    v.clave_territorio AS clave_territorio,
    COALESCE(p.precio_producto, 0) AS precio_venta,
    COALESCE(p.costo_producto, 0) AS costo
    FROM 
    ventas_2017 AS v
    LEFT JOIN productos AS p
      ON p.clave_producto = v.clave_producto
    LEFT JOIN productos_categorias AS pc
      ON p.clave_subcategoria = pc.clave_subcategoria
    LEFT JOIN territorios AS t 
      ON t.clave_territorio = v.clave_territorio;
 ```
   <img width="1070" height="397" alt="image" src="https://github.com/user-attachments/assets/174e22ae-bdf5-4964-a792-bd3790b15af5" />

  - Added two new columns to keep track of incoming and outgoing funds.
```sql
SELECT
    v.numero_pedido AS numero_pedido,
    v.clave_producto AS clave_producto,
    p.nombre_producto AS producto,
    pc.clave_categoria AS categoria,
    COALESCE(p.precio_producto, 0)  AS precio_producto,
    COALESCE(v.cantidad_pedido, 0)  AS cantidad_pedido,
    COALESCE(p.costo_producto, 0)   AS costo_producto,
    t.pais AS pais,
    t.continente AS continente,
    v.clave_territorio AS territorio,
    COALESCE(p.precio_producto, 0) * COALESCE(v.cantidad_pedido, 0) AS ingreso_total,
    COALESCE(p.costo_producto, 0) * COALESCE(v.cantidad_pedido, 0) AS costo_total
    FROM 
      ventas_2017 AS v
    JOIN productos AS p
      ON v.clave_producto = p.clave_producto
    LEFT JOIN productos_categorias AS pc
      ON p.clave_subcategoria = pc.clave_subcategoria
    LEFT JOIN territorios AS t
      ON v.clave_territorio = t.clave_territorio;
```
  <img width="1242" height="364" alt="image" src="https://github.com/user-attachments/assets/fcd1519a-b69e-4b12-a480-f47ae07790f6" />

  - Calculate revenue and cost per country.
    ```sql
    SELECT
    p.pais,
    p.clave_territorio,
    SUM(p.ingresos)::integer AS ingresos,
    SUM(p.costos)::integer AS costos,
    COALESCE(SUM(c.costo_campana), 0)::integer AS costo_campana,
    SUM(p.ingresos)::integer - SUM(p.costos)::integer AS beneficio_bruto,
        ((SUM(p.ingresos) - SUM(p.costos)) * 100.0)
        / NULLIF(SUM(p.ingresos), 0) AS margen_pct,
    ((SUM(p.ingresos) - SUM(p.costos)) * 100.0)
    / NULLIF(SUM(c.costo_campana), 0) AS roi_pct
    FROM pais_ingreso_costo AS p
    LEFT JOIN pais_campanas AS c
      ON p.clave_territorio = c.clave_territorio
    GROUP BY
      p.pais,
      p.clave_territorio
    ORDER BY
      p.clave_territorio, ingresos, costos;
    ```
  <img width="1159" height="250" alt="image" src="https://github.com/user-attachments/assets/eb21036f-ce90-49a0-aa9b-ff3c7abca72c" />

  - It is important to realize a QA. This is true for every analysis.
    ```sql
    SELECT 
    COUNT (*) AS productos_precio_no_valido
    FROM 
    productos
    WHERE costo_producto <= 0;
    ```
  
  <img width="348" height="93" alt="image" src="https://github.com/user-attachments/assets/eb5e5571-31bd-4130-a782-bacc66e081a4" />
  
  *This demonstrates that everything is fine, so you can proceed.*

  - The analysis is concluded with the export of results to Excel or Google Sheets for stakeholders' review. The format is comprehensive.

<img width="1872" height="680" alt="image" src="https://github.com/user-attachments/assets/89420c2a-f89a-4b52-b546-329d0ff5dd3e" />

[Proyecto 2_ Análisis financiero  SQL - Resumen ejecutivo.xlsx](https://github.com/user-attachments/files/28678562/Proyecto.2_.Analisis.financiero.SQL.-.Resumen.ejecutivo.xlsx)

