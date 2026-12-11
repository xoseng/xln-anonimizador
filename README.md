# xln-anonimizador

**Versión 2.0.0** — herramienta local para seudonimizar documentos antes de enviarlos a una IA y restaurar después las respuestas. Pensada para documentación jurídica en español.

Se abre con doble clic en `Anonimizador.html` desde Chrome o Edge. No necesita instalación, servidor ni conexión a internet.

## Novedades de la versión 2.0.0

- **PDF con formato:** ahora se puede cargar un PDF y generar otro PDF anonimizado conservando el número de páginas, el tamaño visual de cada página y las fotografías.
- **Detección sobre el documento:** los datos encontrados se resaltan en su posición dentro de la página. Se puede navegar página a página y seguir usando la lista de detecciones y sus casillas.
- **Ocultación manual:** permite arrastrar un rectángulo sobre una firma, una cara, una matrícula o cualquier dato que el detector no encuentre, incluso si está dentro de una fotografía.
- **PDF reconstruido desde cero:** el resultado no reutiliza los objetos internos del PDF original. Cada página se rasteriza y se incorpora una capa de texto invisible con el texto no ocultado y los marcadores.
- **Metadatos limpios:** el PDF de salida no conserva los metadatos, formularios, adjuntos ni anotaciones del original.
- **Resolución ajustable:** 108, 144 o 180 ppp (180 ppp por defecto).
- Se mantienen la anonimización de texto, Word con formato, desanonimización y «Continuar un caso».

## Privacidad y seguridad

- Todo el procesamiento ocurre en el navegador, en el propio equipo.
- La página declara una Content Security Policy con `connect-src 'none'`, que bloquea las conexiones de red desde la aplicación.
- Las librerías se incluyen en `lib/`; no se carga nada de CDN.
- El PDF anonimizado se crea desde cero. El texto que se ha ocultado se sustituye en la capa de texto por su marcador y se cubre también en la imagen de la página.
- Las zonas ocultadas manualmente también se eliminan de la capa de texto invisible cuando contienen texto seleccionable.
- La tabla de equivalencias contiene datos reales y solo se guarda donde decida el usuario. No debe enviarse a la IA ni publicarse en GitHub.

**Importante:** es una herramienta de seudonimización asistida por patrones, no un sistema de anonimización automática infalible. Revisa todas las páginas del resultado antes de compartirlo. La tabla de equivalencias debe custodiarse como información personal.

## Funcionamiento

### Anonimizar texto

Se puede pegar texto o cargar `.txt` / `.md`. Se eligen los tipos de dato, se revisa lo detectado y se copia o descarga el texto anonimizado.

### Anonimizar Word

Se carga un `.docx` y se descarga otro Word con las sustituciones aplicadas, conservando el formato de los párrafos, tablas, cabeceras y pies que procesa el programa.

### Anonimizar PDF

1. Carga el PDF en la pestaña «1. Anonimizar».
2. Revisa la lista de detecciones y las zonas resaltadas en la vista de página.
3. Desmarca en la tabla cualquier dato que no quieras ocultar.
4. Navega por todas las páginas con «Página anterior» y «Página siguiente».
5. Si falta una firma, cara, matrícula u otro dato, activa «Ocultación manual» y arrastra un rectángulo sobre la zona. Se añadirá un marcador `[OCULTO_n]`. Puedes deshacer la última zona manual de la página actual.
6. Selecciona la resolución de salida. 180 ppp ofrece más detalle, pero genera archivos más grandes.
7. Pulsa «Descargar PDF anonimizado» y guarda también la tabla de equivalencias.

El PDF resultante tiene una imagen de cada página y una capa de texto invisible para que los marcadores y el texto no ocultado se puedan extraer. El PDF original se conserva en tu equipo: la aplicación no lo modifica.

### Desanonimizar y continuar un caso

Se carga la tabla de equivalencias y se pega la respuesta de la IA o se arrastra un Word con marcadores. Los marcadores se sustituyen por los datos reales. Para varios documentos del mismo asunto, carga la tabla anterior en «Continuar un caso» y se reutilizarán los mismos marcadores.

**El PDF no se reconstruye al desanonimizar.** Se consulta el informe restaurado junto al PDF original, que conserva la paginación y las referencias citadas por la IA.

## Limitaciones conocidas

