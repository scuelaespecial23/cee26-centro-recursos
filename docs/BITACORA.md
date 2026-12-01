# Bitácora y mejoras futuras

## 2026-12-01 — Centro de recursos y posible sitio web

### Cambios realizados

- Se unificaron las dos guías de carpeta compartida en una guía para todo el personal, con acceso desde Ubuntu y Windows, montaje automático en Ubuntu y pautas de uso.
- Se actualizaron las referencias internas a la guía. Los enlaces externos a las dos rutas anteriores deberán actualizarse donde se hayan compartido.

### Idea a evaluar: sitio web

Transformar el centro de recursos en una web fácil de consultar desde computadoras y celulares, manteniendo los documentos existentes como fuente de contenido. Es una propuesta, no una decisión ni un proyecto implementado.

Una primera opción sería un generador estático de documentación basado en Markdown, por ejemplo MkDocs o Docusaurus, con navegación, búsqueda y diseño adaptable. Docusaurus utiliza React; una aplicación React a medida podría considerarse más adelante si aparecen necesidades interactivas que justifiquen su mantenimiento.

Evaluar el despliegue estático en Netlify, GitHub Pages u otro servicio, revisando condiciones, límites y costos vigentes antes de elegir. El acceso gratuito no implica privacidad: una web pública y sus archivos desplegados son accesibles para cualquiera.

### Pendientes para decidir antes de publicar

1. Definir qué información será pública y cuál requiere acceso restringido. Revisar especialmente detalles de red y servidores, procedimientos técnicos, enlaces, datos personales, fotos y archivos descargables. No publicar contraseñas, datos de estudiantes ni información sensible. Separar lo interno antes de publicar; ocultar enlaces no protege archivos.
2. Acordar responsables de contenido, revisión, mantenimiento y aprobación institucional. Identificar borradores y fechas de actualización.
3. Organizar la navegación por necesidades y destinatarios: personal, recursos pedagógicos y soporte TIC. Agregar búsqueda, accesibilidad por teclado, buen contraste y consulta desde celulares.
4. Comparar generadores estáticos, facilidad de edición y hosting; probar una versión pequeña antes de migrar. Mantener URLs o planificar redirecciones para enlaces existentes.
5. Definir dominio, identidad visual, procedimiento de publicación y respaldo. Confirmar licencias de imágenes, programas y recursos de terceros.

### Observaciones de la revisión

- `docs/INFRAESTRUCTURA/servidor_archivos_eee23.md` describe el estado y las cuentas validadas en mayo de 2026, y presenta usuarios individuales como futuros. Confirmar y actualizar el inventario real sin borrar el historial de validaciones.
- El borrador de política de carpeta compartida también requiere revisar la situación de las cuentas individuales y carpetas privadas. La plantilla de alta debe revisarse para no asumir privacidad sin verificar permisos ni enviar contraseñas por canales inseguros.
- Algunas páginas existen fuera del índice general, como la organización de Google Workspace, la política de seguridad y la restauración del backup. Revisar qué debe estar visible y para quién.
- Unificar la identificación institucional y nombres CEE23/CEE26, confirmar el significado de cada uno y actualizar textos de inicio que quedaron desfasados, por ejemplo la cantidad de propuestas.
- Revisar periódicamente enlaces externos, capturas, versiones, precios y requisitos de las propuestas y guías. Agregar responsables y fechas de revisión donde falten.
- Considerar reemplazar el HTML de navegación incrustado por navegación propia de la futura herramienta, verificando compatibilidad de enlaces e imágenes.
