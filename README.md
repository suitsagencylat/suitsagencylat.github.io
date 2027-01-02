# Suits Agency — sitio web

Sitio oficial de Suits Agency, agencia oficial de BIGO LIVE en Latinoamérica y el Caribe: https://suitsagency.lat.

**Documentación revisada el 01/01/2027.** Este README describe la organización actual del código y las reglas de mantenimiento. No sustituye las políticas de BIGO LIVE validadas por Dirección ni autoriza publicaciones. Las instrucciones transversales están en [AGENTS.md](AGENTS.md); los antecedentes y errores técnicos que conviene conservar están en [Historial técnico](docs/HISTORIAL_TECNICO.md).

## 1. Estructura y responsabilidad de las páginas

Sitio estático publicado mediante GitHub Pages. Cada ruta debe resolver una intención de búsqueda propia.

| Ruta | Responsabilidad |
|---|---|
| `/` | Marca, agencia oficial, propuesta de valor y captación. |
| `/quienes-somos/` | Historia, identidad institucional y confianza. |
| `/registro/` | Requisitos, postulación oficial, invitación y actividad previa. |
| `/soporte/` | Dudas frecuentes, orientación y reglas operativas públicas. |
| `/academia/` | Suits Academy, tutoriales y formación para emisores. |
| `/pagos/` | Comparación y acceso a las modalidades de pago. |
| `/pagos/mensual/` | Explicación, tabla y calculadora mensual. |
| `/pagos/semanal/` | Explicación, tabla y calculadora semanal. |
| `/blog/` | Índice de contenidos informativos y guías. |
| Artículos individuales | Páginas de contenido con URL canónica propia, enlazadas desde el blog o las páginas pertinentes. |

`privacidad/index.html` es el documento de privacidad; `404.html` es la página de error. El sitemap declara las exclusiones de rutas que no deben indexarse. No mantener un recuento fijo de páginas en esta documentación: utilizar el inventario real del repositorio antes de cambios transversales.

### Archivos compartidos

| Archivo | Función |
|---|---|
| `styles.css` | Tokens de marca, estilos comunes, encabezado, botones, superficies, redes y pie. |
| `include.js` | Menú, estado de navegación y botón flotante de WhatsApp. |
| `tracking.js` | Eventos de medición por destinos e interacciones. |
| `robots.txt`, `sitemap.xml` | Directrices de rastreo y sitemap generado por GitHub Pages. |
| `CNAME` | Dominio del sitio. |

Algunas páginas usan estilos, recursos o scripts incrustados, en particular Suits Academy. Antes de cambiar un componente compartido, verifica cuáles lo importan y cuáles tienen copias o reglas propias. No supongas que editar un archivo actualiza todo el sitio.

## 2. Identidad visual vigente

**Aprobada el 01/01/2027** para piezas nuevas y revisiones autorizadas. La adopción del estándar no implica migración automática de piezas anteriores.

| Color | HEX | Uso |
|---|---|---|
| Violeta principal | `#613FDC` (RGB 97, 63, 220) | CTA, contornos, efectos y elementos gráficos. |
| Negro profundo | `#050508` | Fondo principal. |
| Blanco | `#FFFFFF` | Texto principal. |
| Cian | `#00D4FF` | Énfasis, enlaces e indicadores. |
| Gris claro | `#E0E0E0` | Texto secundario con contraste suficiente. |

- Oswald Bold (700) en títulos principales y encabezados.
- Oswald Medium (500) en títulos secundarios.
- Inter en textos informativos y subtítulos.
- Estética moderna, tecnológica, elegante y profesional; jerarquía, legibilidad, aire y contraste antes que ornamento. Los colores auxiliares son válidos por su función comunicativa, semántica, ilustrativa o visual. No usar amarillo en textos corporativos salvo para destacar únicamente «semillas» en letra pequeña.
- Conservar el logotipo gráfico. Reutilizar las variables y componentes compartidos. Para texto sobre fondos oscuros, elegir variantes suficientemente contrastadas; no convertir el violeta principal en un color de texto indiscriminado.
- La migración visual de páginas, credenciales y plantillas heredadas es progresiva y requiere revisión de la versión exacta. Las fuentes anteriores en piezas no migradas no son una regla nueva de marca.

## 3. Maquetación y componentes

