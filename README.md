# Kanban - App de contactos

Ejercicio de SCRUM de DAW1. Es el Product Backlog de una aplicación de escritorio de contactos para los empleados de una empresa, puesto en un tablero Kanban.

**Ver el tablero:** https://sanjacoboxd.github.io/kanban-app-contactos/

Las tarjetas se pueden mover arrastrándolas o con las flechas.

## Product Backlog

Ordenado por prioridad. Las estimaciones están hechas con Planning Póker (1, 2, 3, 5, 8...).

| Prioridad | ID | User Story | Puntos | Depende de |
|---|---|---|---|---|
| 1 | PB1 | Como desarrollador, quiero conectar la aplicación con la base de datos de empleados que ya existe, para poder trabajar con sus datos. | 5 | - |
| 2 | PB2 | Como usuario, quiero ver la lista de todos los contactos (nombre, apellidos y teléfono) para encontrar a un compañero. | 3 | PB1 |
| 3 | PB3 | Como usuario, quiero ver el detalle de un contacto (con email y foto) para tener toda su información. | 3 | PB2 |
| 4 | PB4 | Como usuario, quiero buscar contactos por nombre o apellido para encontrarlos más rápido. | 3 | PB2 |
| 5 | PB5 | Como administrador, quiero añadir contactos nuevos para que los empleados nuevos salgan en la aplicación. | 5 | PB1 |
| 6 | PB6 | Como administrador, quiero modificar un contacto para corregir sus datos si cambian. | 3 | PB3 |
| 7 | PB7 | Como administrador, quiero borrar un contacto para quitar a los empleados que ya no están. | 2 | PB2 |
| 8 | PB8 | Como usuario, quiero marcar contactos como favoritos para tener a mano los que más uso. | 5 | PB2 |
| 9 | PB9 | Como usuario, quiero cambiar la foto de mi propio contacto para que mis compañeros me reconozcan. | 5 | PB3 |
| 10 | PB10 | Como empresa, quiero que el diseño siga la hoja de estilos de nuestra web para que tenga la misma imagen. | 2 | PB2 |

Total: 36 puntos

## Por qué este orden

Lo primero es conectar la base de datos, porque sin ella no hay contactos que listar ni buscar. Después van listar, ver el detalle y buscar, que es lo que más usan todos los empleados. Las del administrador van después porque los empleados ya están en la base de datos. Favoritos, cambiar la foto y el diseño van al final porque la app funciona sin ellos.

## Columnas del tablero

- **Product Backlog**: historias que todavía no están en el sprint
- **To Do (Sprint)**: lo que se va a hacer en este sprint
- **En curso**: lo que se está haciendo (máximo 2 a la vez)
- **Testing**: lo que se está probando (máximo 2 a la vez)
- **Hecho**: terminado

Jan Cortada - DAW1
