# LunaByte Studio · Portafolio de juegos Scratch para GitHub Pages

Este paquete contiene un sitio estático responsive y un taller de publicación local,
sin instalación, npm ni base de datos. LunaByte es un nombre de ejemplo: puedes
cambiarlo, junto con el seudónimo y la descripción, desde el editor.

## 1. Abrir y probar el sitio
1. Extrae todo el ZIP en una carpeta de tu computadora.
2. Abre `sitio/index.html` en Chrome, Edge o Firefox.
3. Selecciona un juego y pulsa Jugar. La ventana de juego permite reiniciar,
   usar pantalla completa (si el navegador lo permite), abrir el HTML aparte y cerrar.

Los 3 ejemplos son videojuegos originales HTML5 de demostración, no proyectos
Scratch reales. Sus portadas son ilustraciones conceptuales, no capturas.
Puedes borrarlos y reemplazarlos por tus creaciones. La capacidad total es 15.

## 2. Agregar tus juegos Scratch
1. En Scratch, guarda el proyecto como archivo `.sb3`.
2. Usa [TurboWarp Packager](https://packager.turbowarp.org/) para empaquetarlo
   como HTML autocontenido (HTML de un solo archivo). Comprueba que funciona
   al abrir el HTML por separado. El editor no convierte archivos .sb3.
3. Abre `Editor_LunaByte.html` en tu navegador.
4. Borra los ejemplos que no necesites. Arrastra o selecciona tus HTML.
5. Con **Editar**, modifica nombre, tipo de juego, descripción, imagen de portada
   o reemplaza el archivo HTML. Con **Probar**, revisa cada juego.
6. Personaliza el estudio. **Guardar respaldo** descarga un JSON con los archivos
   y las configuraciones. **Abrir respaldo** permite recuperar tu trabajo después.
7. Pulsa **Exportar sitio ZIP**. El ZIP generado contiene exclusivamente el sitio
   público y sus juegos; extrae sus archivos antes de subirlos.

**Importante:** el taller edita una copia en memoria, no el repositorio remoto.
El editor no requiere contraseña ni token. Guarda el respaldo antes de cerrar
el navegador. No subas el respaldo ni el editor a GitHub si deseas mantenerlos
privados. No publiques datos personales de una persona menor de edad.

El taller acepta hasta 15 archivos HTML autónomos. No admite un HTML que dependa
de archivos externos locales (por ejemplo una carpeta de JavaScript o imágenes)
a menos que estos se integren al HTML. El límite preventivo de cada HTML es 90 MB,
y de portada 10 MB; para archivos grandes usa un cliente Git, según los límites
vigentes de GitHub. Los juegos con servicios externos pueden requerir conexión.
Solo carga código propio o de confianza. Los juegos integrados se ejecutan en
un iframe aislado; si un juego requiere almacenamiento u otras funciones
restringidas, usa Abrir aparte. Los controles móviles dependen de cada juego.

## 3. Publicar
1. Accede a GitHub y crea un repositorio, por ejemplo `lunabyte-games`.
   Puedes publicar en un repositorio público con GitHub Free.
2. Para la primera versión, copia **el contenido de** `sitio/` a la raíz del
   repositorio (no la carpeta sitio). Para publicar una versión personalizada,
   copia el contenido del ZIP exportado por el taller en su lugar.
   Incluye index.html, assets/, juegos/ y .nojekyll.
3. Haz commit en la rama `main`.
4. Abre Settings > Pages. En Build and deployment, selecciona
   Deploy from a branch, main y / (root).
5. Pulsa Save. La sección Pages te indicará la URL cuando se publique.
   Una URL típica de proyecto es https://TU_USUARIO.github.io/lunabyte-games/.

En cada futura modificación, reemplaza los archivos del sitio con los del nuevo
ZIP. Elimina del repositorio los HTML o imágenes antiguos que ya no correspondan.
El taller genera rutas relativas y funciona en un subdirectorio del dominio.

Documentación oficial:
- https://docs.github.com/es/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- https://docs.github.com/es/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Archivos
- sitio/index.html: galería pública, filtros, búsqueda y reproductor.
- sitio/juegos/: tres juegos HTML independientes iniciales.
- sitio/assets/: ilustraciones originales, fuentes DM Sans y licencia OFL.
- sitio/.nojekyll: indica publicación estática.
- Editor_LunaByte.html: taller de administración y exportación local.
- LEEME.md: esta guía.

No se incluye ni solicita acceso a tu cuenta de GitHub.
