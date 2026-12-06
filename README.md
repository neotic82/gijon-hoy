# Gijón hoy

Una web app gratuita (PWA) que reúne en una sola pantalla lo que pasa hoy en Gijón: el tiempo, las mareas, la agenda de actos, los avisos de tráfico y bus, la calidad del aire y del agua, las playas y un mapa con lugares de interés.

**Web:** <https://neotic82.github.io/gijon-hoy/>

<p align="center">
  <img src="docs/capturas/hoy.png" alt="Portada: avisos de movilidad que afectan a tus líneas de bus" width="190">
  <img src="docs/capturas/tiempo.png" alt="Tiempo: ahora y próximas 24 horas" width="190">
  <img src="docs/capturas/agenda.png" alt="Agenda de actos de hoy" width="190">
  <img src="docs/capturas/mapa.jpg" alt="Mapa con playas, monumentos, museos y alojamientos" width="190">
</p>

## Qué ofrece

- **Hoy:** resumen del día con tiempo, mareas, actos y avisos.
- **Tiempo:** previsión por horas y días, estado del mar y fase lunar.
- **Agenda:** actos culturales e institucionales, con enlace para añadirlos a Google Calendar o descargarlos en `.ics`.
- **Mapa:** playas, monumentos, parques, museos, alojamientos, bibliotecas, restaurantes y sidrerías… sobre OpenStreetMap.
- **Agua:** calidad del agua del grifo y de las playas.
- Funciona **sin conexión** con los últimos datos guardados y se puede **instalar** en el móvil como una app.

<p align="center">
  <img src="docs/capturas/escritorio-hoy.png" alt="Gijón hoy en el ordenador" width="720">
</p>

<details>
<summary>Más capturas</summary>
<p align="center">
  <img src="docs/capturas/agua.png" alt="Calidad del agua del grifo" width="260">
</p>
</details>

## Fuentes de datos

| Dato | Fuente |
| --- | --- |
| Aire, agua, lugares, agenda y avisos | [Portal de datos abiertos de Gijón](https://opendata.gijon.es) y JSON públicos de la web municipal |
| Tiempo y estado del mar | [Open-Meteo](https://open-meteo.com) |
| Mareas | Instituto Hidrográfico de la Marina (`ideihm.covam.es`) |
| Mapa | © colaboradores de [OpenStreetMap](https://www.openstreetmap.org/copyright) |

Las estadísticas de visitas usan [GoatCounter](https://www.goatcounter.com), sin cookies.

## Estructura

```
index.html            La app (una sola página; cada sección es un #ancla)
css/                  Estilos de la app (app.css) y de las páginas generadas (pages.css)
js/data.js            URLs de las fuentes y limpieza de datos, sin DOM (se prueba con Node)
js/app.js             Interfaz
js/icons.js           Iconos SVG
sw.js                 Service worker: caché sin conexión
scripts/build-pages.mjs  Genera las páginas estáticas para buscadores
test/                 Pruebas de js/data.js
vendor/               Leaflet y la fuente Plus Jakarta Sans
docs/capturas/        Capturas para este README (no se publican en la web)
```

## Desarrollo

Requiere Node.js 22 o posterior. No hay dependencias que instalar.

```bash
npm test
```

```bash
npm start
```

Sirve la app en <http://localhost:8080>. Hace falta un servidor (no basta con abrir `index.html`) porque la app usa módulos ES y un service worker.

```bash
npm run build
```

Genera en `_site/` la app más las páginas estáticas de tiempo, mareas, agenda, playas, calidad del aire y cada acto, con los datos del momento ya escritos en el HTML, y el `sitemap.xml`. Para publicar en otra dirección, define `SITE_URL`.

> Al cambiar archivos de la app, sube `VERSION` en `sw.js` para que los navegadores descarguen la versión nueva.

## Publicación

El flujo [`.github/workflows/publicar.yml`](.github/workflows/publicar.yml) pasa las pruebas, genera las páginas y publica en GitHub Pages:

- con cada subida a `main`,
- cada 3 horas, para refrescar los datos de las páginas estáticas,
- a mano desde la pestaña **Actions** → **Publicar** → **Run workflow**.

En **Settings → Pages → Build and deployment**, la fuente debe ser **GitHub Actions**.

## Licencias de terceros

- [Leaflet](https://leafletjs.com) — BSD-2-Clause.
- [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans) — SIL Open Font License ([vendor/fonts/OFL-LICENSE.txt](vendor/fonts/OFL-LICENSE.txt)).
