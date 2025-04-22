
### Descripción de la Base de Datos

La base de datos está diseñada para gestionar información sobre servicios, ciudades, su relación, y la información de la organización. A continuación, se describen las tablas y sus relaciones:

---

#### **Tabla: `Servicios`**
Esta tabla almacena información sobre los servicios ofrecidos.

- **Columnas:**
  - `id` (BIGINT UNSIGNED, PRIMARY KEY, AUTO_INCREMENT): Identificador único del servicio.
  - `Nombre` (VARCHAR(255), NOT NULL): Nombre del servicio.
  - `Costo` (BIGINT, NOT NULL): Costo del servicio.
  - `Duracion` (BIGINT, NOT NULL): Duración del servicio (en minutos, horas, etc.).
  - `Descripcion` (BIGINT, NOT NULL): Descripción del servicio.
  - `Tipo` (VARCHAR(255), NOT NULL): Tipo de servicio.
  - `Min integrantes` (BIGINT, NOT NULL): Número mínimo de integrantes requeridos.
  - `Max integrantes` (BIGINT, NOT NULL): Número máximo de integrantes permitidos.

---

#### **Tabla: `Nosotros`**
Esta tabla almacena información sobre la organización.

- **Columnas:**
  - `id` (BIGINT UNSIGNED, PRIMARY KEY, AUTO_INCREMENT): Identificador único.
  - `Mision` (VARCHAR(255), NOT NULL): Misión de la organización.
  - `Vision` (VARCHAR(255), NOT NULL): Visión de la organización.
  - `Equipo` (VARCHAR(255), NOT NULL): Información sobre el equipo.
  - `Jerarquia` (VARCHAR(255), NOT NULL): Información sobre la jerarquía organizacional.

---

#### **Tabla: `Ciudades`**
Esta tabla almacena información sobre las ciudades.

- **Columnas:**
  - `id` (BIGINT UNSIGNED, PRIMARY KEY, AUTO_INCREMENT): Identificador único de la ciudad.
  - `Nombre` (VARCHAR(255), NOT NULL): Nombre de la ciudad.

---

#### **Tabla: `ServiciosCiudades`**
Esta tabla representa la relación entre los servicios y las ciudades donde están disponibles.

- **Columnas:**
  - `id` (BIGINT UNSIGNED, PRIMARY KEY, AUTO_INCREMENT): Identificador único del registro.
  - `idServicio` (BIGINT UNSIGNED, NULL): Identificador del servicio (relación con la tabla `Servicios`).
  - `idCiudad` (BIGINT UNSIGNED, NOT NULL): Identificador de la ciudad (relación con la tabla `Ciudades`).

- **Relaciones:**
  - `idCiudad` tiene una clave foránea que referencia a `Ciudades(id)`.
  - `idServicio` tiene una clave foránea que referencia a `Servicios(id)`.

---

### Relaciones entre Tablas

1. **`Servicios` y `ServiciosCiudades`:**
   - Relación de uno a muchos.
   - Un servicio puede estar disponible en múltiples ciudades.

2. **`Ciudades` y `ServiciosCiudades`:**
   - Relación de uno a muchos.
   - Una ciudad puede tener múltiples servicios disponibles.

---

### Código SQL para Crear la Base de Datos

```sql
CREATE TABLE `Servicios`(
    `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `Nombre` VARCHAR(255) NOT NULL,
    `Costo` BIGINT NOT NULL,
    `Duracion` BIGINT NOT NULL,
    `Descripcion` BIGINT NOT NULL,
    `Tipo` VARCHAR(255) NOT NULL,
    `Min integrantes` BIGINT NOT NULL,
    `Max integrantes` BIGINT NOT NULL
);

CREATE TABLE `Nosotros`(
    `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `Mision` VARCHAR(255) NOT NULL,
    `Vision` VARCHAR(255) NOT NULL,
    `Equipo` VARCHAR(255) NOT NULL,
    `Jerarquia` VARCHAR(255) NOT NULL
);

CREATE TABLE `Ciudades`(
    `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `Nombre` VARCHAR(255) NOT NULL
);

CREATE TABLE `ServiciosCiudades`(
    `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `idServicio` BIGINT UNSIGNED NULL,
    `idCiudad` BIGINT UNSIGNED NOT NULL
);

ALTER TABLE `ServiciosCiudades` 
    ADD CONSTRAINT `serviciosciudades_idciudad_foreign` FOREIGN KEY(`idCiudad`) REFERENCES `Ciudades`(`id`);

ALTER TABLE `ServiciosCiudades` 
    ADD CONSTRAINT `serviciosciudades_idservicio_foreign` FOREIGN KEY(`idServicio`) REFERENCES `Servicios`(`id`);
```

---

### Notas Adicionales

- Todas las tablas utilizan claves primarias (`id`) para garantizar la unicidad de los registros.
- Las claves foráneas en la tabla `ServiciosCiudades` aseguran la integridad referencial entre las tablas `Servicios` y `Ciudades`.
- La base de datos está diseñada para ser escalable y permitir la gestión eficiente de servicios y su disponibilidad en diferentes ciudades.

---

Este diseño permite gestionar de manera eficiente la información de servicios, ciudades y su relación, además de incluir información organizacional.
![CONTACTO](https://github.com/user-attachments/assets/3d466ec6-0240-4d92-a93a-bd0c74067dee)
![INDEX](https://github.com/user-attachments/assets/748ec102-6851-443c-8217-8d2e65d787e1)
![SERVICIO](https://github.com/user-attachments/assets/3522fa69-18c5-4062-bb02-52ec3ce03418)