- **La detección no es infalible.** Se basa en expresiones regulares y contexto, no en un modelo de IA. Nombres sin contexto, empresas, firmas, caras, matrículas en imágenes y otros datos no detectados deben añadirse en «Términos propios» o cubrirse manualmente.
- **PDF escaneados:** no se incorpora OCR en esta versión. Se pueden cargar y ocultar zonas manualmente, pero no se detecta automáticamente el texto de una imagen.
- **Texto PDF no seleccionable o convertido en trazados:** no puede analizarse automáticamente. Si se ve información personal en la página, cúbrela manualmente.
- **Texto PDF dividido entre fragmentos:** se reconstruye con las posiciones de los fragmentos y se insertan espacios o saltos de línea aproximados. La maquetación de PDFs complejos puede requerir revisión manual.
- **Capa de texto PDF:** utiliza Helvetica con codificación Windows-1252 para cubrir el español y signos habituales (€, « », comillas tipográficas y guiones). Si el documento contiene caracteres fuera de esa codificación, la generación se detiene para evitar una pérdida silenciosa de texto.
- **PDF rasterizado:** el texto deja de ser seleccionable visualmente como texto original; la capa invisible permite extraerlo. La calidad y el tamaño dependen de la resolución elegida.
- **PDF con firmas digitales:** la reconstrucción elimina las firmas digitales y los elementos interactivos del original. No utilices el PDF anonimizado como documento firmado.
- **Revisión obligatoria:** el usuario debe comprobar que no queda información visible en ninguna página, incluidas cabeceras, pies, sellos, anotaciones renderizadas, imágenes y páginas que no tengan texto seleccionable.
- **Word:** las cabeceras y pies se anonimizan en el Word descargado, pero no aparecen en la vista previa de texto.
- **Mayúsculas y minúsculas:** el mismo dato puede compartir marcador y restaurarse con una forma normalizada.
- **Seudonimización, no anonimización:** mientras exista la tabla de equivalencias, los datos siguen siendo personales según el RGPD y deben custodiarse como tales.

## Pruebas recomendadas antes de usarlo con documentos reales

Usa primero los ficheros de `ejemplos/` (todos los datos son inventados):

1. `01_demanda.pdf`: nombres, DNI, teléfonos, email, IBAN, NIG, dirección, número de colegiado y procedimiento.
2. `02_contrato_arrendamiento.pdf`: nombre en mayúsculas/minúsculas, DNI/NIE, teléfonos, dirección, fecha y matrícula.
3. `03_burofax.pdf`: añade `Construcciones Ejemplo S.L.` a «Términos propios» y comprueba el procedimiento.
4. `04_escaneado_sin_texto.pdf`: comprueba que carga como PDF escaneado y permite ocultar una zona manualmente.
5. Comprueba que el PDF de salida tiene las mismas páginas y dimensiones; que `pdftotext` devuelve los marcadores y no los datos ocultados; y que `pdfinfo` no muestra título, autor ni metadatos del original.
6. Abre el resultado en Chrome, Edge y Acrobat Reader.
7. Comprueba que el Word, texto, tabla de equivalencias y «Continuar un caso» siguen funcionando.

No publiques la actualización ni uses documentos reales hasta completar tus propias pruebas.

## Estructura

```text
xln-anonimizador/
├── Anonimizador.html
├── README.md
├── LEEME.txt
├── CHANGELOG.md
├── VERSION
├── ejemplos/
│   ├── 01_demanda.docx / .pdf
│   ├── 02_contrato_arrendamiento.docx / .pdf
│   ├── 03_burofax.docx / .pdf
│   └── 04_escaneado_sin_texto.pdf
└── lib/
    ├── mammoth.browser.min.js
    ├── jszip.min.js
    ├── pdf.min.js
    └── pdf.worker.min.js
```

## Librerías y licencias

- [pdf.js](https://github.com/mozilla/pdf.js), Mozilla: Apache-2.0 (`lib/LICENSE-pdfjs.txt`).
- [mammoth.js](https://github.com/mwilliamson/mammoth.js), Michael Williamson: BSD-2-Clause (`lib/LICENSE-mammoth.txt`).
- [JSZip](https://github.com/Stuk/jszip): MIT o GPLv3, a elegir (`lib/LICENSE-jszip.txt`).

La generación del PDF de salida se implementa en el propio `Anonimizador.html`, sin añadir una dependencia de generación PDF ni cargar código externo. Se conserva pdf.js para leer, posicionar y rasterizar el PDF.

## Desarrollo

El código editable está en `Anonimizador.html`. La estructura sigue siendo una aplicación HTML local con scripts clásicos, para que funcione desde `file://`.

Para regenerar los bundles locales existentes de pdf.js, Mammoth y JSZip:

```bash
npm install pdfjs-dist mammoth jszip esbuild
echo 'import { WorkerMessageHandler } from "pdfjs-dist/build/pdf.worker.mjs"; globalThis.pdfjsWorker = { WorkerMessageHandler };' > worker-entry.js
npx esbuild node_modules/pdfjs-dist/build/pdf.mjs --bundle --minify --format=iife --global-name=pdfjsLib --outfile=lib/pdf.min.js
npx esbuild worker-entry.js --bundle --minify --format=iife --outfile=lib/pdf.worker.min.js
cp node_modules/mammoth/mammoth.browser.min.js node_modules/jszip/dist/jszip.min.js lib/
```

## Autoría

- **Xosé Brais Noya García** ([@xoseng](https://github.com/xoseng))
- **Claude** (Anthropic), coautor
- **ChatGPT** (OpenAI), implementación de la funcionalidad PDF de la versión 2.0.0
