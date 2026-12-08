# Proyecto Práctico: Análisis de Ventas en Retail

## 1. Objetivo
Analizar el comportamiento de ventas, líneas de producto, sucursales, evolución temporal y calificación de clientes (`rating`) a partir de un dataset de supermercado utilizando Python y SQL.

## 2. Estructura del proyecto
- `data/raw/`: Datos originales sin modificar.
- `data/processed/`: Dataset limpio (`ventas_limpias.csv`) con variables derivadas.
- `notebooks/`: Cuaderno de auditoría, limpieza, análisis (Pandas + SQL) y visualización.
- `reports/`: Gráficos exportados en `.png`.

## 3. Herramientas utilizadas
- Python, Pandas, Matplotlib, Seaborn, Jupyter Notebook y SQLite (`sqlite3`).

## 4. Hallazgos clave
- **Línea líder en facturación:** `Home & Lifestyle`.
- **Sucursal con mayores ventas:** `Brooklyn`.
- **Calificación (`rating`):** Mayor promedio en `Food & Beverages`; distribución general concentrada entre `6` y `8`.
- **Evolución diaria:** Caída de ventas observada entre mayo y septiembre.
- **Monto de venta:** Mayor volumen de transacciones en montos bajos.

## 5. Limitaciones y próximos pasos
- El dataset no incluye costos ni márgenes de ganancia, por lo que no se mide rentabilidad neta.
- El análisis descriptivo muestra patrones y no establece por sí solo relaciones causales.
