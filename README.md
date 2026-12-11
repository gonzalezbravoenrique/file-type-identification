# Identificación de archivos sin extensión

Dos archivos empiezan por `50 4B 03 04`. Uno es un documento de Word y el otro, una presentación de PowerPoint. Esta práctica de triaje estático enseña a pasar de esos cuatro bytes a una identificación que cualquiera puede comprobar.

<picture>
  <source media="(max-width: 640px)" srcset="docs/img/lectura-de-cabecera-movil.svg">
  <img src="docs/img/lectura-de-cabecera.svg" alt="Dos muestras empiezan por 50 4B 03 04. La parte principal word/document.xml corresponde a Word y ppt/presentation.xml a PowerPoint." width="880">
</picture>

## Repite la prueba

Desde la raíz del repositorio, con `file`, `xxd` y `unzip` instalados, examina las cuatro muestras de ejemplo sin abrirlas en sus aplicaciones.

```bash
LC_ALL=C file -- ejemplos/muestra-0[1-4]
LC_ALL=C file --mime-type -- ejemplos/muestra-0[1-4]
xxd -p -l 4 ejemplos/muestra-01
xxd -p -l 4 ejemplos/muestra-02
unzip -Z1 ejemplos/muestra-01 | grep -Fx 'word/document.xml'
unzip -Z1 ejemplos/muestra-02 | grep -Fx 'ppt/presentation.xml'
```

| Muestra incluida | Resultado | Evidencia que puedes comprobar |
|---|---|---|
| [muestra-01](ejemplos/muestra-01) | Documento Word (DOCX) | Cabecera `50 4B 03 04` y parte principal `word/document.xml` |
| [muestra-02](ejemplos/muestra-02) | Presentación PowerPoint (PPTX) | La misma cabecera y parte principal `ppt/presentation.xml` |
| [muestra-03](ejemplos/muestra-03) | PDF 1.4 de una página | Empieza por `%PDF` y `file` devuelve el tipo MIME `application/pdf` |
| [muestra-04](ejemplos/muestra-04) | Texto UTF-8 | Tipo MIME `text/plain` y dos finales de línea CRLF (`0D 0A`) |

**Por qué mirar dentro del ZIP.** En macOS, `file 5.41` leyó los dos documentos por entrada estándar y devolvió `Microsoft OOXML` para ambos, con el tipo MIME `application/octet-stream`. Puedes comparar el resultado con `file -b - < ejemplos/muestra-01`. La versión de `file`, su base de firmas y la forma de lectura pueden cambiar la etiqueta. En estos dos paquetes se verificaron también la relación con la parte principal y su tipo de contenido.

## Resultados de la práctica original en Kali

Estos seis resultados proceden de la transcripción del ejercicio. Los archivos de esta tabla no están incluidos en el repositorio. Las cuatro muestras de arriba se crearon para repetir el método.

| Archivo original | Lectura registrada por `file` |
|---|---|
| `muestra1unknown` | Microsoft PowerPoint 2007+ |
| `muestra2unknown` | Texto ISO-8859 con finales de línea CRLF |
| `muestra3unknown` | Ejecutable gráfico PE32 de Windows, Intel i386, 4 secciones |
| `muestra4unknown` | Microsoft Word 2007+ |
| `muestra5unknown` | PDF 1.5 de 4 páginas |
| `Backdoor.Win32.Netbus.Keyhook` | DLL PE32 de Windows, Intel i386, 7 secciones |

La última fila identifica una DLL. Atribuirle la familia que sugiere el nombre requiere evidencias adicionales.

<details>
<summary>Más comprobaciones desde la terminal</summary>

```bash
# Consultar la codificación y ver los finales de línea del texto
file --mime-encoding -- ejemplos/muestra-04
xxd -g 1 ejemplos/muestra-04

# Clasificar los archivos del directorio y sus subdirectorios
find ./ejemplos -type f -name 'muestra-*' -exec file -- {} +
```

Para comparar la identidad exacta de dos archivos, consulta la [práctica de hashing](https://github.com/gonzalezbravoenrique/file-hashing).

</details>

[Manual de file](https://manpages.debian.org/unstable/file/file.1.en.html) · [Estructura de un documento Word](https://learn.microsoft.com/en-us/office/open-xml/word/structure-of-a-wordprocessingml-document) · [Estructura de una presentación PowerPoint](https://learn.microsoft.com/en-us/office/open-xml/presentation/structure-of-a-presentationml-document)
