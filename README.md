# G-FIVE — catálogo web

Sitio estático, rápido y adaptable a móvil para que clientes vean productos, los agreguen a una lista de cotización y contacten ventas por WhatsApp. Usa los recursos oficiales guardados en `assets/brand/`. No consulta Profit, no muestra inventario en vivo y no cobra en línea.

## Estado del catálogo

El catálogo inicial contiene productos y precios de una exportación de Profit revisada para publicación. Las categorías se asignaron según las descripciones para facilitar la búsqueda y pueden ajustarse; no se añadieron especificaciones de producto. Los precios se muestran en USD como referencia; el equipo de ventas confirma precio final y disponibilidad por WhatsApp. La web no publica cantidades ni consulta existencias en vivo. Algunas fotos son ilustrativas; las fotos oficiales verificadas se agregan progresivamente por SKU.

## Abrir en la PC

Se necesita Node.js, sin instalar paquetes externos:

```powershell
npm start
```

Abre `http://localhost:4173`. Para probar en un celular conectado al mismo Wi-Fi, abre `http://IP-LOCAL-DE-LA-PC:4173`; el firewall de Windows debe permitir la conexión entrante. Ese enlace local no funciona desde cualquier lugar; para acceso público se debe desplegar con HTTPS.

Antes de subir una actualización del catálogo, valida que los códigos no estén duplicados y los precios sean válidos:

```powershell
npm run check
npm run build
```

`npm run build` prepara solo los archivos públicos del sitio en `dist/`; no incluye README, scripts de mantenimiento ni CSV de muestra.

### Recorrido corto para revisar el catálogo

1. Abre el catálogo, prueba los filtros de categoría y busca un código o nombre.
2. Haz clic en la foto de un producto para abrir sus detalles; vuelve a hacer clic en la foto para ampliarla. La descripción larga se puede desplazar dentro de su panel.
3. Agrega dos productos y pulsa **Mi cotización**.
4. Cambia cantidades y escribe una nota de ejemplo.
5. Revisa el mensaje preparado para WhatsApp.
6. Recuerda que no hay stock en vivo y que Ventas confirma disponibilidad y precio final.

## Configurar para la tienda

1. Edita `config.js`:
   - `storeName`: nombre que G-FIVE autorice para el sitio.
   - `whatsappNumber`: WhatsApp de ventas en formato internacional, solo dígitos. Venezuela: `58` + número, sin `+`, espacios ni guiones. Mantener un canal autorizado y activo.
   - `showDemoNotice`: mantener `true` mientras haya fotos referenciales o sea necesario recordar que Ventas confirma el precio y la disponibilidad.
2. Los recursos oficiales están guardados en `assets/brand/`. Las imágenes genéricas de producto son referencias visuales, no fotos exactas del inventario.
3. Exporta el inventario/precios aprobados desde Profit a CSV. No exportar costo interno, proveedor, margen, datos de clientes ni otros campos confidenciales.
4. Ajusta el CSV a las columnas `codigo;nombre;marca;categoria;precio_usd;etiqueta;descripcion;imagen;destacado`. El código debe ser único. El precio debe ser el precio de venta aprobado.
5. Guarda fotos autorizadas WebP/JPG optimizadas en `assets/products/`, con el código/SKU en el nombre, y referencia su ruta relativa, por ejemplo `assets/products/GF-002.webp`. Se pueden incorporar por tandas, empezando por los productos más consultados.
6. Genera el catálogo:

```powershell
node scripts/catalog-from-csv.js .\catalogo-aprobado.csv
```

El programa valida las columnas, códigos duplicados, precios y rutas de imágenes; genera `data/catalog.js`. No modifica el CSV original. Revisa el catálogo en pantalla antes de publicar.

Para 3.000 productos, usar miniaturas WebP de unos 60–120 KB, proporción consistente, nombres basados en código/SKU y carga diferida. El inventario se filtra localmente en el navegador. No subir cantidades, costos, márgenes, proveedores ni el archivo interno completo de Profit.

## Lista y WhatsApp

- El usuario puede agregar varios productos, editar cantidades o quitarlos.
- La barra superior permanece disponible al desplazarse; desde ahí se puede volver a **Inicio** y buscar productos. En móvil, abre la búsqueda con el botón de lupa.
- Al iniciar una búsqueda se ocultan la portada y las categorías para mostrar los resultados justo debajo de la barra fija; al limpiar la búsqueda se restaura la vista completa.
- El tema **Noche** (azul y dorado) es el predeterminado; el botón de sol/luna alterna a **Claro** y guarda la preferencia en ese navegador.
- La lista se conserva en `localStorage` de ese navegador/dispositivo.
- La lista muestra el código de catálogo/barra, nombre, cantidad, precio unitario, subtotal por producto y total estimado.
- Al enviar, se abre `wa.me` con ese desglose, el total y la nota opcional.
- Las fotos de referencia para ratones, teclados y equipos están incluidas localmente en `assets/products/`, así que cargan junto con el sitio; son ilustrativas y no representan necesariamente el producto o inventario real. Imágenes de referencia de Unsplash.
- Si un producto importado de Profit se llama cámara, DVR/NVR o cable, el catálogo usa una imagen de referencia de esa categoría cuando la fila no incluye una foto propia. No agrega artículos ni cambia los datos del inventario.
- No hay stock en vivo ni reserva de productos. Ventas debe confirmar disponibilidad y precio final.
- El número de WhatsApp configurado debe ser un canal autorizado de ventas y permanecer activo.

## Publicación para abrir desde cualquier lugar

GitHub Pages sirve esta web estática sin base de datos. El usuario debe abrir el URL HTTPS en el celular. En Chrome Android: menú → **Añadir a pantalla principal**; en Safari iOS: **Compartir → Añadir a pantalla de inicio**.

Este proyecto se publica desde un repositorio público de GitHub: los productos, códigos, precios y fotos cargados son visibles para cualquiera. No publicar cantidades de stock, costos, márgenes, proveedores ni el archivo interno completo de Profit.

Página publicada:

`https://gfive-ve.github.io/tienda/`

### GitHub Pages con GitHub Actions

1. El repositorio `gfive-ve/tienda` se publica como público.
2. En **Settings → Pages**, seleccionar **GitHub Actions** como fuente. El workflow `.github/workflows/pages.yml` publica el sitio al hacer push a `main`.
3. Esperar que termine correctamente el workflow y abrir `https://gfive-ve.github.io/tienda/`.
4. Probar en celular: búsqueda, filtros, lista, cantidades y enlace de WhatsApp.

Si el despliegue automático falla, revisar la ejecución del workflow en la pestaña **Actions** y la fuente de publicación en **Settings → Pages**.

## Actualización quincenal

Exportar desde Profit solo la lista pública autorizada, actualizar el CSV y fotos por SKU, regenerar `data/catalog.js`, revisar en móvil y desplegar. Mantener una copia del CSV publicado por fecha. El precio siempre debe mostrar fecha de actualización/aclarar que se confirma por WhatsApp; no publicar cambios automáticamente sin aprobación del responsable de G Five.

## Límites y cosas que no promete este demo

- Sin inventario en vivo ni integración con Profit.
- Sin pagos web, cuentas de clientes, órdenes confirmadas ni reservas.
- La lista existe solo en el dispositivo donde se armó.
- Un precio visible es referencia; el equipo de ventas confirma el monto y disponibilidad.
- El lanzamiento con Instagram, marca y contenido reales requiere visto bueno de G Five.
