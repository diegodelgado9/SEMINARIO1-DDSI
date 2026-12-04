# Seminario 1 — Gestión de Pedidos con Oracle

Este proyecto implementa una aplicación interactiva en Python para trabajar con una base de datos Oracle y demostrar el uso de transacciones, `SAVEPOINT`, `COMMIT`, `ROLLBACK` y bloqueo de filas mediante `FOR UPDATE`.

## Objetivos

- Conectar una aplicación Python a Oracle.
- Crear y eliminar tablas.
- Insertar datos iniciales.
- Gestionar pedidos y sus detalles.
- Controlar el stock disponible.
- Mantener la coherencia mediante transacciones.
- Gestionar errores y desconexiones de forma segura.

## Estructura del repositorio

```text
SEMINARIO1-DDSI/
├── doc/
│   └── PRÁCTICAS-DDSI.pdf
└── src/
    ├── main.py
    ├── connect.py
    ├── esquema.py
    └── transacciones.py
```

| Archivo | Función |
|---|---|
| `main.py` | Programa principal y menús |
| `connect.py` | Conexión y desconexión de Oracle |
| `esquema.py` | Creación del esquema y visualización de datos |
| `transacciones.py` | Operaciones relacionadas con pedidos y stock |
| `doc/PRÁCTICAS-DDSI.pdf` | Enunciado completo de la práctica |

## Modelo de datos

### Tabla `Stock`

Contiene los productos y las unidades disponibles.

| Columna | Tipo | Descripción |
|---|---|---|
| `Cproducto` | `NUMBER` | Identificador del producto. Clave primaria |
| `Cantidad` | `NUMBER` | Unidades disponibles |

### Tabla `Pedido`

Contiene la información principal de cada pedido.

| Columna | Tipo | Descripción |
|---|---|---|
| `Cpedido` | `NUMBER` | Identificador del pedido. Clave primaria |
| `Ccliente` | `NUMBER` | Identificador del cliente |
| `Fecha_pedido` | `DATE` | Fecha de creación del pedido |

### Tabla `Detalle_Pedido`

Relaciona cada pedido con los productos solicitados.

| Columna | Tipo | Descripción |
|---|---|---|
| `Cpedido` | `NUMBER` | Pedido al que pertenece el detalle |
| `Cproducto` | `NUMBER` | Producto solicitado |
| `Cantidad` | `NUMBER` | Unidades solicitadas |

La clave primaria está formada por (`Cpedido`, `Cproducto`). Existen claves foráneas hacia `Pedido` y `Stock`.

## Requisitos

- Python 3.
- Acceso a la red de la Universidad de Granada.
- Usuario y contraseña válidos de Oracle.
- Biblioteca `python-oracledb`.

Instalación:

```bash
pip install oracledb
```

## Ejecución

Situarse en la carpeta `src`:

```bash
cd src
python main.py
```

Al iniciar el programa se solicitará:

```text
Usuario:
Contraseña:
```

La contraseña se solicita mediante `getpass`, por lo que no aparece durante la escritura.

La aplicación se conecta al servidor Oracle de la ETSIIT:

```text
Host: oracle0.ugr.es
Puerto: 1521
Servicio: practbd
```

## Menú principal

```text
1. Borrar y crear tablas (con stock inicial)
2. Dar de alta nuevo pedido
3. Mostrar contenido de las tablas
4. Salir
```

### 1. Crear tablas

Esta opción:

1. Elimina las tablas existentes.
2. Crea `Stock`, `Pedido` y `Detalle_Pedido`.
3. Inserta diez productos iniciales.
4. Confirma los cambios mediante `COMMIT`.

| Producto | Stock |
|---:|---:|
| 1 | 100 |
| 2 | 50 |
| 3 | 200 |
| 4 | 15 |
| 5 | 75 |
| 6 | 0 |
| 7 | 150 |
| 8 | 20 |
| 9 | 300 |
| 10 | 5 |

### 2. Dar de alta un pedido

Solicita el código del pedido y el código del cliente. Después aparece el submenú de gestión del pedido.

### 3. Mostrar tablas

Muestra el contenido completo de `Stock`, `Pedido` y `Detalle_Pedido`.

### 4. Salir

Cierra el cursor y la conexión. También ejecuta un `ROLLBACK` preventivo.

## Gestión de un pedido

```text
1. Añadir detalle de producto
2. Eliminar todos los detalles de producto
3. Cancelar pedido
4. Finalizar pedido
```

### Añadir detalle

El usuario introduce el código del producto y la cantidad. El programa comprueba:

- Que la cantidad sea positiva.
- Que el producto exista.
- Que exista suficiente stock.
- Que el producto no esté ya añadido al pedido.

Si el stock es suficiente:

1. Bloquea la fila del producto con `FOR UPDATE`.
2. Reduce el stock.
3. Inserta el detalle del pedido.

```sql
SELECT Cantidad
FROM Stock
WHERE Cproducto = :1
FOR UPDATE
```

El bloqueo evita que varias sesiones modifiquen simultáneamente la misma fila de stock.

### Eliminar detalles

Ejecuta:

```sql
ROLLBACK TO sp_cabecera_insertada
```

Esto elimina todos los detalles añadidos desde el inicio del pedido, pero conserva la cabecera. El stock vuelve al estado existente inmediatamente después de insertar el pedido.

### Cancelar pedido

Ejecuta:

```sql
ROLLBACK
```

Deshace la cabecera del pedido, todos los detalles y todas las modificaciones de stock.

### Finalizar pedido

Ejecuta:

```sql
COMMIT
```

Guarda definitivamente el pedido, sus detalles y las modificaciones de stock.

## Uso de transacciones y `SAVEPOINT`

### `sp_cabecera_insertada`

Se establece después de insertar la cabecera del pedido:

```sql
SAVEPOINT sp_cabecera_insertada
```

Permite eliminar los detalles sin eliminar el pedido.

### `sp_antes_detalle`

Se establece antes de añadir cada detalle:

```sql
SAVEPOINT sp_antes_detalle
```

Permite deshacer solamente el detalle problemático si ocurre alguna de estas situaciones:

- La cantidad supera el stock disponible.
- El producto no existe.
- El producto ya está incluido en el pedido.
- Se produce otro error de base de datos.

## Control de errores

El programa controla:

- Errores de conexión.
- Usuario o contraseña incorrectos.
- Valores que no sean numéricos.
- Cantidades negativas o iguales a cero.
- Stock insuficiente.
- Productos inexistentes.
- Productos duplicados en un pedido.
- Tablas inexistentes al ejecutar el borrado.
- Errores generales de Oracle.
- Cierre seguro de cursores y conexiones.

La restricción `ORA-00001` se interpreta como un intento de duplicar el mismo producto dentro del pedido.

## Ejecución correcta

Una operación normal debe seguir este flujo:

```text
1. Crear tablas.
2. Crear pedido.
3. Añadir productos.
4. Verificar el estado de las tablas.
5. Finalizar el pedido con COMMIT.
```

Si se desea probar la cancelación:

```text
1. Crear pedido.
2. Añadir productos.
3. Cancelar pedido.
4. Comprobar que se han deshecho los cambios.
```

## Conceptos trabajados

- Conexión Python–Oracle.
- Cursores.
- Sentencias SQL parametrizadas.
- Tablas relacionales.
- Claves primarias y foráneas.
- Transacciones.
- `COMMIT` y `ROLLBACK`.
- `SAVEPOINT` y `ROLLBACK TO`.
- Bloqueo `FOR UPDATE`.
- Concurrencia.
- Control de stock.
- Tratamiento de errores Oracle.