- Mantener `box-sizing: border-box` global. Solucionar desbordes en el elemento responsable, no escondiendo contenido con `overflow-x: hidden`.
- Reutilizar `.container` y sus márgenes compartidos. Para una variante, ajustar la variable `--ancho` en lugar de redefinir el contenedor entero.
- El sistema de CTA compartido define radio, padding y ancho. Si cambia el ancho, revisar las dependencias del hero. Mantener una acción principal clara; WhatsApp y accesos secundarios no deben competir con ella.
- La navegación está escrita en el HTML, de modo que los enlaces existen antes de ejecutar JavaScript. `include.js` controla el menú y la página activa. Recorre todos los HTML afectados cuando se añade o modifica un enlace.
- Conservar una relación coherente entre altura del encabezado fijo, posición de la cinta y padding superior del contenido. Los títulos largos deben poder crecer y los elementos flotantes no deben tapar contenido.
- Si una tabla necesita ancho adicional, permitir desplazamiento **dentro de su contenedor** sin provocar desplazamiento horizontal de toda la página. Verificar `min-width: 0` en elementos flex y el comportamiento de las columnas.
- Mantener controles con nombre accesible, foco visible, navegación por teclado, avisos de estado y contenido legible al ampliar texto.
- Font Awesome: al actualizar la versión CDN, utilizar la etiqueta completa y su hash SRI correspondiente. No cambiar solo la versión o el hash. Revisar iconos usados y referencias en todos los HTML afectados.

## 4. Criterios editoriales y de negocio

- Español latinoamericano neutro, trato de tú; BIGO LIVE, Suits Agency y Suits Academy. Referencias regionales y redacción clara, breve y profesional.
- Cada FAQ responde una sola intención desde la primera frase. Diferenciar independencia en otras plataformas de salida de la agencia.
- Distinguir **semillas del monedero**, **remuneración adicional por metas**, **horas válidas** y **retiros**. Las horas son una condición de remuneración, no una meta de semillas. BIGO LIVE valida y paga directamente; no prometer ingresos garantizados.
- No confundir ser emisor oficial con pertenecer a una agencia. Evitar generalizaciones no validadas sobre las formas de incorporación; aplicar las reglas públicas confirmadas por Dirección, sin reconstruir políticas a partir de comentarios antiguos.
- Los requisitos de edad y seguridad se explican donde corresponda. La verificación de identidad se realiza dentro de BIGO LIVE. No pedir documentos de identidad, contraseñas ni códigos por WhatsApp.
- Para la actividad previa, distinguir el ciclo mensual del semanal y el momento de aprobación. Si se menciona Live Data, explicar el plazo de actualización de actividad previa, la actualización posterior y que un retiro no reduce lo contabilizado para la meta.
- Cualquier cambio de regla operativa, remuneración, plazo, elegibilidad o oferta debe contrastarse con las decisiones vigentes de Dirección antes de editar. No introducir información interna ni personal en contenido, comentarios, JSON-LD o metadatos.

### Calculadoras y tablas

`/pagos/` es el acceso a las modalidades. La lógica y las tablas se mantienen por separado en los HTML mensual y semanal. No reutilizar la función de una modalidad para la otra.

- Conservar filas de tabla como HTML estático legible sin JavaScript, junto a los datos que utiliza la calculadora. Actualizar ambos lados y comparar cada tramo, no solo el total.
- En mensual se conserva `tiers`; en semanal se conserva `levels`. Los atributos `data-semillas` se usan para relacionar tablas y cálculo; preservar el resaltado, las filas expandibles y las notas aplicables.
- La conversión del monedero y la remuneración adicional se calculan por separado; redondear al presentar según la modalidad y aclarar que la cifra final la valida BIGO LIVE.
- Comprobar los límites propios de cada calculadora frente a su tabla. Un tope de la herramienta no es un límite de ganancias de BIGO LIVE.
- Antes de cambiar cifras, contrastar tabla, código, textos, modalidad, ciclo y ejemplos con la política validada; no copiar tablas de piezas antiguas.
- Probar vacío, cero, negativo, decimal, mínimo, máximo, valores adyacentes, entradas inválidas y recuperación. Comprobar las horas alrededor de cada umbral.

## 5. Registro, incorporación y medición

El formulario de `/registro/` es el punto principal de postulación. La versión comprobada solicita nombre, país, confirmación de edad, tipo de solicitud y si ya existe cuenta de BIGO LIVE. Si corresponde, habilita ID y captura opcional del perfil; cuando se pide invitación con una cuenta existente, debe existir el ID o su captura. Para solicitar solo información no se exige ID.

