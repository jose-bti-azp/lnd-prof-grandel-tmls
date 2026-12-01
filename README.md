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
- Cada texto traducible lleva `data-i18n="clave"` (o `data-i18n-alt` / `data-i18n-aria` para atributos). La clave une el texto del HTML con su traducción.
- **Si cambias un texto en castellano, cambia también su traducción en `js/i18n.js`** (busca la clave). Si no, en CA/EU seguirá saliendo el texto antiguo.
- Un texto nuevo sin `data-i18n` se verá en castellano en los tres idiomas hasta que se añada su clave y su traducción.
- El idioma se elige con los botones ES · CA · EU de la cabecera, con `?lang=ca` / `?lang=eu` en la dirección, o se recuerda el último elegido en ese navegador.
- Los enlaces a las otras webs `*.dr-grandel.es` añaden `?lang=` automáticamente para mantener el idioma.
- Mensajes ya escritos de WhatsApp y asunto del email: en catalán para CA; en castellano para ES y EU.
- El aviso legal solo está en castellano.
