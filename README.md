# Acme School

Proyecto en equipo de Campuslands: módulo administrativo de Acme School para gestionar los usuarios y el banco de exámenes de la institución.

Equipo: Solano, Reatigui y Becerra.

![Pantalla de inicio de sesión de Acme School](docs/screenshot.png)

## Funcionalidades

- **Inicio de sesión** con sesión guardada y protección de las páginas privadas.
- **Gestión de usuarios (CRUD):** crear, editar, buscar y eliminar usuarios, con roles.
- **Validación de formularios:** campos obligatorios, formato de email y mensajes de error por campo.
- **Seguridad básica en la interfaz:** el contenido que escribe el usuario se escapa antes de mostrarse.
- **Datos iniciales:** al primer uso se crea un administrador de prueba (`admin@acme.edu.co` / `admin123`).

## Stack

- HTML, CSS y JavaScript sin frameworks, organizado en módulos ES (`js/modules`, `js/pages`, `js/utils`).
- `localStorage` como almacenamiento, así que no necesita servidor ni base de datos.

## Cómo probarlo

Los módulos ES no cargan abriendo el archivo directamente, así que sirve la carpeta:

```bash
npx serve .
# o: python -m http.server
```

Abre la dirección que aparece y entra con las credenciales de prueba.
