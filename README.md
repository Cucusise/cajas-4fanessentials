# Cajas personalizadas de 4FanEssentials

Web para que cada cliente diseñe la caja de su figura y la devuelva lista para imprimir en A4.

## Uso

- **Panel del vendedor:** abre `index.html` en el navegador o, con la web publicada, entra en `/#panel`.
- **Cliente:** entra con el enlace de su pedido.
- **Impresión:** abre el diseño recibido desde el panel y descarga los PDF. Imprime al 100 % y sin la opción «sin bordes».

Los pedidos se guardan en el navegador donde se crean. Los diseños viajan dentro del enlace. No hay servidor ni base de datos.

## Logo

Pon un archivo `logo.png` junto a `index.html`. Si no existe, aparece el nombre de la marca en texto.

## Publicar

No hace falta compilar nada. En Netlify o Cloudflare Pages, conecta este repositorio, deja vacío el comando de compilación y usa la carpeta principal como carpeta de publicación.

La carpeta `old/` y los archivos `.zip` no se suben.

## Componentes de terceros

- [opentype.js](https://github.com/opentypejs/opentype.js) y [Phosphor Icons](https://github.com/phosphor-icons/core): licencia MIT.
- Tipografías Space Grotesk, Fredoka, Bangers, Pacifico, DM Serif Display y Silkscreen: licencia SIL OFL 1.1.
