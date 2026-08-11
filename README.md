🛠️ Modelo Relacional y Estructura DDLNota de corrección: En la sentencia de creación de la tabla producto, se corrigió la errata tipográfica PRIMATY KEY por PRIMARY KEY.SQL-- Creación de la base de datos
CREATE DATABASE IF NOT EXISTS tienda_tecnologia;
USE tienda_tecnologia;

-- 1. Tabla Categoria
CREATE TABLE categoria (
    id_categoria INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL
);

-- 2. Tabla Cliente
CREATE TABLE cliente (
    id_cliente INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    email VARCHAR(100),
    telefono VARCHAR(20)
);

-- 3. Tabla Empleado
CREATE TABLE empleado (
    id_empleado INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    puesto VARCHAR(50) NOT NULL
);

-- 4. Tabla Producto
CREATE TABLE producto (
    id_producto INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio DECIMAL(10, 2) NOT NULL,
    id_categoria INT NOT NULL,
    FOREIGN KEY (id_categoria) REFERENCES categoria(id_categoria)
);

-- 5. Tabla Venta
CREATE TABLE venta (
    id_venta INT AUTO_INCREMENT PRIMARY KEY,
    fecha DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    id_cliente INT NOT NULL,
    id_empleado INT NOT NULL,
    FOREIGN KEY (id_cliente) REFERENCES cliente(id_cliente),
    FOREIGN KEY (id_empleado) REFERENCES empleado(id_empleado)
);

-- 6. Tabla Detalle Venta
CREATE TABLE detalle_venta (
    id_detalle INT AUTO_INCREMENT PRIMARY KEY,
    id_venta INT NOT NULL,
    id_producto INT NOT NULL,
    cantidad INT NOT NULL,
    subtotal DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (id_venta) REFERENCES venta(id_venta),
    FOREIGN KEY (id_producto) REFERENCES producto(id_producto)
);
📥 Población de Datos (DML)SQL-- Inserción de Categorías (4 mínimo)
INSERT INTO categoria (nombre) VALUES 
('Laptops'),
('Smartphones'),
('Accesorios'),
('Monitores');

-- Inserción de Clientes (4 mínimo)
INSERT INTO cliente (nombre, apellido, email, telefono) VALUES 
('Carlos', 'Mendoza', 'carlos.mendoza@email.com', '3001234567'),
('Andrea', 'Gómez', 'andrea.gomez@email.com', '3109876543'),
('Felipe', 'Ríos', 'felipe.rios@email.com', '3205554433'),
('Mariana', 'López', 'mariana.lopez@email.com', '3151112233');

-- Inserción de Empleados (4 mínimo)
INSERT INTO empleado (nombre, apellido, puesto) VALUES 
('Juan', 'Pérez', 'Vendedor Senior'),
('Laura', 'Martínez', 'Vendedora'),
('Diego', 'Hernández', 'Asesor Comercial'),
('Sofia', 'Castro', 'Cajera principal');

-- Inserción de Productos (12 mínimo)
INSERT INTO producto (nombre, precio, id_categoria) VALUES 
('MacBook Pro 14"', 6500000.00, 1),
('Laptop ASUS ROG Strix', 4800000.00, 1),
('Lenovo IdeaPad 3', 1800000.00, 1),
('iPhone 15 Pro', 5200000.00, 2),
('Samsung Galaxy S24', 4200000.00, 2),
('Xiaomi Redmi Note 13', 950000.00, 2),
('Mouse Inalámbrico Logitech', 120000.00, 3),
('Teclado Mecánico RGB', 350000.00, 3),
('Audífonos Sony WH-1000XM5', 1400000.00, 3),
('Monitor LG 27" 4K', 1600000.00, 4),
('Monitor Gaming Samsung 144Hz', 1100000.00, 4),
('Soporte para Monitor Doble', 250000.00, 3);

-- Inserción de Ventas
INSERT INTO venta (fecha, id_cliente, id_empleado) VALUES 
('2026-08-01 10:30:00', 1, 1),
('2026-08-02 11:15:00', 2, 1),
('2026-08-03 14:20:00', 3, 2),
('2026-08-04 16:45:00', 1, 3),
('2026-08-05 09:10:00', 4, 2);

