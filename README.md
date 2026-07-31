# Metfitness Santiago — Sitio web

Landing page estática para el gimnasio **Metfitness Santiago** (Seminario 788, Santiago).
HTML + CSS + JS vanilla, sin build ni dependencias.

## Deploy en Vercel

Opción 1 — desde GitHub (recomendado):
1. Sube este repo a GitHub.
2. En [vercel.com](https://vercel.com) → **Add New Project** → importa el repo.
3. Framework preset: **Other**. No hay build command ni output directory que configurar. Deploy.

Opción 2 — CLI:
```bash
npm i -g vercel
vercel
```

## Desarrollo local

Abre `index.html` directamente en el navegador, o sirve la carpeta:
```bash
npx serve .
```

## ⚠️ Datos placeholder que debes reemplazar

Estos valores son de relleno y deben cambiarse por los reales (todos están en `index.html`):

| Dato | Valor actual (placeholder) | Dónde |
|---|---|---|
| WhatsApp | `+56 9 1234 5678` (`wa.me/56912345678`, 3 apariciones) | Contacto y botón flotante |
| Precios de planes | $35.000 / $30.000 / $24.000 mensuales | Sección Planes |
| Estadísticas | +500 socios, 4.9★ en Google | Hero y Nosotros |
| Reseña de Google | Cita de "Carolina M." (inventada) | Hero, bajo las estadísticas — reemplazar por la reseña real mejor valorada |
| Textos de FAQ | Políticas de pago/congelamiento/matrícula | Sección FAQ |

Datos ya confirmados: ticket diario $5.000, horarios (L-V 06:30–22:00,
sáb 08:00–20:00, feriados 07:00–14:00, domingos cerrado), Instagram
[@metfitness_santiago](https://www.instagram.com/metfitness_santiago), dirección
Seminario 788 (pin de la ficha de Google Maps del negocio).

## Estructura

```
index.html      # todo el contenido
css/styles.css  # estilos
js/main.js      # menú móvil + animaciones de scroll
```
