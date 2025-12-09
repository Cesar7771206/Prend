# PREND - ERP para Microemprendedores
````markdown
# 🚀 Prend - ERP para Microemprendedores

**Prend** es una solución integral de planificación de recursos empresariales (ERP) diseñada para potenciar a microemprendedores. Este sistema centraliza la gestión de inventario, ventas y administración en una plataforma intuitiva y eficiente.

---

## 📋 Características Principales

* **Gestión de Inventario:** Control total de stock, entradas y salidas.
* **Punto de Venta (POS):** Interfaz ágil para realizar ventas rápidamente.
* **Reportes y Estadísticas:** Visualización clara de ingresos y clientes.
* **Seguridad:** Manejo seguro de datos.

---

## 🛠️ Tecnologías

* **Patron de diseño:** Java (MVC)
* **Frontend:** Java (Swing)
* **Base de Datos:** MySQL

---

## ⚙️ Instalación y Configuración

Sigue estos pasos para ejecutar el proyecto en tu entorno local.

### 1. Clonar el repositorio

```bash
git clone [https://github.com/TU_USUARIO/prend-erp.git](https://github.com/TU_USUARIO/prend-erp.git)
cd prend-erp
````

### 2\. ⚠️ IMPORTANTE: Base de Datos

Para que el sistema funcione correctamente, es **obligatorio** cargar la estructura de la base de datos.

1.  Crea una base de datos vacía en tu gestor (ej. llamada `prend_db`).
2.  Localiza el archivo **`prend.sql`** que se encuentra en la carpeta raíz de este proyecto.
3.  **Importa/Ejecuta** el archivo `prend.sql` en tu nueva base de datos.

> **Nota:** El archivo `prend.sql` contiene las tablas y datos semilla necesarios. **Si no realizas este paso, el ERP no iniciará.**

### 3\. Variables de Entorno

Configura la conexión a la base de datos (crea un archivo `.env` basado en el ejemplo):

```env
ERP_DB_URL=jdbc:mysql://localhost:3306/prend
ERP_DB_USER=root
ERP_DB_PASSWORD=tu_contraseña
```