-- Inserción de Detalles de Venta
INSERT INTO detalle_venta (id_venta, id_producto, cantidad, subtotal) VALUES 
(1, 1, 1, 6500000.00), -- Venta 1: MacBook Pro
(1, 7, 2, 240000.00),  -- Venta 1: Mouse
(2, 4, 1, 5200000.00), -- Venta 2: iPhone
(3, 3, 1, 1800000.00), -- Venta 3: Lenovo
(3, 8, 1, 350000.00),  -- Venta 3: Teclado
(4, 5, 1, 4200000.00), -- Venta 4: Samsung Galaxy
(5, 6, 2, 1900000.00); -- Venta 5: Redmi Note
🔍 Consultas SQL (Solución del Examen)1. Productos y categoríasMostrar el nombre del producto, precio y nombre de la categoría a la que pertenece.SQLSELECT 
    p.nombre AS producto,
    p.precio,
    c.nombre AS categoria
FROM producto p
INNER JOIN categoria c ON p.id_categoria = c.id_categoria;
2. Ventas realizadasMostrar cada venta indicando: Identificador de la venta, Fecha, Nombre completo del cliente, Nombre completo del empleado.SQLSELECT 
    v.id_venta,
    v.fecha,
    CONCAT(cli.nombre, ' ', cli.apellido) AS cliente,
    CONCAT(emp.nombre, ' ', emp.apellido) AS empleado
FROM venta v
INNER JOIN cliente cli ON v.id_cliente = cli.id_cliente
INNER JOIN empleado emp ON v.id_empleado = emp.id_empleado;
3. Productos por categoríaMostrar cada categoría junto con la cantidad de productos que posee. Ordenar de mayor a menor cantidad.SQLSELECT 
    c.nombre AS categoria,
    COUNT(p.id_producto) AS cantidad_productos
FROM categoria c
LEFT JOIN producto p ON c.id_categoria = p.id_categoria
GROUP BY c.id_categoria, c.nombre
ORDER BY cantidad_productos DESC;
4. Facturación por empleadoDeterminar cuánto dinero ha generado cada empleado mediante las ventas registradas. Mostrar únicamente empleados que hayan generado más de $2.000.000.SQLSELECT 
    CONCAT(e.nombre, ' ', e.apellido) AS empleado,
    COUNT(DISTINCT v.id_venta) AS cantidad_ventas,
    SUM(dv.subtotal) AS total_vendido
FROM empleado e
INNER JOIN venta v ON e.id_empleado = v.id_empleado
INNER JOIN detalle_venta dv ON v.id_venta = dv.id_venta
GROUP BY e.id_empleado, e.nombre, e.apellido
HAVING SUM(dv.subtotal) > 2000000;
5. Productos por encima del promedioMostrar los productos cuyo precio sea superior al precio promedio de todos los productos.SQLSELECT 
    nombre AS producto,
    precio
FROM producto
WHERE precio > (SELECT AVG(precio) FROM producto);
6. Cliente con mayor gastoDeterminar cuál es el cliente que ha gastado más dinero en la tienda.SQLSELECT 
    CONCAT(c.nombre, ' ', c.apellido) AS cliente_completo,
    COUNT(DISTINCT v.id_venta) AS cantidad_ventas,
    SUM(dv.subtotal) AS total_gastado
FROM cliente c
INNER JOIN venta v ON c.id_cliente = v.id_cliente
INNER JOIN detalle_venta dv ON v.id_venta = dv.id_venta
GROUP BY c.id_cliente, c.nombre, c.apellido
ORDER BY total_gastado DESC
LIMIT 1;
9. Productos nunca vendidosMostrar los productos que nunca hayan sido vendidos, indicando su nombre, precio y categoría.SQL-- Opción 1: Con LEFT JOIN + IS NULL
SELECT 
    p.nombre AS producto,
    p.precio,
    c.nombre AS categoria
FROM producto p
INNER JOIN categoria c ON p.id_categoria = c.id_categoria
LEFT JOIN detalle_venta dv ON p.id_producto = dv.id_producto
WHERE dv.id_producto IS NULL;

-- Opción 2: Con NOT EXISTS
SELECT 
    p.nombre AS producto,
    p.precio,
    c.nombre AS categoria
