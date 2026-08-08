# Ejercicio: Armador de equipo (Bootstrap 5 + jQuery + AJAX)

Aplicación que permite crear un equipo de personajes de la serie Rick and Morty, consumiendo datos de la [Rick and Morty API](https://rickandmortyapi.com/).

## Cómo funciona

- El catálogo de personajes se carga una sola vez con una petición `$.ajax` al abrir la página.
- Cada personaje se guarda en memoria en el objeto `catalogoPorId` para evitar nuevas consultas a la API.
- El usuario marca personajes en el catálogo y los agrega a "Mi equipo" como cards de Bootstrap.
- Desde cada card se puede ver el detalle del personaje en un modal.

## TODOs implementados

### TODO 1 — Agregar personajes al equipo (obligatorio)

- Al presionar "Agregar al equipo" se obtienen todos los checkboxes marcados del catálogo.
- Por cada personaje seleccionado se crea dinámicamente una card de Bootstrap con su imagen, nombre, estado y especie.
- Las cards se muestran dentro del contenedor `#mi-equipo` en la página principal.

### TODO 2 — Mostrar detalle del personaje (obligatorio)

- Cada card incluye un botón "Ver detalle".
- El evento se delega sobre `#mi-equipo` porque las cards se crean dinámicamente.
- Al presionarlo se abre el modal con la información completa del personaje.
- El modal se muestra con la API nativa de Bootstrap 5 (`new bootstrap.Modal(...)`), ya que Bootstrap 5 no usa el plugin jQuery de modales.

### TODO 3 — Evitar duplicados y eliminar personajes (casa)

- No se permite agregar el mismo personaje más de una vez: se controla con el `Set` `equipoActual`.
- Cada card incluye un botón "Quitar" que elimina la card del DOM y el id del `Set`.
- Si el equipo queda en cero personajes, vuelve a mostrarse el aviso "Todavía no agregaste a nadie".

### TODO 4 — AJAX encadenado (bonus avanzado)

- Dentro del modal se realiza una segunda petición AJAX a `personaje.origin.url`.
- Se muestra el tipo y la dimensión del planeta de origen del personaje.
- Ejercita el encadenado de dos llamadas AJAX donde la segunda depende del resultado de la primera.
