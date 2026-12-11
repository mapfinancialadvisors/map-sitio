# Sitio web de MAP Financial Advisors

El sitio reúne 16 páginas en `docs/`. Cada carpeta contiene el HTML de una página y conserva su ruta original. La portada del sitio abre `docs/inicio/index.html`.

## Cambiar el logo o los colores

| Quiero cambiar | Archivo |
| --- | --- |
| Logo del encabezado, del pie y del menú móvil | [docs/assets/map-logo-web.webp](docs/assets/map-logo-web.webp) |
| Fondo del encabezado y del pie en modo claro y oscuro | [docs/assets/identidad.css](docs/assets/identidad.css), valor `--map-identidad-fondo` |
| Bordes sobre el fondo del encabezado y del pie | [docs/assets/identidad.css](docs/assets/identidad.css), valor `--map-identidad-borde` |
| Texto, botones o navegación de una página concreta | `docs/<ruta>/index.html` |

Para cambiar el logo, sube el WebP con el mismo nombre. El logo actual mide 600 × 453 px. Conserva esa proporción para que el nuevo archivo encaje en los tamaños aprobados. Las fotos de Nosotros también están en `docs/assets/`.

## Páginas

| Página | Carpeta |
| --- | --- |
| Inicio | `inicio` |
| Nosotros | `nosotros` |
| Agenda | `agenda` |
| Asistencia Viajera | `asistencia-viajera` |
| Conozca la Cuantía de Necesidades | `conozca-la-cuantia-de-necesidades` |
| Cuantía de Necesidades | `cuantia-de-necesidades` |
| Conozca el Perfil de Riesgo | `perfil-inversionista` |
| Perfil de Riesgo | `perfil-de-riesgo` |
| Conozca su Personalidad del Dinero | `conozca-su-personalidad-del-dinero` |
| Personalidad del Dinero | `personalidad-del-dinero` |
| Conozca el Plan Maestro Patrimonial | `conozca-plan-maestro-patrimonial` |
| Planificador de Retiro | `plan-maestro-patrimonial` |
| Presupuesto Anual | `presupuesto-anual` |
| Mapa Financiero Anual | `mapa-financiero-anual` |
| Conozca la Salida de Deudas | `salida-de-deudas` |
| Mapa de Salida de Deudas | `mapa-salida-de-deudas` |

## Vista previa en GitHub Pages

Publica desde la rama `main` y la carpeta `/docs` en **Settings → Pages → Deploy from a branch**. El repositorio debe conservar `docs/.nojekyll`. Las rutas entre páginas son relativas para que funcionen bajo la dirección de un repositorio y bajo un dominio propio. [Documentación de GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

Agenda incorpora el calendario «Diagnóstico Patrimonial Gratuito» de HighLevel y ofrece un enlace directo al mismo calendario. El formulario del reto sigue enlazado a HighLevel. Ambos servicios conservan su gestión en GHL. La política de privacidad sigue enlazada al sitio actual. Antes de mover el dominio principal, confirma dónde se publicará esa política y revisa el recorrido completo de una reserva desde la vista previa.
