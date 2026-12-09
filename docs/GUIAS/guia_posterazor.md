# PosteRazor: carteles y pósteres en varias hojas

[← Volver a guías y tutoriales](./README.md)

Última actualización: 2026-12-09

## ¿Para qué sirve?

PosteRazor permite convertir una imagen en un PDF dividido en varias hojas. Después de imprimirlas, se pueden recortar y unir para armar carteles, pósteres, pancartas o diseños de banderas para el aula y los actos escolares.

El programa prepara la imagen para imprimirla: no es necesario contar con una impresora de gran formato. Para obtener un buen resultado conviene elegir una imagen de buena resolución, especialmente si se va a ampliar mucho.

## Instalación en Ubuntu

1. Abrí **Software de Ubuntu** o el **Centro de aplicaciones**.
2. Buscá **PosteRazor**, seleccionalo y elegí **Instalar**.
3. Cuando termine, abrí el menú de aplicaciones, escribí **PosteRazor** y hacé clic en su icono.

También podés instalarlo desde una terminal:

```bash
sudo apt update
sudo apt install posterazor
```

Ingresá tu contraseña si el sistema la solicita; al escribirla no se muestran caracteres. Si el paquete no aparece, puede ser necesario habilitar el repositorio **Universe** desde Software y actualizaciones y volver a actualizar la lista de paquetes. El paquete está disponible, por ejemplo, para Ubuntu 22.04, 24.04 y 26.04; la versión puede variar.

## Instalación en Windows

1. Entrá a la [página de descargas de PosteRazor](https://posterazor.org/download/). Esta página se presenta como un archivo comunitario del programa.
2. En la sección **Windows**, descargá el instalador **Installer (.exe)**.
3. Abrí el archivo descargado y seguí las indicaciones del instalador.
4. Al finalizar, buscá **PosteRazor** en el menú Inicio y abrilo.

Si Windows muestra una advertencia de seguridad, comprobá la procedencia del archivo y consultá con soporte antes de ejecutarlo; no ignores la advertencia automáticamente. La página también ofrece una versión portátil en ZIP, que se descomprime para usarla sin instalación.

## Crear un póster: ejemplo paso a paso

Las capturas del ejemplo corresponden a Ubuntu y a PosteRazor 1.5.1. En Windows el uso es similar, aunque la apariencia de las ventanas puede cambiar. Usaremos una imagen llamada `montain_pastel.jpg` guardada en la carpeta **Imágenes**.

### Paso 1. Cargar la imagen

1. Abrí PosteRazor. En la primera pantalla, hacé clic en el icono de **carpeta** junto a «Imagen de entrada».
2. Buscá la carpeta donde guardaste la imagen, por ejemplo **Imágenes**.
3. Seleccioná `montain_pastel.jpg` —o la imagen que quieras utilizar— y confirmá con **OK**.
4. Comprobá la vista previa y hacé clic en **Siguiente**.

### Paso 2. Elegir el papel y los márgenes

1. En **Formato de papel**, seleccioná **DIN A4**.
2. Elegí orientación **Horizontal**, como en el ejemplo. También podés usar vertical si se adapta mejor a tu diseño.
3. En **Márgenes**, dejá **1,5 cm** en cada lado, como en el ejemplo. Estos bordes se pueden recortar después de imprimir.
4. Hacé clic en **Siguiente**.

> **Importante:** poner los márgenes en cero no garantiza una impresión sin bordes. Muchas impresoras no imprimen hasta el borde del papel y pueden recortar parte de la imagen. Usá cero solo si tu impresora admite impresión sin bordes en ese formato y está configurada para ello.

### Paso 3. Definir la superposición

La **superposición** es una franja de imagen repetida entre hojas vecinas. Sirve para hacer coincidir las partes y pegarlas; es distinta del margen blanco de la hoja.

En el ejemplo se cambió el valor de 2 cm por **1 cm**, tanto en **Anchura** como en **Altura**. Elegí la posición de superposición que te resulte cómoda y presioná **Siguiente**.

### Paso 4. Elegir el tamaño final

1. Seleccioná **Tamaño en páginas** para definir el póster según la cantidad de hojas.
2. En el ejemplo se eligieron **3 páginas de ancho**. El programa calculó aproximadamente **2,9 páginas de alto** para conservar las proporciones de la imagen.
3. Observá la cuadrícula de la vista previa: en este caso resulta un póster de **3 columnas por 3 filas**, es decir, **9 hojas**.
4. Ajustá el tamaño o la alineación si lo necesitás y presioná **Siguiente**.

También se puede definir el tamaño total en centímetros o mediante un porcentaje. Cuantas más hojas elijas, mayor será el póster y más papel y tinta necesitarás.

### Paso 5. Guardar el PDF

1. En **Guardar el póster**, hacé clic en el botón con el icono de guardar.
2. Elegí una carpeta y escribí un nombre, por ejemplo `poster1.pdf`.
3. Confirmá con **OK**. Buscá el archivo en la carpeta elegida y abrilo para revisar sus páginas.

En el ejemplo, `poster1.pdf` contiene nueve páginas: cada una muestra una parte de la imagen y, juntas, forman el póster.

## Imprimir y armar

1. Abrí el PDF y revisá la cantidad de páginas y su vista previa.
2. En el cuadro de impresión, seleccioná el mismo papel y orientación elegidos en PosteRazor: en el ejemplo, **A4 horizontal**. Para conservar el tamaño previsto, elegí **tamaño real** o **100 %**, sin ajustar ni volver a dividir las páginas. Si la impresora advierte que hay contenido fuera del área imprimible, revisá los márgenes y hacé una prueba.
3. Imprimí primero una página de prueba si tenés dudas sobre los márgenes o los colores. Después imprimí el resto.
4. Ordená las hojas siguiendo la vista previa del póster. Recortá los bordes blancos que molesten, sin eliminar toda la zona de superposición.
5. Hacé coincidir las partes repetidas y uní las hojas con pegamento o cinta adhesiva.

**Consejo:** antes de imprimir un cartel grande, verificá que el texto de la imagen sea legible y que el tamaño y la cantidad de hojas sean adecuados para el espacio disponible.

## Enlaces útiles

- [Descargas de PosteRazor](https://posterazor.org/download/) — archivo comunitario con opciones para Windows y código fuente para Linux.
- [Paquete PosteRazor en Ubuntu](https://packages.ubuntu.com/search?keywords=posterazor).
- [Repositorio del proyecto PosteRazor](https://github.com/aportale/posterazor).