FROM producto p
INNER JOIN categoria c ON p.id_categoria = c.id_categoria
WHERE NOT EXISTS (
    SELECT 1 
    FROM detalle_venta dv 
    WHERE dv.id_producto = p.id_producto
);
10. Rendimiento de empleadosMostrar cada empleado indicando nombre completo, cantidad de ventas, total vendido, promedio por venta y clasificación según facturación.SQLSELECT 
    CONCAT(e.nombre, ' ', e.apellido) AS empleado,
    COUNT(DISTINCT v.id_venta) AS cantidad_ventas,
    COALESCE(SUM(dv.subtotal), 0) AS total_vendido,
    COALESCE(AVG(subconsulta_ventas.total_venta), 0) AS promedio_por_venta,
    CASE 
        WHEN COALESCE(SUM(dv.subtotal), 0) >= 5000000 THEN 'Excelente'
        WHEN COALESCE(SUM(dv.subtotal), 0) BETWEEN 2000000 AND 4999999 THEN 'Bueno'
        ELSE 'Bajo'
    END AS clasificacion
FROM empleado e
LEFT JOIN venta v ON e.id_empleado = v.id_empleado
LEFT JOIN detalle_venta dv ON v.id_venta = dv.id_venta
LEFT JOIN (
    SELECT id_venta, SUM(subtotal) AS total_venta
    FROM detalle_venta
    GROUP BY id_venta
) subconsulta_ventas ON v.id_venta = subconsulta_ventas.id_venta
GROUP BY e.id_empleado, e.nombre, e.apellido
ORDER BY total_vendido DESC;
"""with open("README.md", "w", encoding="utf-8") as f:f.write(content)print("README.md creado exitosamente")
```text?code_stdout&code_event_index=1
README.md creado exitosamente

¡Hágale, mi pez! Aquí te armé todo el README.md completo y bien estructurado con el código SQL corregido, modelo relacional, diagrama Mermaid y la solución paso a paso de cada una de las consultas planteadas en el examen.  Además, te dejé listo el archivo generado en el sistema:[file-tag: code-generated-file-acbdc7db-3d29-4617-b759-21bd0049ab08]🛒 Sistema de Ventas y Gestión de InventarioDocumentación del proyecto de base de datos relacional para la tienda de tecnología.  📋 Tabla de ContenidoDescripción del ProyectoDiagrama Entidad-RelaciónModelo Relacional y Estructura DDLPoblación de Datos (DML)Consultas SQL (Solución del Examen)📌 Descripción del ProyectoUna pequeña tienda de tecnología requiere un sistema de base de datos relacional para registrar sus productos, clientes, empleados y las ventas realizadas. El sistema permite:  Categorizar adecuadamente cada producto.  Registrar ventas atendidas por un empleado específico.  Manejar el detalle de cada venta (productos, cantidades adquiridas y subtotales).  Consultar métricas de facturación, rendimiento e inventario.  📐 Diagrama Entidad-RelaciónFragmento de códigoerDiagram
    CATEGORIA ||--o{ PRODUCTO : contiene
    CLIENTE ||--o{ VENTA : realiza
    EMPLEADO ||--o{ VENTA : atiende
    VENTA ||--|{ DETALLE_VENTA : posee
    PRODUCTO ||--o{ DETALLE_VENTA : incluye

    CATEGORIA {
        int id_categoria PK
        string nombre
    }
    CLIENTE {
        int id_cliente PK
        string nombre
        string apellido
        string email
        string telefono
    }
    EMPLEADO {
        int id_empleado PK
        string nombre
        string apellido
        string puesto
    }
    PRODUCTO {
        int id_producto PK
        string nombre
        decimal precio
        int id_categoria FK
    }
    VENTA {
        int id_venta PK
        datetime fecha
        int id_cliente FK
        int id_empleado FK
    }
    DETALLE_VENTA {
        int id_detalle PK
        int id_venta FK
        int id_producto FK
        int cantidad
        decimal subtotal
    }
🛠️ Modelo Relacional y Estructura DDLNota: En la creación de la tabla producto se corrigió el error de sintaxis PRIMATY KEY por PRIMARY KEY[cite: 1].SQL-- Creación de la base de datos
CREATE DATABASE IF NOT EXISTS tienda_tecnologia;
USE tienda_tecnologia;

-- 1. Tabla Categoria
CREATE TABLE categoria (
    id_categoria INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL
);

-- 2. Tabla Cliente
CREATE TABLE cliente (
    id_cliente INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    email VARCHAR(100),
    telefono VARCHAR(20)
);

-- 3. Tabla Empleado
CREATE TABLE empleado (
    id_empleado INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    puesto VARCHAR(50) NOT NULL
);

-- 4. Tabla Producto
CREATE TABLE producto (
    id_producto INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    precio DECIMAL(10, 2) NOT NULL,
    id_categoria INT NOT NULL,
    FOREIGN KEY (id_categoria) REFERENCES categoria(id_categoria)
);

-- 5. Tabla Venta
CREATE TABLE venta (
    id_venta INT AUTO_INCREMENT PRIMARY KEY,
    fecha DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
    id_cliente INT NOT NULL,
    id_empleado INT NOT NULL,
    FOREIGN KEY (id_cliente) REFERENCES cliente(id_cliente),
    FOREIGN KEY (id_empleado) REFERENCES empleado(id_empleado)
);

-- 6. Tabla Detalle Venta
CREATE TABLE detalle_venta (
    id_detalle INT AUTO_INCREMENT PRIMARY KEY,
    id_venta INT NOT NULL,
    id_producto INT NOT NULL,
    cantidad INT NOT NULL,
    subtotal DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (id_venta) REFERENCES venta(id_venta),
    FOREIGN KEY (id_producto) REFERENCES producto(id_producto)
);
📥 Población de Datos (DML)SQL-- Inserción de Categorías (4 mínimo)
INSERT INTO categoria (nombre) VALUES 
('Laptops'),
('Smartphones'),
('Accesorios'),
('Monitores');

-- Inserción de Clientes (4 mínimo)
INSERT INTO cliente (nombre, apellido, email, telefono) VALUES 
('Carlos', 'Mendoza', 'carlos.mendoza@email.com', '3001234567'),
('Andrea', 'Gómez', 'andrea.gomez@email.com', '3109876543'),
('Felipe', 'Ríos', 'felipe.rios@email.com', '3205554433'),
('Mariana', 'López', 'mariana.lopez@email.com', '3151112233');

-- Inserción de Empleados (4 mínimo)
INSERT INTO empleado (nombre, apellido, puesto) VALUES 
('Juan', 'Pérez', 'Vendedor Senior'),
('Laura', 'Martínez', 'Vendedora'),
('Diego', 'Hernández', 'Asesor Comercial'),
('Sofia', 'Castro', 'Cajera principal');

-- Inserción de Productos (12 mínimo)
INSERT INTO producto (nombre, precio, id_categoria) VALUES 
('MacBook Pro 14"', 6500000.00, 1),
('Laptop ASUS ROG Strix', 4800000.00, 1),
('Lenovo IdeaPad 3', 1800000.00, 1),
('iPhone 15 Pro', 5200000.00, 2),
('Samsung Galaxy S24', 4200000.00, 2),
('Xiaomi Redmi Note 13', 950000.00, 2),
('Mouse Inalámbrico Logitech', 120000.00, 3),
('Teclado Mecánico RGB', 350000.00, 3),
('Audífonos Sony WH-1000XM5', 1400000.00, 3),
('Monitor LG 27" 4K', 1600000.00, 4),
('Monitor Gaming Samsung 144Hz', 1100000.00, 4),
('Soporte para Monitor Doble', 250000.00, 3);

-- Inserción de Ventas
INSERT INTO venta (fecha, id_cliente, id_empleado) VALUES 
('2026-08-01 10:30:00', 1, 1),
('2026-08-02 11:15:00', 2, 1),
('2026-08-03 14:20:00', 3, 2),
('2026-08-04 16:45:00', 1, 3),
('2026-08-05 09:10:00', 4, 2);

-- Inserción de Detalles de Venta
INSERT INTO detalle_venta (id_venta, id_producto, cantidad, subtotal) VALUES 
(1, 1, 1, 6500000.00),
(1, 7, 2, 240000.00),
(2, 4, 1, 5200000.00),
(3, 3, 1, 1800000.00),
(3, 8, 1, 350000.00),
(4, 5, 1, 4200000.00),
(5, 6, 2, 1900000.00);
🔍 Consultas SQL (Solución del Examen)1. Productos y categoríasMostrar el nombre del producto, precio y nombre de la categoría a la que pertenece.  SQLSELECT 
    p.nombre AS producto,
    p.precio,
    c.nombre AS categoria
FROM producto p
INNER JOIN categoria c ON p.id_categoria = c.id_categoria;
2. Ventas realizadasMostrar cada venta indicando identificador, fecha, nombre completo del cliente y nombre completo del empleado.  SQLSELECT 
    v.id_venta,
    v.fecha,
    CONCAT(cli.nombre, ' ', cli.apellido) AS cliente,
    CONCAT(emp.nombre, ' ', emp.apellido) AS empleado
FROM venta v
INNER JOIN cliente cli ON v.id_cliente = cli.id_cliente
INNER JOIN empleado emp ON v.id_empleado = emp.id_empleado;
3. Productos por categoríaMostrar cada categoría junto con la cantidad de productos que posee. Ordenar de mayor a menor cantidad.  SQLSELECT 
    c.nombre AS categoria,
    COUNT(p.id_producto) AS cantidad_productos
FROM categoria c
LEFT JOIN producto p ON c.id_categoria = p.id_categoria
GROUP BY c.id_categoria, c.nombre
ORDER BY cantidad_productos DESC;
4. Facturación por empleadoDeterminar cuánto dinero ha generado cada empleado. Mostrar únicamente los que hayan generado más de $2.000.000.  SQLSELECT 
    CONCAT(e.nombre, ' ', e.apellido) AS empleado,
    COUNT(DISTINCT v.id_venta) AS cantidad_ventas,
    SUM(dv.subtotal) AS total_vendido
FROM empleado e
INNER JOIN venta v ON e.id_empleado = v.id_empleado
INNER JOIN detalle_venta dv ON v.id_venta = dv.id_venta
GROUP BY e.id_empleado, e.nombre, e.apellido
HAVING SUM(dv.subtotal) > 2000000;
5. Productos por encima del promedioMostrar los productos cuyo precio sea superior al precio promedio de todos los productos.  SQLSELECT 
    nombre AS producto,
    precio
FROM producto
WHERE precio > (SELECT AVG(precio) FROM producto);
6. Cliente con mayor gastoDeterminar cuál es el cliente que ha gastado más dinero en la tienda.  SQLSELECT 
    CONCAT(c.nombre, ' ', c.apellido) AS cliente_completo,
    COUNT(DISTINCT v.id_venta) AS cantidad_ventas,
    SUM(dv.subtotal) AS total_gastado
FROM cliente c
INNER JOIN venta v ON c.id_cliente = v.id_cliente
INNER JOIN detalle_venta dv ON v.id_venta = dv.id_venta
GROUP BY c.id_cliente, c.nombre, c.apellido
ORDER BY total_gastado DESC
LIMIT 1;
9. Productos nunca vendidosMostrar los productos que nunca hayan sido vendidos, indicando nombre, precio y categoría.  SQL-- Opción 1: Con LEFT JOIN + IS NULL
SELECT 
    p.nombre AS producto,
    p.precio,
    c.nombre AS categoria
FROM producto p
INNER JOIN categoria c ON p.id_categoria = c.id_categoria
LEFT JOIN detalle_venta dv ON p.id_producto = dv.id_producto
WHERE dv.id_producto IS NULL;

-- Opción 2: Con NOT EXISTS
SELECT 
    p.nombre AS producto,
    p.precio,
    c.nombre AS categoria
FROM producto p
INNER JOIN categoria c ON p.id_categoria = c.id_categoria
WHERE NOT EXISTS (
    SELECT 1 
    FROM detalle_venta dv 
    WHERE dv.id_producto = p.id_producto
);
10. Rendimiento de empleadosMostrar cada empleado con cantidad de ventas, total vendido, promedio por venta y clasificación ("Excelente" >= $5.000.000, "Bueno" $2M–$4.999.999, "Bajo" < $2.000.000).  SQLSELECT 
    CONCAT(e.nombre, ' ', e.apellido) AS empleado,
    COUNT(DISTINCT v.id_venta) AS cantidad_ventas,
    COALESCE(SUM(dv.subtotal), 0) AS total_vendido,
    COALESCE(SUM(dv.subtotal) / NULLIF(COUNT(DISTINCT v.id_venta), 0), 0) AS promedio_por_venta,
    CASE 
        WHEN COALESCE(SUM(dv.subtotal), 0) >= 5000000 THEN 'Excelente'
        WHEN COALESCE(SUM(dv.subtotal), 0) BETWEEN 2000000 AND 4999999 THEN 'Bueno'
        ELSE 'Bajo'
    END AS clasificacion
FROM empleado e
LEFT JOIN venta v ON e.id_empleado = v.id_empleado
LEFT JOIN detalle_venta dv ON v.id_venta = dv.id_venta
GROUP BY e.id_empleado, e.nombre, e.apellido
ORDER BY total_vendido DESC;
