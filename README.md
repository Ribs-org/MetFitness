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
| Instagram | `@metfitness.santiago` | Contacto |
| Precios de planes | $35.000 / $30.000 / $24.000 mensuales | Sección Planes |
| Horarios | L-V 06:30–22:30, Sáb 09:00–18:00, Dom 09:00–14:00 | Sección Horarios |
| Estadísticas | +500 socios, 15+ coaches, 800 m², 4.9★, +30 clases | Hero y Nosotros |
| Textos de FAQ | Políticas de pago/congelamiento/matrícula | Sección FAQ |

La dirección (Seminario 788, Santiago) y el pin del mapa vienen de la ficha de Google Maps del negocio — verifícalos igualmente.

## Estructura

```
index.html      # todo el contenido
css/styles.css  # estilos
js/main.js      # menú móvil + animaciones de scroll
```
