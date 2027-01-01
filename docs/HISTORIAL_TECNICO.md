# Historial técnico y medidas preventivas

Revisión documental: 01/01/2027.

Este archivo conserva las lecciones del desarrollo anterior para que no se repitan errores. **No constituye una autorización para restaurar contenido, políticas, flujos ni estilos históricos.** La guía vigente es [README.md](../README.md) y las instrucciones de trabajo están en [AGENTS.md](../AGENTS.md).

El README anterior se conserva íntegro en el historial de Git: [versión anterior a la auditoría](https://github.com/suitsagencylat/suitsagencylat.github.io/blob/bac7699071ca806c53f5ec1aaec879c3a1f83f33/README.md). Consultarlo como registro histórico, nunca como fuente de verdad operativa.

## Lecciones que siguen siendo útiles

| Componente o error | Medida preventiva |
|---|---|
| Botones de anchuras distintas | Usar la geometría compartida de CTA. Si cambia su ancho, revisar el contenedor de la credencial del hero y los accesos. |
| Desbordamientos en móvil | Conservar `box-sizing`; localizar el elemento que desborda. En flex, revisar el mínimo intrínseco (`min-width: 0`) también en contenedores padre. |
| Tabla de cobro recortada | Revisar `table-layout: fixed`, envoltura de texto y tamaño de columnas; no ocultar el problema con el overflow del cuerpo. |
| Encabezado fijo encima del contenido | Mantener coordinadas la altura del header, la posición de la cinta y el padding del contenido. No convertir la leyenda absoluta del logo en un elemento que empuje el título sin revisar su composición. |
| Cinta acelerada al sumar mensajes | Su recorrido tiene duración fija: reevaluar duración y distancia cuando cambie el texto. |
| Iconos ausentes | Versiones CDN de Font Awesome y sus hashes SRI deben corresponder; verificar los iconos en todas las rutas afectadas. |
| Navegación incompleta | Los enlaces viven en cada HTML; revisar los duplicados de menú y los textos/contextos de enlaces, no solo `include.js`. |
| Tabla invisible para lectores sin JS | Mantener las filas HTML además de los datos para el cálculo, y verificar que las cifras coincidan. |
| Tabla y cálculo desincronizados | Actualizar los dos lados según modalidad y probar cada tramo y casos límite. |
| Etiquetas de búsqueda contradictorias | Cambiar texto visible, títulos, descripciones y JSON-LD de forma coherente cuando corresponda. |
| CTA oculto por WhatsApp flotante | Preservar la lógica de separación del CTA principal del hero; revisar otros puntos de solapamiento en móvil. |
| Métricas equivocadas | Diferenciar clic de invitación, solicitud recibida y firma efectiva. No añadir eventos reales durante pruebas. |
| Política de privacidad desactualizada | Comparar los datos solicitados y proveedores declarados con los sistemas activos; no sustituir contacto formal por un canal distinto sin validación. |
| Rutas excluidas e indexación | Mantener coherencia entre meta robots y las exclusiones del sitemap. No confundir exclusión de buscadores con protección de acceso. |

## Carrusel y credencial de Inicio

- El carrusel usa tarjetas que se voltean, no un reproductor de video. No restaurar antiguos clips sin un encargo específico.
- El contexto 3D debe permanecer en el elemento de volteo (`.reel-flip`), no en las capas de recorte; el estado de perspectiva debe corresponder a la tarjeta activa. Al cambiar de tarjeta, restablecer la cara frontal.
- Los controles de anterior, siguiente, giro e indicadores están fuera de la pista. No eliminarlos al sustituir tarjetas, ni introducir referencias a elementos que el script no encuentra.
- La credencial del hero y el generador de imágenes son componentes relacionados pero independientes; no asumir que sus dimensiones se sincronizan automáticamente. Si se modifica una promesa visual o textual, comprobar el otro componente en el alcance autorizado.
- Títulos y textos de controles pueden estar duplicados en HTML y código de interacción. Verificar el contenido inicial y el estado después de usar el control.
- Si se modifica una credencial, comprobar la salida en Canvas con las fuentes cargadas, mantener el tamaño previsto y verificar recorte, alineación y recursos del mismo origen. No confiar exclusivamente en `document.fonts.check()` cuando el stylesheet de una fuente puede no haberse cargado: comprobar también la métrica/renderización real.
- No utilizar datos personales reales para probar plantillas. Los atributos de indexación no protegen una herramienta de accesos no autorizados.

## Plantillas gráficas y exportación

Las plantillas gráficas anteriores pueden conservar Bebas Neue, Inter y Roboto Mono incrustadas. Se documentan aquí como antecedente de implementación, **no como identidad visual vigente**.

- Capturar el elemento `.placa` a sus dimensiones previstas en lugar de capturar la ventana completa: evita franjas del navegador y recortes de resplandores.
- Verificar dimensiones del PNG antes de entregar; las fuentes incrustadas evitan carreras de carga y hacen reproducible la exportación offline. Usar subconjuntos que conserven todos los caracteres necesarios.
- Efectos de fondo sin texto y piezas con texto pueden requerir intensidades distintas; conservar la distinción cuando se valide una nueva versión.
- No recuperar montos de placas antiguas ni convertir ejemplos de ingresos en promesas; remitir a la tabla vigente si corresponde.
- Mantener alternativas accesibles y respetar preferencias de movimiento reducido cuando se modifiquen animaciones.

## Decisiones antiguas que no se aplican automáticamente

- Las cifras fijas sobre la cantidad de páginas, menús, artículos o resultados de búsqueda pertenecen a inventarios históricos. El sitio creció y debe comprobarse con el inventario actual.
- La estructura anterior de pagos, la descripción de un único formulario proveedor y el antiguo recorrido de Registro no son documentación operativa actual.
- Los antiguos colores y Bebas Neue fueron sustituidos como estándar para nuevas piezas el 01/01/2027. Las piezas no migradas mantienen su versión hasta que se autorice revisarlas.
- Los experimentos abandonados de carrusel, CTA, diseño de credencial y estructura de Inicio permanecen en Git. El resultado visible aprobado y la decisión vigente prevalecen sobre cualquier propuesta histórica.
- No reutilizar declaraciones operativas antiguas sobre afiliación, elegibilidad, remuneración o verificación de identidad. Confirmar las condiciones vigentes con Dirección.
- No copiar información histórica interna, detalles privados ni cifras no verificadas a entregables públicos.
