# 🛒 Tienda online — Base de datos relacional

Diseño e implementación de una BD para una tienda online, realizado como práctica del curso de **Sistemas Gestores de Bases de Datos** (FUNDAE).

El proyecto recorre el ciclo completo de diseño: **modelo entidad-relación → diagrama E-R → modelo relacional → script SQL**.

## 📌 Contenido

- [Descripción](#-descripción)
- [Modelo entidad-relación](#-modelo-entidad-relación)
- [Estructura de las tablas](#-estructura-de-las-tablas)
- [Reglas de integridad](#-reglas-de-integridad)
- [Cómo importar la base de datos](#-cómo-importar-la-base-de-datos)
- [Consultas de ejemplo](#-consultas-de-ejemplo)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Tecnologías](#-tecnologías)

## 📝 Descripción

La base de datos gestiona las tres entidades principales de una tienda online:

| Entidad | Descripción |
|---|---|
| **Cliente** | Persona que compra en la tienda |
| **Producto** | Artículo a la venta, con su precio y stock |
| **Pedido** | Compra realizada por un cliente en una fecha y con un estado |

Un pedido puede contener varios productos y un producto puede aparecer en varios pedidos (relación N:M), por lo que se resuelve con la tabla intermedia **`detalle_pedido`**.

## 🧩 Modelo entidad-relación

### Diagrama E-R (modelo conceptual)

![Diagrama E-R](docs/diagrama_er.png)

### Cardinalidades

| Relación | Cardinalidad | Lectura |
|---|---|---|
| Cliente — **realiza** — Pedido | 1:N | Un cliente puede realizar muchos pedidos; cada pedido pertenece a un único cliente |
| Pedido — **contiene** — Producto | N:M | Un pedido puede tener varios productos; un producto puede estar en varios pedidos |

La relación N:M se transforma en la tabla `detalle_pedido`, cuya clave primaria es compuesta `(id_pedido, id_producto)` y que guarda la `cantidad_producto` y el `precio_unitario` en el momento de la compra.

### Diagrama del modelo relacional (tablas y claves)

![Modelo relacional](docs/diagrama_relacional.svg)

> Este diagrama se generó con ayuda de una herramienta de IA a partir del script SQL y se revisó manualmente.

El documento completo del modelo está en [`docs/modelo_entidad_relacion.docx`](docs/modelo_entidad_relacion.docx).

## 🗂️ Estructura de las tablas

### `clientes`

| Campo | Tipo | Restricciones |
|---|---|---|
| `id_cliente` | INT | **PK**, AUTO_INCREMENT |
| `nombre` | VARCHAR(100) | NOT NULL |
| `apellidos` | VARCHAR(150) | NOT NULL |
| `email` | VARCHAR(100) | NOT NULL, **UNIQUE** |
| `direccion` | VARCHAR(150) | NULL |
| `telefono` | VARCHAR(15) | NULL |

### `productos`

| Campo | Tipo | Restricciones |
|---|---|---|
| `id_producto` | INT | **PK**, AUTO_INCREMENT |
| `nombre_producto` | VARCHAR(100) | NOT NULL |
| `descripcion` | TEXT | NULL |
| `precio` | DECIMAL(10,2) | NOT NULL, `CHECK (precio >= 0)` |
| `stock` | INT | NOT NULL, DEFAULT 0, `CHECK (stock >= 0)` |

### `pedidos`

| Campo | Tipo | Restricciones |
|---|---|---|
| `id_pedido` | INT | **PK**, AUTO_INCREMENT |
| `fecha_pedido` | DATETIME | NOT NULL, DEFAULT `current_timestamp()` |
| `estado_pedido` | VARCHAR(50) | NOT NULL, DEFAULT `'Pendiente'` |
| `id_cliente` | INT | NOT NULL, **FK** → `clientes.id_cliente` |

### `detalle_pedido`

| Campo | Tipo | Restricciones |
|---|---|---|
| `id_pedido` | INT | **PK**, **FK** → `pedidos.id_pedido` |
| `id_producto` | INT | **PK**, **FK** → `productos.id_producto` |
| `cantidad_producto` | INT | NOT NULL, `CHECK (cantidad_producto > 0)` |
| `precio_unitario` | DECIMAL(10,2) | NOT NULL, `CHECK (precio_unitario >= 0)` |

## 🔒 Reglas de integridad

- **Claves foráneas con actualización en cascada** (`ON UPDATE CASCADE`) en todas las relaciones.
- Al **borrar un pedido** se borran automáticamente sus líneas de detalle (`ON DELETE CASCADE`).
- **No se puede borrar** un cliente con pedidos ni un producto que aparezca en algún pedido (comportamiento `RESTRICT` por defecto), para no perder el historial de ventas.
- El **email** del cliente es único.
- Precio, stock y precio unitario no pueden ser negativos; la cantidad de un producto en un pedido debe ser mayor que 0.
- `precio_unitario` guarda el precio **en el momento de la compra**, de modo que cambiar el precio de un producto no altera pedidos antiguos.

## ⚙️ Cómo importar la base de datos

**Requisitos:** MariaDB 10.4+ o MySQL 8+ (probado con MariaDB 10.4.32 en XAMPP).

### Opción A — phpMyAdmin

1. Abre phpMyAdmin y crea una base de datos llamada `tienda_online` con cotejamiento `utf8mb4_spanish_ci`.
2. Selecciónala y ve a la pestaña **Importar**.
3. Elige el archivo `sql/tienda_online.sql` y pulsa **Continuar**.

### Opción B — Línea de comandos

```bash
mysql -u root -p -e "CREATE DATABASE IF NOT EXISTS tienda_online CHARACTER SET utf8mb4 COLLATE utf8mb4_spanish_ci;"
mysql -u root -p tienda_online < sql/tienda_online.sql
```

## 🔍 Consultas de ejemplo

**Total de cada pedido de un cliente**

```sql
SELECT p.id_pedido, p.fecha_pedido, p.estado_pedido,
       SUM(d.cantidad_producto * d.precio_unitario) AS total
FROM pedidos p
JOIN detalle_pedido d ON d.id_pedido = p.id_pedido
WHERE p.id_cliente = 1
GROUP BY p.id_pedido, p.fecha_pedido, p.estado_pedido;
```

**Productos más vendidos**

```sql
SELECT pr.nombre_producto, SUM(d.cantidad_producto) AS unidades_vendidas
FROM detalle_pedido d
JOIN productos pr ON pr.id_producto = d.id_producto
GROUP BY pr.id_producto, pr.nombre_producto
ORDER BY unidades_vendidas DESC;
```

**Clientes que todavía no han hecho ningún pedido**

```sql
SELECT c.id_cliente, c.nombre, c.apellidos, c.email
FROM clientes c
LEFT JOIN pedidos p ON p.id_cliente = c.id_cliente
WHERE p.id_pedido IS NULL;
```

## 📁 Estructura del repositorio

```
tienda-online/
├── README.md
├── sql/
│   └── tienda_online.sql
└── docs/
    ├── modelo_entidad_relacion.docx
    ├── diagrama_er.png
    └── diagrama_relacional.svg
```

## 🛠️ Tecnologías

- MariaDB / MySQL
- phpMyAdmin (XAMPP)
- SQL (DDL: tablas, claves, restricciones `CHECK`, integridad referencial)

## 👩‍💻 Autora

**Rocío Gallego** — Desarrolladora backend junior
[LinkedIn](https://www.linkedin.com/in/rociogallegom) · [GitHub](https://github.com/RocioGallego)
