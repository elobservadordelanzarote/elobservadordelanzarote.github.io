# Rediseño de El Observador de Lanzarote

Web Jekyll (GitHub Pages). Estilos en `assets/css/main.css`.

## Objetivo
Aspecto serio y profesional, tipo prensa (El Mundo, ABC, Libertad Digital).

## Reglas
- No cambiar textos, nombre, icono ni colores.
- Trabajar sección por sección; respuestas cortas; sin subagentes.

## Plan y estado
1. Cabecera y menú: hecho y aprobado
2. Portada: hecho y aprobado
3. Página de noticia: hecho y aprobado
4. Opinión y columnas: hecho y aprobado
5. Pie y contacto: hecho, pendiente de visto bueno

## Decisiones
- Cabecera común a todas las páginas en `_layouts/default.html`: fecha, nombre grande, lema.
- Solo el menú (azul, fino) queda fijo al hacer scroll.
- Portada: noticia principal a lo ancho, rejilla con filetes, sin sombras ni justificado.
- Noticia: columna de 720px; titular, entradilla (`dek`), firma y foto, en ese orden.
- Sin publicar: falta permiso de escritura en GitHub. Rama local `claude/rediseno-cabecera`.
