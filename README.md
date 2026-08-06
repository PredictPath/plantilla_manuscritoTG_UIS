# Plantilla de Trabajo de Grado — Normas ICONTEC / UIS

Plantilla en LaTeX lista para escribir un trabajo de grado. Trae la portada,
los índices, el resumen/abstract con el formato de la biblioteca, la
bibliografía con sangría francesa y un esqueleto de capítulos con indicaciones
sobre qué escribir en cada uno.

Está basada en la clase `icontecUIS` de Imer A. Robles Rodríguez (UIS, 2018).

---

## 1. Empezar en 5 minutos

### Opción A — Overleaf (recomendado si no quieres instalar nada)

1. Comprime esta carpeta en un `.zip`.
2. En Overleaf: **New Project → Upload Project** y sube el `.zip`.
3. Abre el menú (☰, arriba a la izquierda) y verifica:
   - **Compiler:** `pdfLaTeX`
   - **Main document:** `main.tex`  ← si aquí aparece otro archivo, cámbialo.
4. Presiona *Recompile*. Overleaf ejecuta Biber automáticamente.

### Opción B — Local (TeX Live o MiKTeX completos)

```bash
latexmk -pdf main.tex
```

O manualmente, si prefieres:

```bash
pdflatex main
biber main
pdflatex main
pdflatex main
```

Se necesitan **cuatro pasadas** (o `latexmk`) para que los índices, las
referencias cruzadas y la bibliografía queden bien resueltos. Si ves
`??` en lugar de un número de figura, es que falta una pasada.

---

## 2. Estructura de archivos

```
main.tex                    ← documento principal: aquí se ordenan los capítulos
README.md

icontecUIS.cls              ← clase ICONTEC (no tocar)
icontecUIS.sty
icontec-imer.bbx            ← estilo bibliográfico ICONTEC (no tocar)

config/
  metadatos.tex             ← 👉 EMPIEZA AQUÍ: título, autores, director
  estructura.tex            ← configuración base; rara vez hay que editarla
  preambulo.tex             ← paquetes extra y estilo; edítalo con confianza

capitulos/
  00_dedicatoria.tex
  01_agradecimientos.tex
  02_resumen_abstract.tex
  03_introduccion.tex
  04_problema.tex
  05_objetivos.tex
  06_marco_referencial.tex
  07_metodologia.tex
  08_resultados.tex
  09_conclusiones.tex
  10_apendices.tex

bibliografia/
  referencias.bib           ← tus referencias

figuras/
  ejemplo.png               ← reemplázala por tus imágenes
```

---

## 3. Orden de trabajo sugerido

1. **`config/metadatos.tex`** — pon tu título, autores, director e institución.
   Con solo esto ya tienes la portada correcta.
2. **`capitulos/`** — escribe. Cada archivo trae comentarios explicando qué va
   en cada sección y cuánto suele ocupar.
3. **`bibliografia/referencias.bib`** — agrega tus referencias.
4. **`figuras/`** — pon ahí tus imágenes. No hace falta escribir la ruta
   completa: `\includegraphics{mifoto.png}` funciona directamente.

Para agregar, quitar o reordenar capítulos, edita únicamente la lista de
`\input{...}` en `main.tex`.

---

## 4. Cosas que vas a necesitar

### Citar

```latex
\parencite{clave}          % (Autor, 2024)  ← la más común
\textcite{clave}           % Autor (2024)   ← cuando el autor es sujeto de la frase
\parencite[p.~45]{clave}   % (Autor, 2024, p. 45)
```

La `clave` es la primera palabra de cada entrada en `referencias.bib`.
No escribas las entradas a mano: expórtalas desde Zotero o Mendeley, o cópialas
desde Google Scholar (*Citar → BibTeX*).

### Figuras

La leyenda va **antes** de la imagen (así lo pide la norma):

```latex
\begin{figure}[H]
\caption[Título corto para el índice]{Título completo y descriptivo.}
\centering
\includegraphics[width=0.7\linewidth]{mifigura.png}
\label{fig:mifigura}
\end{figure}
```

Y se referencia en el texto con `Figura~\ref{fig:mifigura}`. El `~` evita que
la palabra "Figura" quede separada del número al final de un renglón.

### Tablas

Igual que las figuras: la leyenda va antes.

```latex
\begin{table}[H]
\caption[Título corto]{Título completo.}
\centering
\begin{tabular}{lcc}
\toprule
Encabezado & A & B \\
\midrule
Fila 1 & 0.85 & 0.72 \\
\bottomrule
\end{tabular}
\label{tab:mitabla}
\end{table}
```

### Niveles de título

`\section` → `\subsection` → `\subsubsection` → `\subsubsubsection`.
Se numeran hasta el cuarto nivel; en la tabla de contenido aparecen hasta el
tercero. Si necesitas un quinto nivel, casi siempre conviene reorganizar.

---

## 5. Problemas frecuentes

| Síntoma | Causa y solución |
|---|---|
| `Emergency stop ... no legal \end found` y arriba del log dice `**estructura.tex` (o cualquier archivo que no sea `main.tex`) | Overleaf está compilando el archivo equivocado. Menú ☰ → **Main document: `main.tex`**. |
| `Undefined control sequence \parencite` | Falta correr Biber, o el compilador está en BibTeX. Cambia a Biber. |
| Las citas salen como `(Autor, s.f.)` o vacías | La clave no existe en `referencias.bib`, o falta la pasada de Biber. |
| Aparece `??` en vez del número de figura | Faltan pasadas de compilación. Usa `latexmk -pdf main.tex`. |
| `Option clash for package biblatex` | Cargaste `biblatex` otra vez. Solo debe cargarse en `config/estructura.tex`. |
| Error al usar `\subfloat` | La plantilla usa `subcaption`, no `subfig`. Usa el entorno `subfigure`. |
| El encabezado se ve amontonado | Acorta `\TituloCorto` en `config/metadatos.tex`. |
| Compilación lenta en Overleaf | Normal con muchas imágenes. Guarda los PNG a resolución razonable (150–300 dpi). |

---

## 6. Antes de entregar

- [ ] Todos los `[corchetes]` y textos de ejemplo fueron reemplazados.
- [ ] Cada figura y tabla se menciona en el texto antes de aparecer.
- [ ] Cada objetivo específico tiene su correspondiente sección de metodología
      y su conclusión.
- [ ] Resumen y Abstract dicen exactamente lo mismo, con las mismas cifras.
- [ ] No quedan referencias sin citar ni citas sin referencia.
- [ ] Los datos del director en la portada y en la nota al pie del resumen
      coinciden.
- [ ] Revisaste el formato exigido por la biblioteca UIS del año en curso;
      las normas se actualizan y esta plantilla puede quedar desfasada.

---

## Créditos

Clase `icontecUIS` y estilo bibliográfico `icontec-imer`: Imer A. Robles
Rodríguez (Universidad Industrial de Santander, 2018), de uso, distribución y
modificación libres.
