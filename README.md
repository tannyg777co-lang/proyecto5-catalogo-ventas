# Proyecto 5: Catálogo y Ventas (PySpark)

Pipeline ETL con PySpark para la materia **Manejo Masivo de Datos** (UPQ, IDIA 222).
Une un catálogo de productos y fabricantes con 841,147 ventas reales y responde preguntas de negocio.

## ¿Qué resuelve?
1. Lee 3 CSV con separadores distintos (`pdi_product.csv` con `,`; `pdi_manufacturer.csv` y `pdi_sales.csv` con `;`).
2. Une ventas ↔ productos (ProductID) ↔ fabricantes (ManufacturerID) y comprueba que no se pierdan ni se dupliquen filas.
3. Saca el top 5 de fabricantes por ingreso y la categoría que más ingresa.
4. Marca cada venta como "Alta" (Revenue > 500) o "Normal" con `when/otherwise`.
5. Guarda el resultado en Parquet, lo vuelve a leer y responde con Spark SQL: ¿en qué país vende más cada fabricante?

## Cómo ejecutarlo
```bash
pip install pyspark jupyter
jupyter notebook catalogo_ventas.ipynb
```
La primera celda descarga los datos en `DATOS/` con `wget`. Esa carpeta no se sube al repo.

## Datos
Repositorio del profesor: [josepgarcia/datos](https://github.com/josepgarcia/datos)

## Equipo
- Tanny Geraldine Correa Chávez
- Azul Dalí Hernández Alarcón
- Francisco Emmanuel Hernández Jimenez
