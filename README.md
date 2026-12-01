# Landing profesional · Timeless de Dr. Grandel

Landing B2B para centros de estética sobre la línea Timeless de Dr. Grandel.
Dominio: https://timeless.dr-grandel.es

- `index.html`: página completa (HTML + CSS + JS en un solo archivo)
- `img/`: imágenes y logotipos (wordmark y monograma en SVG)
- Contacto: Jose Antonio · WhatsApp / teléfono 629 587 595 · jose.antonio@dr-grandel.es

Fotos de formación: Master Class Dr. Grandel en Barcelona (logo de terceros retirado de la bata en `formacion-cabina.jpg`).

Publicada con GitHub Pages (rama `main`, carpeta raíz).
git switch brand-v2

## Idiomas (ES · CA · EU)
- El castellano es el idioma por defecto y está escrito en `index.html`. Catalán y euskera están en `js/i18n.js` (objetos `ca` y `eu`).
- **El equipo solo edita el castellano.** Las traducciones las mantiene Claude: cuando ve cambios en beta, traduce los textos nuevos o cambiados a CA y EU (regla de Jose, 01/12/2026).
- Cada texto traducible lleva `data-i18n="clave"` (o `data-i18n-alt` / `data-i18n-aria`). No hace falta ponerlo en los textos nuevos: Claude lo añade al traducir. Al editar, conviene no borrar ese atributo de los textos que ya lo tienen.
- `js/i18n-es.json` guarda el castellano de cada clave tal como estaba al traducirla; sirve para detectar qué ha cambiado. No hay que tocarlo.
- Mientras un texto nuevo o cambiado no se haya traducido, en CA/EU puede salir el texto antiguo o el castellano.
- El idioma se elige con los botones ES · CA · EU de la cabecera, con `?lang=ca` / `?lang=eu` en la dirección, o se recuerda el último elegido en ese navegador.
- Los enlaces a las otras webs `*.dr-grandel.es` añaden `?lang=` automáticamente para mantener el idioma.
- Mensajes ya escritos de WhatsApp y asunto del email: en catalán para CA; en castellano para ES y EU.
- El aviso legal solo está en castellano.
