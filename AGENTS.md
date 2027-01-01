# AGENTS.md — Suits Agency

Estas instrucciones se aplican a todo el repositorio. Estándar de identidad visual vigente desde el 1 de enero de 2027.

## Identidad visual

- Violeta corporativo principal: `#613FDC` (RGB 97, 63, 220). Usarlo en botones, contornos, gráficos y efectos.
- Fondo negro profundo: `#050508`. Texto principalmente blanco `#FFFFFF`, con énfasis cian `#00D4FF`.
- Oswald Bold (700) en títulos principales y encabezados; Oswald Medium (500) en títulos secundarios; Inter en textos informativos y subtítulos.
- Estética moderna, tecnológica, elegante y profesional. Priorizar jerarquía, legibilidad, contraste, equilibrio y aire visual. Evitar decoración innecesaria.
- Colores auxiliares permitidos si cumplen una función comunicativa, semántica, ilustrativa o visual concreta y no desplazan los corporativos. Amarillo en textos corporativos solo para resaltar la palabra «semillas» en letra pequeña.
- Conservar el logotipo gráfico. Usar los tokens y componentes compartidos de `styles.css`; evitar duplicar valores en páginas nuevas. Para variantes de texto, elegir tonos con contraste suficiente.
- No migrar automáticamente componentes, imágenes, credenciales, publicaciones u otras páginas aprobadas. Revisar el alcance y hacer cambios progresivos. Las hojas incrustadas pueden conservar estilos heredados.

## Redacción y alcance

- Español latinoamericano, trato de tú, claro y directo; enfoque regional de Latinoamérica y el Caribe. No destacar un país particular salvo solicitud expresa.
- Escribir BIGO LIVE, Suits Agency y Suits Academy. No prometer ingresos garantizados.
- Mantener información pública verificada. No incorporar datos operativos internos, datos personales ni secretos en código, comentarios, metadatos o datos estructurados.
- No alterar reglas de pagos, datos estructurados, rutas, SEO, captación, analítica ni comportamiento de formularios fuera del alcance autorizado. No inventar políticas.
- Preservar cambios previos y distinguir una referencia histórica de una decisión vigente.

## Desarrollo y revisión

- Consultar [README.md](README.md) y revisar la versión actual antes de editar. El [historial técnico](docs/HISTORIAL_TECNICO.md) conserva medidas preventivas, no políticas nuevas ni autorización para restaurar decisiones anteriores. Mantener los cambios focalizados y documentar el alcance.
- Usar HTML semántico, foco visible, etiquetas y controles accesibles. Mantener recursos ligeros y no añadir dependencias innecesarias.
- Validar en navegador simulado anchos 360, 390, 430, 768 y 1366 px; revisar también texto al 150 % y al 200 %. Comprobar fuentes cargadas, títulos, contraste, menú, acordeones, tablas, pie, botón flotante y ausencia de desbordamientos. Las tablas pueden desplazarse internamente si el contenido lo requiere.
- Probar enlaces y controles afectados; formularios sin enviar datos reales y calculadoras con valores límite, errores y recuperación. No enviar eventos reales de analítica durante QA.
- Registrar pruebas realizadas y pendientes con evidencia. No afirmar una aprobación si hay fallos o controles aplicables pendientes.

## Publicación

Trabajar en rama independiente, con revisión previa y cambios fáciles de auditar. Una aprobación visual parcial no autoriza publicar. No fusionar en la rama de producción ni desplegar sin autorización expresa para la versión y el alcance concretos. Tras publicar una versión autorizada, comprobar en producción las rutas y las interacciones afectadas.
