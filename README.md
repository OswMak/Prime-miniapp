# Prime — Telegram Mini App

## Publicar gratis con GitHub Pages

1. Entra en https://github.com/ e inicia sesión.
2. Crea un repositorio nuevo. Puedes llamarlo `prime-miniapp`.
3. Si quieres mantener privado el código, crea el repositorio como **Private**.
4. Sube el archivo `index.html` de esta carpeta a la raíz del repositorio.
5. En el repositorio abre **Settings → Pages**.
6. En **Build and deployment**, elige **Deploy from a branch**.
7. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
8. Espera a que GitHub Pages publique la página. La dirección tendrá un formato parecido a:
   `https://TU-USUARIO.github.io/prime-miniapp/`
9. En Telegram abre **@BotFather**, selecciona tu bot y configura la Mini App:
   - Usa `/newapp` para crear una Mini App, o
   - `/setmenubutton` para ponerla como botón del menú.
10. Pega la URL HTTPS que te dio GitHub Pages.

## Personalizar

Edita `index.html`. Busca en el código:
- `onAction(action)` para programar lo que hacen los botones principales.
- `onTab(tab, button)` para programar la navegación inferior.
- Los textos de los botones y las secciones para cambiar el contenido.

Los precios de BTC, ETH y SOL que aparecen en la plantilla son ejemplos visuales, no cotizaciones en tiempo real.

## Importante

- GitHub Pages publica una página web; no aloja un bot ni una base de datos.
- La página publicada es visible para cualquiera que tenga su URL.
- El HTML, CSS y JavaScript del navegador pueden inspeccionarse. No pongas contraseñas, tokens del bot, claves privadas ni secretos en `index.html`.
- Si más adelante necesitas cuentas, pagos, datos privados o validar usuarios, necesitarás un backend seguro.
- Telegram recomienda validar `initData` en el backend; no confíes en `initDataUnsafe` para autorizar operaciones.
