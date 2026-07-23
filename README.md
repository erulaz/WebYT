# WebYT

Dashboard personal para comparar los **últimos videos** de varios canales de YouTube: miniatura, título y **vistas actuales**, todo en una sola pantalla.

## Cómo usarlo

1. Abre `index.html` directamente en tu navegador (doble clic), o súbelo a GitHub Pages / cualquier hosting estático.
2. Escribe un canal en el campo de arriba. Acepta:
   - `@MrBeast` (handle)
   - `https://www.youtube.com/@MrBeast` (URL completa)
   - `UCX6OQ3DkcsbYNE6H8uQQuVA` (ID de canal)
3. Presiona **Agregar canal**. Repite con todos tus canales.
4. Usa **🔄 Actualizar todo** para refrescar las vistas, y el selector para ordenar por vistas, fecha o nombre.
5. Todo se guarda en el `localStorage` de tu navegador — nadie más lo ve, y no necesitas servidor ni base de datos.

## Cómo funciona (sin API key)

No usa la YouTube Data API oficial, así que no necesitas crear ninguna API key. En su lugar:

1. Resuelve el `@handle` a un ID de canal leyendo la página pública del canal.
2. Obtiene el video más reciente desde el **feed RSS oficial** de YouTube (`/feeds/videos.xml?channel_id=...`), que trae título, miniatura y fecha.
3. Lee el **conteo de vistas** desde la página pública del video (YouTube no lo expone en el RSS).

Como el navegador no puede pedir estas páginas directamente por restricciones CORS, las peticiones pasan por un proxy CORS público (`allorigins.win`, con `corsproxy.io` como respaldo). Esto es **menos confiable que una API oficial**:

- Puede tardar unos segundos por canal.
- Si YouTube cambia el HTML de sus páginas, o el proxy público está caído/saturado, algunas tarjetas mostrarán un error con botón de "Reintentar".
- Es apto para uso personal, no para tráfico alto.

### Si más adelante quieres más estabilidad

Si en algún momento consigues una **YouTube Data API key** (gratis en Google Cloud Console), se puede migrar la app para usar `search.list` + `videos.list` en vez del scraping — es mucho más confiable y rápido. Solo pídemelo.

## Privacidad

Ningún dato se envía a un servidor propio: tu lista de canales vive solo en tu navegador (`localStorage`). Las llamadas de red van directo a YouTube (vía el proxy CORS) y no pasan por ningún backend intermedio de esta app.

## Descargar videos (`descargar.html`)

Página adicional para descargar un video de YouTube para **uso personal**. Igual que el resto de WebYT, es un archivo estático sin backend propio: le pide a un servidor de conversión compatible con la [API de cobalt](https://cobalt.tools) (proyecto open-source) que prepare el archivo, y el navegador dispara la descarga desde ahí.

1. Abre `descargar.html`, pega el link del video, elige formato/calidad y presiona **Descargar**.
2. Por defecto usa la instancia pública oficial de cobalt (`https://api.cobalt.tools`). Si en algún momento esa instancia pide autenticación o está caída, puedes generar una API key en cobalt.tools, o apuntar a otra instancia (incluyendo una propia, self-hosted) desde **⚙️ Ajustes avanzados**.
3. Respeta siempre los derechos de autor y los términos de servicio de YouTube — esto es para guardar contenido propio o de uso personal, no para redistribuir.