- Validar la entrada tanto en cliente como en el servicio receptor; no confundir cero, ausencia o error. Mantener los mensajes de campo y de estado accesibles.
- Conservar el flujo de referencia posterior a recepción confirmada. La referencia permite continuar por WhatsApp; no mostrar éxito si el servicio no ha confirmado recepción. Prevenir dobles envíos y permitir reintentos controlados.
- La agencia envía la invitación dentro de BIGO LIVE. El postulante la acepta en Chats, avisa a la agencia y BIGO LIVE realiza la aprobación. No prometer fechas de alta.
- Revisar que los proveedores y tratamientos declarados en privacidad se correspondan con las integraciones realmente activas. Los cambios de captación o conservación de datos requieren revisión específica.
- `tracking.js` registra eventos de navegación, WhatsApp, invitación y otras interacciones. No equiparar clics o aperturas de enlaces a postulaciones recibidas, solicitudes aprobadas o firmas confirmadas.
- No registrar identificadores de postulantes ni datos de contacto en eventos. Antes de tocar medición, revisar qué información contienen los parámetros y URLs. No enviar postulaciones reales ni eventos reales de analítica durante las pruebas.

## 6. SEO, AEO y GEO

- Priorizar contenido útil y verificable. No garantizar posiciones, clics o menciones por IA. No duplicar páginas para variantes de la misma consulta.
- Mantener la intención de cada ruta de la sección 1; la portada trabaja marca y categoría, y pagos, soporte, academia y blog sus intenciones específicas.
- Mantener coherencia entre contenido visible, `title`, descripción, Open Graph, Twitter Card y datos estructurados. No inventar reseñas, credenciales, testimonios ni ingresos.
- Conservar las URLs canónicas y los IDs de organización y sitio. Si se cambia un texto relevante citado en JSON-LD, comprobar su sincronización.
- `sitemap.xml` se genera con las rutas de los `index.html` estáticos y una lista de exclusión. Antes de añadir una ruta revisa indexabilidad, canonical, sitemap y enlaces internos. `robots.txt` permite rastreo; no cambiarlo sin verificar la consecuencia.
- `noindex` sirve para exclusión de buscadores, **no** para autenticar usuarios ni impedir acceso. No utilizarlo como mecanismo de seguridad. La política de privacidad debe permanecer accesible y enlazada aunque no se indexe.
- Medir con Search Console y GA4, distinguiendo impresiones, clics, CTR, consultas y conversiones reales. Los recuentos de páginas e indexación son datos dinámicos, no reglas permanentes.

## 7. Imágenes, recursos audiovisuales y plantillas

Optimizar imágenes para el tamaño real y usar texto alternativo útil. Conservar las piezas ya aprobadas y los recursos originales; no cambiar su encuadre, fuente, formato ni contenido fuera del alcance. Reutilizar licencias y fuentes autorizadas. Al revisar Suits Academy, comprobar reproducción y controles sin alterar módulos o tutoriales aprobados.

Para plantillas y exportaciones gráficas heredadas, consultar el [historial técnico](docs/HISTORIAL_TECNICO.md), comprobar qué fuentes utilizan realmente y capturar el elemento al tamaño esperado. No trasladar a nuevas piezas una decisión visual antigua sin contrastarla con el estándar vigente.

## 8. Control de calidad y publicación

1. Identificar versión, alcance, páginas y dependencias. Revisar historia de decisiones y la última versión aprobada.
2. **Editorial:** ortografía, coherencia, una intención por FAQ, precisión y ausencia de información interna.
3. **Visual:** recorrer arriba a abajo a 360, 390, 430, 768 y 1366 px con texto normal, al 150 % y 200 %. Verificar fuentes efectivamente cargadas, equilibrio, encabezado, menú, tablas, controles, pie y botón flotante. Distinguir simulación de prueba física.
4. **Funcional:** navegación, enlaces, controles, errores y recuperación; validaciones y cálculos según alcance; sin envíos reales ni medición real de pruebas.
5. Registrar pruebas verificadas, fallos, pendientes y controles no aplicables; corregir y repetir. No declarar la versión lista si falta un control aplicable.
6. Entregar vista previa exacta para Dirección. Una aprobación textual o visual parcial no autoriza publicar. Fusionar o desplegar solo con autorización expresa para esa versión y alcance; después verificar el resultado público.

**Estado de la revisión documental:** las reglas anteriores se contrastaron con la estructura y código disponibles el 01/01/2027. Las observaciones sobre integraciones o contenidos que requieren cambio de comportamiento o política no se implementan como parte de la documentación.
