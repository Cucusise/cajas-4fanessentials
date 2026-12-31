# Cajas personalizadas de 4FanEssentials

Web para que cada cliente personalice la pegatina de la caja de su figura y la devuelva lista para imprimir.

## Uso

- **Panel del vendedor:** abre `index.html` en el navegador o, con la web publicada, entra en `/#panel`.
- **Cliente:** entra con el enlace de su pedido y personaliza solo la pegatina de la trasera.
- **Caja:** siempre es la misma, de una pieza en A3. Mide 115 x 80 x 148 mm (ancho, fondo y alto).
- **Peana:** hoja A4 aparte. Queda por debajo del borde de la ventana y sujeta la figura por los pies.
- **Pegatina:** hoja de 105 x 148 mm, en negro, con línea de corte a 96 x 116 mm.

Imprime siempre al 100 %. Los pedidos se guardan en el navegador donde se crean y los diseños viajan dentro del enlace. No hay servidor ni base de datos.

## Plantillas

La carpeta `templates/` guarda los archivos que no cambian entre pedidos: caja en A3, guía de montaje con el acetato, peana en A4 y logo. Lo único que cambia es la pegatina, que se descarga desde el diseño de cada cliente.

## Logo

El logo ya va dentro de `index.html`, dibujado como vector. El original y la versión vectorial están en `templates/`.

## Publicar

No hace falta compilar nada. En Netlify o Cloudflare Pages, conecta este repositorio, deja vacío el comando de compilación y usa la carpeta principal como carpeta de publicación.

La carpeta `old/` y los archivos `.zip` no se suben.

## Componentes de terceros

- [opentype.js](https://github.com/opentypejs/opentype.js) y [Phosphor Icons](https://github.com/phosphor-icons/core): licencia MIT.
- Tipografías Space Grotesk, Fredoka, Bangers, Pacifico, DM Serif Display y Silkscreen: licencia SIL OFL 1.1.
