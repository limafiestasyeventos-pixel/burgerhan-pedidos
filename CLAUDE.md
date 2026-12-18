# Sistema de pedidos Burger Han (Chepén): guía de continuación

Sistema de toma de pedidos para el restaurante Burger Han (Calle Chiclayo 368, Chepén). Es una copia adaptada del
prototipo de cafetería (`limafiestasyeventos-pixel/cafe-demo`); el funcionamiento y el mapa del código son los mismos:
lee el `CLAUDE.md` de ese repositorio para el detalle de pantallas, roles, pagos y tickets.

El dueño no es programador: explícale en español sencillo y que él haga los clics. Este repositorio es **público**:
no guardes aquí datos reales de clientes, contraseñas ni claves secretas.

| Parte | Dónde |
|---|---|
| Sistema | `index.html` (todo en un archivo) |
| Enlace | https://limafiestasyeventos-pixel.github.io/burgerhan-pedidos/ (GitHub Pages, rama `main`) |
| Datos de la demostración | `localStorage`, clave `burgerhan-v1` (las claves llevan `burgerhan-` para no mezclarse con la cafetería, que está en el mismo dominio) |
| Cuentas con base de datos | El mismo proyecto Supabase de la cafetería (multi-negocio). Para pruebas basta "Ver la demostración" |

## Carta (de las 5 imágenes del dueño, 17-dic-2026)
- Categorías: Hamburguesas, Burger parrilleras, Salchipapas, Broster, Pollo a la brasa y Parrillas (económicas, de pollo,
  de cerdo y de res). Están en `DEF_CATS` y `DEF_MENU`.
- Hamburguesas y parrilleras: papa PG (fritas gruesas), PH (al hilo, casera) o SP (sin papas), ensalada, cremas y
  extras "Agranda tu hamburguesa" (las parrilleras suman Carne pura).
- Salchipapas: cremas y extras "Agranda tu salchipapa". Broster y pollo a la brasa: cremas.
- Parrillas: papas fritas o sancochadas, ensalada y cremas. "Económica + arroz" pregunta pollo, res o cerdo.
- Cremas: Mayonesa, Ketchup, Mostaza, Ají, Huacatay, Tártara, Golf y Aceituna.
- Los precios se cambian desde Admin → Carta. Un cambio en `DEF_MENU` solo llega a navegadores sin datos guardados
  (o tras "Volver a los datos de ejemplo").

## Diseño
Naranja de la carta (`--brand:#B84D1C`) sobre fondos cálidos y carbón; títulos en Oswald, textos en Poppins.
Crema "harta" en color vino (`--harta`) para no confundirla con "normal" (naranja).

## Publicar cambios
Revisar la sintaxis del script con `node --check`, probar en celular (500) y computadora (1280) con Edge sin ventana
(copia `_prueba-*.html` que ponga `localStorage.burgerhan-modo='demo'`; está en `.gitignore`), luego commit y `git push`.
