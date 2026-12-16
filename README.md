# 🐾 PetPals Veterinaria — Aplicación Mobile Android

Aplicación mobile nativa para Android desarrollada en **Java** con **Android Studio** y persistencia local mediante **SQLite (`SQLiteOpenHelper`)**. El sistema permite gestionar la atención veterinaria diferenciando funcionalidades según el rol del usuario (**Cliente** o **Veterinario**).

---

## 🚀 Funcionalidades principales

### Acceso y Seguridad
* **Pantalla de bienvenida (Splash Screen):** duración de 4 segundos con transición automática al inicio de sesión.
* **Inicio de sesión con roles:** validación de credenciales y selección de perfil (**Cliente** o **Veterinario**).
* **Registro de nuevos usuarios:** formulario de alta con validación de campos obligatorios.

### Perfil Cliente
* **Gestión de mascotas:** registro de nuevas mascotas (nombre, raza, fecha de nacimiento y sexo), listado y eliminación de registros.
* **Ubicación:** visualización de la dirección de la veterinaria en el mapa.
* **Turnos:** consulta de turnos agendados para sus mascotas.

### Perfil Veterinario
* **Agenda:** visualización de turnos del día y calendario integrado.
* **Historia clínica:** creación, edición y eliminación de historias clínicas.
* **Internaciones y vacunas:** seguimiento de mascotas internadas y asignación de vacunas a la libreta sanitaria.

---

## 🛠️ Tecnologías utilizadas
* **Lenguaje:** Java
* **Entorno de desarrollo:** Android Studio
* **Interfaz de usuario:** XML (`ConstraintLayout`, `ListView`, `CalendarView`)
* **Base de datos local:** SQLite (`DBHelper` extendiendo `SQLiteOpenHelper`) con tablas de usuarios y mascotas.

---

## 🧪 Usuarios de prueba

| Rol | Usuario (Email) | Contraseña |
| :--- | :--- | :--- |
| **Cliente** | `m@gmail.com` | `1234` |
| **Veterinario** | `bart@gmail.com` | `1234` |

---

## 👩‍💻 Autora
* **Estefanía Milagros Lobo** — Proyecto Final de Aplicaciones Móviles
