# Changelog

Registro de cambios de la **plantilla de trabajo de grado — Normas ICONTEC / UIS**
mantenida por el Semillero PredictPath (Grupo BIVL²ab, Universidad Industrial de Santander).

Este documento existe para dejar explícito **qué se heredó** de la entrega original y
**qué constituye contribución del semillero**. Toda modificación posterior debe quedar
registrada aquí antes de integrarse.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el versionado sigue [Versionado Semántico](https://semver.org/lang/es/).

---

## [Sin publicar]

### Por hacer
- Añadir plantilla de anexos con numeración alfabética (Anexo A, B, C).
- Documentar el procedimiento de radicación en la biblioteca de la UIS.
- Revisar compatibilidad con editores LaTeX de escritorio (TexMaker, etc)
---

## [1.0.0] — 2026-08-06

Primera versión reutilizable. La entrega original era un **manuscrito**: un documento
funcional pero acoplado a un trabajo de grado concreto. Esta versión lo convierte en una
**plantilla**: un punto de partida genérico para cualquier estudiante del semillero, además se verifico su implementación con TeX Live 2026(Overleaf).

### Añadido

**Separación de configuración en tres capas**
- `config/estructura.tex` — clase, paquetes base, geometría, formato de títulos y
  bibliografía. Marcado explícitamente como archivo que el estudiante no debe editar.
- `config/preambulo.tex` — paquetes opcionales y ajustes cosméticos, con comentarios que
  indican dónde sí es seguro modificar.
- `config/metadatos.tex` — punto único de edición para título, autores, director,
  facultad, escuela, ciudad y año. Antes estos datos estaban dispersos en el preámbulo.

**Documentación embebida**
- Comentarios de encabezado en cada archivo `.tex` explicando su función y su orden de
  edición.
- Texto guía dentro de cada capítulo: qué se espera en cada sección, extensión sugerida
  en páginas y errores frecuentes (por ejemplo, verbos no evaluables en los objetivos
  específicos, o presentar resultados nuevos en las conclusiones).
- `README.md` con instrucciones de compilación (pdfLaTeX + Biber) y lista de
  dependencias verificadas.

**Comandos y entornos de apoyo**
- `\figura{ruta}{título}{ancho}{fuente}` para insertar figuras con caption, label y
  fuente en un solo llamado.
- Entorno `monoalgorithm` para pseudocódigo en tipografía monoespaciada.
- Tipos de columna `C` (ancho fijo, centrada) y `Z` (ancho automático en `tabularx`).
- Ejemplos listos para copiar de tabla con `booktabs`, figura, ecuación numerada y cita
  con `\parencite{}`.

**Cumplimiento de norma no cubierto en la entrega original**
- Cuarto nivel de titulación (`\subsubsubsection`, numeración 1.2.3.1) con su entrada
  correspondiente en el índice.
- Cornisa con `fancyhdr`: título corto en el margen izquierdo y número de página a la
  derecha, aplicada de forma uniforme a todos los estilos de página.
- Sangría francesa en la bibliografía.
- Capítulo independiente de Resumen / Abstract con las notas al pie exigidas por la
  norma.

### Cambiado

**Estructura de directorios**

Se pasó de la jerarquía anidada de la entrega original a una estructura plana en la raíz:

```
Antes                              Ahora
─────                              ─────
completo.tex                       main.tex
Anexos/LATEX/source/               config/
Anexos/LATEX/chapters/             capitulos/
Anexos/LATEX/source/bib/           bibliografia/
(imágenes dispersas)               figuras/
```

- `main.tex` quedó reducido a un archivo de ensamblaje: solo `\input` y el orden de los
  capítulos. Todo el preámbulo se movió a `config/`.
- `\graphicspath{{figuras/}}` permite referenciar imágenes por nombre, sin rutas
  relativas largas.

**Capítulos**
- Renombrados con prefijo numérico (`00_dedicatoria` … `09_conclusiones`) para que el
  orden de lectura sea evidente en el explorador de archivos.
- El contenido específico del trabajo original se reemplazó por texto guía neutro.

**Bibliografía**
- Configuración de `biblatex` consolidada en un solo punto, con `backend=biber`,
  `bibstyle=icontec-imer` y `citestyle=authoryear`.
- El archivo de referencias de ejemplo se reemplazó por `bibliografia/referencias.bib`
  con entradas modelo de los tipos más usados.

**Formato de cuerpo**
- Sangría de primera línea fijada en 1.27 cm y `\parskip` en cero.
- Interlineado 1.5 en el cuerpo, 1.0 en preliminares.
- Márgenes de 2.54 cm en papel carta (216 × 279 mm).

### Eliminado
- Archivos residuales de compilación (`.aux`, `.bbl`, `.log`, `.out`, `.toc`) que venían
  incluidos en la entrega original.
- Paquetes cargados sin uso en el documento.
- Conflicto entre `subfig` y `subcaption`: se conservó únicamente `subcaption`.

### Corregido
- Doble carga de `biblatex`, que provocaba advertencias de opciones en conflicto.
- `\headheight` insuficiente para la cornisa (advertencia de `fancyhdr`).

---

## [0.1.0] — Entrega original

Punto de partida. Manuscrito de trabajo de grado sobre predicción conforme,
estructurado sobre la clase `icontecUIS`.

**Componentes heredados y no modificados en su lógica interna:**
- `icontecUIS.cls` y `icontecUIS.sty` — clase de documento conforme a normas
  ICONTEC/UIS, autoría de **Imer A. Robles Rodríguez** (UIS, 2018).
- `icontec-imer.bbx` — estilo bibliográfico ICONTEC para `biblatex`.

Estos archivos se conservan tal cual; el aporte del semillero está en la organización,
la documentación y las extensiones de formato descritas arriba.

---

## Cómo mantener este archivo

1. Toda contribución nueva se registra bajo `[Sin publicar]` en el momento de hacerla,
   no al final del semestre.
2. Al liberar una versión, se mueve el bloque a una sección con número y fecha
   (`AAAA-MM-DD`).
3. Categorías: `Añadido`, `Cambiado`, `Obsoleto`, `Eliminado`, `Corregido`, `Seguridad`.
4. Criterio de versión:
   - **MAYOR** — el estudiante debe modificar sus archivos para migrar.
   - **MENOR** — funcionalidad nueva compatible con documentos existentes.
   - **PARCHE** — corrección que no altera el uso.
5. Cada entrada describe **qué cambió y por qué importa** para quien usa la plantilla,
   no el detalle de implementación.
