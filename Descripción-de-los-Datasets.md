El proyecto utiliza dos datasets de entrada, generados sintéticamente con Faker, y una base de datos SQLite, y genera un dataset final combinando los datasets iniciales:
Dataset de Ventas:


Origen: Archivo CSV generado por crear_dataset.py (dataset_ventas_30000.csv).
Registros: 30,000.
Descripción: Contiene información detallada sobre transacciones de ventas realizadas en los últimos 3 años.
Columnas:
ID_Venta: Identificador único de la venta.
ID_Cliente: Identificador del cliente (clave foránea para relacionar con clientes).
ID_Empleado: Identificador del empleado.
ID_Tienda: Identificador de la tienda.
Fecha_Venta: Fecha de la transacción.
Producto: Nombre del producto vendido.
Categoria: Categoría del producto.
Cantidad: Unidades vendidas.
Precio_Unitario: Precio por unidad del producto.
Total_Venta: Venta total (Cantidad * Precio_Unitario).
Region: Región de la tienda donde se realizó la venta.
Año_Venta: Año de la venta (extraído de Fecha_Venta).
Mes_Venta: Mes de la venta (extraído de Fecha_Venta).
Dia_Semana_Venta: Día de la semana de la venta (extraído de Fecha_Venta).
Dataset de Clientes:


Origen: Archivo CSV generado por crear_dataset.py (dataset_clientes_5000.csv).
Registros: 5,000.
Descripción: Contiene información demográfica de los clientes.
Columnas:
ID_Cliente: Identificador único del cliente (clave primaria).
Nombre_Cliente: Nombre completo del cliente.
Email_Cliente: Correo electrónico del cliente.
Ciudad_Cliente: Ciudad de residencia del cliente.
Pais_Cliente: País de residencia del cliente.
Base de Datos de Ventas y Clientes:


Origen: Base de datos SQLite generada por crear_bd.py (ventas_clientes.db).
Descripción: Almacena la información de los clientes.
Tablas:
clientes: Contiene los mismos datos que dataset_clientes_5000.csv, cargados desde el CSV.
Dataset Final (dataset_final.csv):


Origen: Generado en trabajo_final.ipynb.
Descripción: Resulta de la combinación (merge) de df_ventas y df_clientes usando ID_Cliente como clave. Este es el dataset principal utilizado para las visualizaciones y análisis en el notebook.