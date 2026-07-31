# Diseño: Sitio web Metfitness Santiago

**Fecha:** 2026-07-31
**Objetivo:** Página web de marketing para el gimnasio Metfitness Santiago (Seminario 788, Santiago), usando como referencia estructural https://gimnasioforzanostra.cl/.
**Restricción única del usuario:** fácilmente deployable en Vercel.

## Enfoque elegido

Sitio estático de una sola página: HTML + CSS + JS vanilla, sin framework ni paso de build. Vercel lo sirve directamente (`vercel` o import desde GitHub, cero configuración). Se descartaron Next.js (build innecesario para una landing) y generadores estáticos (dependencias sin beneficio a esta escala).

## Estructura (basada en la referencia Forza Nostra)

1. **Nav fija** — logo, anclas internas, CTA "Clase de prueba".
2. **Hero** — titular fuerte, subtítulo, CTAs (clase de prueba / ver planes).
3. **Instalaciones** — 4 tarjetas: musculación, cardio, funcional, coaches.
4. **Nosotros + estadísticas** — narrativa breve con cifras destacadas.
5. **Planes** — 3 tarjetas de precios (mensual / trimestral / anual).
6. **Horarios** — tabla semanal.
7. **FAQ** — acordeón (5 preguntas: prueba, pagos, cancelación, evaluación, matrícula).
8. **Contacto** — dirección, mapa de Google embebido (iframe, sin API key), botón WhatsApp, Instagram.
9. **Footer** + botón flotante de WhatsApp.

## Estilo visual

Estética de gimnasio moderna: fondo oscuro (#0b0b0d), acento lima/volt (#d4ff3f), tipografías Google Fonts (Space Grotesk títulos, Inter cuerpo). Sin fotos externas: gradientes y SVG inline para que el sitio sea 100% autocontenido; el usuario puede agregar fotos reales después.

## Datos y placeholders

- Dirección y coordenadas del mapa: tomadas del pin de Google Maps del negocio (Seminario 788, Santiago; -33.4519278, -70.6270712).
- Precios, horarios, teléfono/WhatsApp, Instagram y estadísticas: **valores placeholder realistas**, listados en el README para que el dueño los reemplace con los reales.

## Archivos

- `index.html` — todo el contenido.
- `css/styles.css` — estilos.
- `js/main.js` — nav móvil, acordeón FAQ, reveal on scroll.
- `README.md` — instrucciones de deploy en Vercel + lista de placeholders a editar.
