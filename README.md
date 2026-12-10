# xln-anonimizador

Herramienta **100 % local** para anonimizar documentos antes de enviarlos a una IA y desanonimizar después la respuesta. Pensada para textos jurídicos en español, en Word y PDF.

Se abre con doble clic en Chrome. No necesita instalación, servidor ni conexión a internet.

## Privacidad

- Todo el procesamiento ocurre en el navegador, en el propio equipo.
- La página declara una Content Security Policy con `connect-src 'none'`, de modo que Chrome **bloquea cualquier conexión de red** desde ella. Está verificado: `fetch` e imágenes externas quedan bloqueados.
- Las librerías van incluidas en `lib/`; no se carga nada de CDN.
- La tabla de equivalencias (datos reales ↔ marcadores) solo se guarda donde decida el usuario. El `.gitignore` impide subir por error tablas o documentos de trabajo.

## Funcionamiento

**Anonimizar.** Se carga un `.docx`, un `.pdf` o un `.txt`, o se pega texto. Se eligen los tipos de dato que hay que ocultar y se revisa lo detectado. Cada dato se sustituye por un marcador (`[PERSONA_1]`, `[DNI_1]`…), y el mismo dato recibe siempre el mismo marcador. El resultado puede copiarse como texto o, si el original es Word, **descargarse como Word anonimizado con el formato intacto**: negritas, tablas, cabeceras y pies.

**Desanonimizar.** Se carga la tabla de equivalencias y se pega la respuesta de la IA, o se arrastra un Word con marcadores. Los marcadores se sustituyen por los datos reales; en el caso del Word, conservando su formato.

**Continuar un caso.** Al cargar la tabla de un documento anterior se reutilizan sus marcadores, de modo que la misma persona es `[PERSONA_1]` en todos los escritos.

### Tipos de dato

| Activos por defecto | Desactivados por defecto |
|---|---|
| Emails, IBAN, NIG, DNI/NIE/CIF, teléfonos, nº de colegiado, direcciones, códigos postales, nombres de personas | Nº de procedimiento/autos, matrículas, fechas |

Los nombres se detectan tras un tratamiento («D.», «Dña.», «Sr.», «Doña»…) o antes de «mayor de edad», «con DNI», «vecino de»…, y luego se ocultan en todo el documento. Además hay una lista de **términos propios** que se ocultan siempre, sin distinguir mayúsculas ni tildes.

## Limitaciones

- **La detección no es infalible.** Funciona con patrones, no con IA. Los nombres sin tratamiento ni contexto, los apellidos sueltos y los nombres de empresas no se detectan solos: hay que añadirlos en «Términos propios». **Hay que revisar siempre el resultado antes de enviarlo.**
- **El formato solo se conserva en Word (.docx).** Con un PDF se trabaja únicamente con el texto. Editar un PDF por dentro rompe la maquetación, así que lo recomendable es trabajar con el Word original y exportar a PDF al final.
- **Los PDF escaneados no se pueden leer**, porque no contienen texto, y no hay OCR.
- **Cabeceras y pies de Word** se anonimizan en el Word descargado, pero no aparecen en la vista previa de texto. Si contienen datos nuevos, la app avisa de que hay que volver a guardar la tabla.
- **Mayúsculas y minúsculas.** Si un mismo dato aparece como «CARMEN VÁZQUEZ» y como «Carmen Vázquez», comparte marcador y al restaurar se escribe siempre en su forma normal.
- **El formato que añada la IA** depende de ella. Si devuelve texto plano, el informe restaurado se pega en Word a mano.
- **Seudonimización, no anonimización.** Mientras exista la tabla de equivalencias, los datos siguen siendo datos personales según el RGPD, y hay que custodiarla como tal.
- **Probado en Chrome**, en Windows y Linux. Edge, al estar basado en Chromium, debería funcionar igual. Firefox no se ha probado.

## Estructura

```
xln-anonimizador/
├── Anonimizador.html   # Toda la aplicación: configuración, interfaz y lógica
├── LEEME.txt           # Instrucciones para el usuario final
├── README.md
├── ejemplos/           # Documentos de prueba con datos inventados (Word, PDF y PDF escaneado)
└── lib/                # Librerías de terceros (no se modifican)
    ├── mammoth.browser.min.js   # Lectura de .docx (mammoth 1.13.1, BSD-2-Clause)
    ├── jszip.min.js             # Escritura de .docx (JSZip 3.10.2, MIT)
    ├── pdf.min.js               # Lectura de .pdf (pdf.js 6.5.438, Apache-2.0)
    └── pdf.worker.min.js        # Motor de pdf.js, ejecutado en el hilo principal
```

## Modificarlo

Todo lo editable está en `Anonimizador.html`. Para añadir un tipo de dato, basta con copiar un bloque de la lista `TIPOS_DE_DATO` y cambiar su nombre, marcador y expresión regular. Si la expresión tiene un grupo con nombre `(?<v>…)`, solo se oculta esa parte; por ejemplo, el número y no la palabra «colegiado».

El fichero se mantiene pequeño a propósito, para poder pasárselo entero a una IA y pedirle cambios.

### Cómo se conserva el formato de Word

Un `.docx` es un zip con XML. Word parte el texto en trozos (`<w:t>`) con formato propio, y un mismo dato puede quedar repartido entre varios. La app trabaja párrafo a párrafo: une el texto, detecta los datos sobre el párrafo completo y reparte el cambio entre los trozos sin tocar el formato. Procesa el cuerpo, las cabeceras, los pies, las notas al pie y las notas finales.

### Por qué pdf.js va empaquetado

Las versiones actuales de pdf.js solo se distribuyen como módulos ES, y Chrome no carga módulos desde `file://`. Por eso se empaquetaron con esbuild como scripts clásicos, y el worker se expone en `globalThis.pdfjsWorker` para que pdf.js funcione sin Web Worker. Para regenerarlos:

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

## Licencias de terceros

- [pdf.js](https://github.com/mozilla/pdf.js), de Mozilla: Apache-2.0 (`lib/LICENSE-pdfjs.txt`)
- [mammoth.js](https://github.com/mwilliamson/mammoth.js), de Michael Williamson: BSD-2-Clause (`lib/LICENSE-mammoth.txt`)
- [JSZip](https://github.com/Stuk/jszip): MIT o GPLv3, a elegir (`lib/LICENSE-jszip.txt`)
