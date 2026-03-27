# Sistema de Gestión de Pedidos e Inventario 📦

Este repositorio contiene el diseño y la documentación de la base de datos para un sistema de ventas, pedidos y control de existencias. El modelo está diseñado para garantizar la integridad referencial y la escalabilidad del catálogo de productos.

---

## 📊 Diagrama Entidad-Relación (ERD)

El modelo se compone de 6 tablas principales que gestionan el flujo desde la catalogación del producto hasta la facturación al cliente.

### Diccionario de Datos

#### 👤 Clientes
| Campo | Tipo | Restricción | Descripción |
| :--- | :--- | :--- | :--- |
| `ID` | INT | **PK** | Identificador único del cliente. |
| `Nombre` | VARCHAR(30) | NN | Nombre completo del cliente. |
| `Teléfono` | VARCHAR(14) | NN | Número de contacto. |
| `Dirección` | VARCHAR(30) | NN | Dirección física de envío. |

#### 🛒 Pedidos / Orden
| Tabla | Campo | Tipo | Relación |
| :--- | :--- | :--- | :--- |
| **Pedidos** | `ID_Clientes` | INT | **FK** -> Clientes(ID) |
| **Pedidos** | `Fecha` | DATETIME | NN | Registro de tiempo de la compra. |
| **Orden** | `ID_Pedido` | INT | **FK** -> Pedidos(ID) |

#### 🏷️ Productos y Categorías
| Campo | Tipo | Restricción | Descripción |
| :--- | :--- | :--- | :--- |
| `ID_Categoría` | INT | **FK** | Categoría a la que pertenece el producto. |
| `Precio` | DECIMAL(6,2) | NN | Costo unitario del producto. |
| `Existencias` | INT | NN | Stock disponible en almacén. |
| `Descripción` | TEXT | N | Detalle extendido del producto. |

---

## 🔗 Relaciones y Cardinalidad

El diseño sigue las siguientes reglas de negocio:

1.  **Clientes a Pedidos ($1:N$):** Un cliente puede realizar múltiples pedidos a lo largo del tiempo.
2.  **Categoría a Producto ($1:N$):** Una categoría (ej. "Electrónica") puede agrupar múltiples productos.
3.  **Producto a Detalle ($N:1$):** Varios registros de detalles de venta pueden referenciar al mismo producto.
4.  **Orden a Detalle ($N:1$):** Una orden se desglosa en múltiples líneas de detalle para especificar qué se compró.

---

## 🛠️ Especificaciones Técnicas

*   **Integridad de Datos:** Uso de `NOT NULL` (NN) en campos críticos para evitar registros huérfanos.
*   **Precisión Financiera:** El campo `Precio` utiliza `DECIMAL(6,2)` para evitar errores de redondeo comunes en tipos `FLOAT`.
*   **Escalabilidad:** La separación de `Pedidos`, `Orden` y `Detalle` permite un historial de transacciones granular.

---
> **Nota:** Este diseño es ideal para implementar en motores de base de datos relacionales como MySQL, PostgreSQL o SQL Server.