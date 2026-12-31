# VerPelis

<img src="previews/1.jpg" width="280" alt="VerPelis en Kino">

Plugin de [Kino](https://kinotvapp.github.io/kino-plugins/) para ver las películas de **verpelis.gratis**.

## Qué trae

- **Pantalla propia** con dos pestañas, Películas y Populares: lo reciente y filas por género, cada una con «Ver más».
- Filas en el Inicio y búsqueda.
- **Enlaces de reproducción directa, sin torrents.** Si una película tiene varios servidores, los demás quedan en el menú **Servidor**.

## Instalar

En Kino toca **Plugins ▸ Agregar plugins** y busca «VerPelis», o toca **+** (en la TV, **Ajustes ▸ Plugins ▸ +**) y escribe:

```
xuper-plugin/kino-plugin-verpelis
```

Necesita Kino 0.9.93 o más nuevo y el plugin [Kino Resolver](https://github.com/xuper-plugin/kino-plugin-kino-resolver): la primera vez te ofrece instalarlo con un toque. Sin él no puede reproducir.

Al instalar, Kino muestra en rojo que puede abrir páginas web ocultas para encontrar el video, reproducir video desde cualquier servidor que
indique y conectarse a cualquier servidor público de internet.

## Desarrollo

El código está en `src/`. `npm run build` lo empaqueta en `plugin.js` y `npm test` corre las pruebas. Los cambios de cada versión están en
[CHANGELOG.md](CHANGELOG.md).

No es un plugin oficial: el catálogo y los videos son del sitio y de los servidores donde están alojados. Licencia Apache-2.0 (ver `LICENSE`).
