![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/portada.jpg)  

Pruebas y notas sobre Latex, basadas en el libro **Latex con palabras Clave**

# 2025-06-09

Hoy me ha llegado el libro **Latex con palabras Clave**, que voy a utilizar para aprender y practicar con Látex  
Si bien hay muchos editores y entornos para latex, de momento voy a usar VSCODE. Primero a pelo, somo simple editor, y luego usando alguno de sus plugins

El libro lo he comprado en Amazon, en este enlace:  https://www.amazon.es/dp/8497177045?ref=ppx_yo2ov_dt_b_fed_asin_title

## Capítulo 1: Introducción a Latex

El primer ejemplo completo es el **ejemplo 1** (No es del libro, pero está basado en el ejemplo 5)

```latex
% Esto son comentarios en Latex
% ------ Primero viene el preámbulo

% Especificamos la clase de documento
\documentclass{article}

% Cuerpo del texto

\begin{document}

Latex es un editor de texto especializado

\end{document}
```

Para compilarlo y generar el **pdf**, escribimos este comando: `pdflatex Ej01-hello-world.tex`

```bash
obijuan@JANEL:~/Develop/Learn-latex/wiki/Libro-latex-con-palabras-clave/Ejemplos$ pdflatex Ej01-hello-world.tex 
This is pdfTeX, Version 3.141592653-2.6-1.40.25 (TeX Live 2023/Debian) (preloaded format=pdflatex)
 restricted \write18 enabled.
entering extended mode
(./Ej01-hello-world.tex
LaTeX2e <2023-11-01> patch level 1
L3 programming layer <2024-01-22>
(/usr/share/texlive/texmf-dist/tex/latex/base/article.cls
Document Class: article 2023/05/17 v1.4n Standard LaTeX document class
(/usr/share/texlive/texmf-dist/tex/latex/base/size10.clo))
(/usr/share/texlive/texmf-dist/tex/latex/l3backend/l3backend-pdftex.def)
No file Ej01-hello-world.aux.
[1{/var/lib/texmf/fonts/map/pdftex/updmap/pdftex.map}] (./Ej01-hello-world.aux)
 )</usr/share/texlive/texmf-dist/fonts/type1/public/amsfonts/cm/cmr10.pfb>
Output written on Ej01-hello-world.pdf (1 page, 14277 bytes).
Transcript written on Ej01-hello-world.log.
obijuan@JANEL:~/Develop/Learn-latex/wiki/Libro-latex-con-palabras-clave/Ejemplos$
```
Se generan 3 archivos nuevos:

* `Ej01-hello-world.aux`
* `Ej01-hello-world.log`
* `Ej01-hello-world.pdf`

Para visualizarlo ejecutamos: `evince Ej01-hello-world.pdf`

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej01-pdf.png)  

Con el script `clean.sh` eliminamos todos los archivos auxiliares

Con el comando `\textit{palabra}` se pone texto en cursiva (itálica). Con el comando `\LaTeX{}` se escribe Latex con letras especiales

* Ejemplo 5:

```latex
\documentclass{article}

\begin{document}

\LaTeX{} es un \textit{editor} de textos especializado

\end{document}
```

Este es el resultado (Se ha hecho zoom de la parte de interés)  

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej05-pdf.png)  

* Ejemplo 6: Más pruebas con las cursivas

```latex
\documentclass{article}

\begin{document}

Este uso de la cursiva \textit comandos es incorrecto porque toma como 
argumento la c inicial. En su lugar, debemos poner \textit{comandos}.

Este procedimiento es correcto si queremos escribir, por ejemplo, una \textit e en cursiva

\end{document}
```
Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej06-pdf.png)  

* Ejemplo 7: Modo texto

```latex
\documentclass{article}

\begin{document}

\LaTeX{} es un \textit{editor} de documentos que permite modificar, 
de forma muy flexible, todos los aspectos que conforman su formato

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej07-pdf.png)  

* Ejemplo 8: Ecuaciones

```latex
\documentclass{article}

\usepackage{amsfonts}

\begin{document}

La siguiene igualdad es cierta para todo $a,b\in \mathbb{R}$
\[
(a+b)^2=a^2+b^2+2ab.
\]

\end{document}
```

Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej08-pdf.png)  

# 2025-06-10

## Capítulo 1: Introducción a Latex

A partir de ahora este es el **documento base** que hay que utilizar para escribir en español

* Ejemplo 10

```latex
\documentclass{article}

% Codificiacion de las fuentes (fonts)
\usepackage[T1]{fontenc}

% Codificacion de los caracteres del texto: UTF8
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\begin{document}

Esto es una prueba áéíóíñ

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej10-pdf.png)  

* Ejemplo 12:

```latex
\documentclass{article}

\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\begin{document}

Hoy, \today, lo he comprendido: \LaTeX{} es un buen editor de textos.

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej12-pdf.png)  

## Capítulo 2: El modo texto

* Párrafo: Delimitado por líneas en blanco

* Ejemplo 13

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\begin{document}

Para                     \LaTeX es indiferente dejar uno o varios espacios  
en blanco entre dos palabras.




Incluso es lo mismo dejar uno o varas líneas en blanco (al menos uno)  
para separar puntos y aparte. \par Por último, esta es otra forma de empezar 
un párrafo

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej13-pdf.png)  

* Ejemplo 14

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\begin{document}

\LaTeX{} justifica el texto sin modi\-ficar el espacio entre palabras, 
aunque para ello tenga que cortarlas y dividirlas. Por ejemplo, la 
palabra esternocleidomastoideo.

Incluso puede que a veces divida la palabra de forma incorrecta: 
electrocardiograma.

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej14-pdf.png)  

* Ejemplo 16:

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\begin{document}

El 71.69% de los ciudadanos ha acudido a votar a las urnas en estas elecciones municipales

El 71.69\% de los ciudadanos ha acudido a votar a las urnas en estas 
elecciones municipales

\end{document}
```

* Resultado

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej16-pdf.png)   

* Ejemplo 19:

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\begin{document}

<<El profesor dijo: ``Qué gran `invento' es \LaTeX''>>

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej19-pdf.png)  

### Los guiones

* Ejemplo 21:

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\begin{document}

--- En este libro, en las páginas 55--63, puedes consultar qué es un 
documento científico-técnico --- me recomendó el profesor.

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej21-pdf.png)  


### Las separaciones y distancias

* Ejemplo 22:

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

% Para incluir el símbolo del cuadrado
\usepackage{amssymb}

\begin{document}

Una separación de 2ex: $\blacksquare$ \hspace{2ex} $\blacksquare$

Una separación de 1 cm: $\blacksquare$ \hspace{1cm} $\blacksquare$

Una separación de 5 picas: $\blacksquare$ \hspace{5pc} $\blacksquare$

Una separación de 10 picas: $\blacksquare$ \hspace{10pc} $\blacksquare$

La separación máxima: $\blacksquare$ \hfill $\blacksquare$

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej23-pdf.png)  

# 2025-06-14

## Capítulo 2: El modo texto

### El aspecto del texto

* Ejemplo 24

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\begin{document}
Como bien afirmó {\sffamily Galileo}, las matemáticas constituyen 
un lenguaje universal. {\ttfamily Podríamos decir que no sólo constituyen 
la {\rmfamily base de todo conocimiento}, sino también de cualquier tipo de
desarrollo científico y tecnológico}.

\end{document}
```

* Resultado: 

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej24-pdf.png)  

* Ejemplo 28:

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\hyphenation{ma-te-má-ti-cos}

\begin{document}

Como bien afirmó \textit{Galileo}, las \textbf{matemáticas} constituyen un
\textsc{lenguaje universal}. \textsf{Podríamos decir que no sólo constituyen
la \textit{base de todo conocimiento}, sino también de \textbf{cualquier tipo}
de desarrollo científico y tecnológico}. \texttt{De hecho, ciencias como la
\textit{filosofía} o la \textbf{psicología} se valen de 
\textsc{modelos ma\-temáticos} para la resolución de sus problemas} 

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej28-pdf.png)  

* Ejemplo 31: Subrayado y tachado

Para **subrayar** y **tachar** hay que usar el paquete **soul**

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

% Paquete para el surayado y tachado
\usepackage{soul}


\begin{document}

 Como bien afirmó Galileo, las matemáticas constituyen un lenguaje universal.
 Podríamos decir que no sólo constituyen \underline{la base de todo
 conocimiento}, sino también de cualquier tipo de desarrollo científico y
 tecnológico.
 \textst{Sin embargo} De hecho, ciencias como la filosofía o la 
 psicología se valen de modelos matemáticos para la resolución de sus
problemas.

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej31-pdf.png)  

* Ejemplo 32:

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}


\begin{document}

{\Large
\begin{center}
  \textbf{La divulgación de las matemáticas}
\end{center}}

\begin{flushright}
\textit{Las matemáticas son el lenguaje \\
con el que Dios ha escrito el universo.\\
Galileo}
\end{flushright}

La divulgación de las matemáticas constituye una vía por la que la población
de {\small \textit{todos los niveles}} e intereses puede conocer los
conceptos e información que han cambiado la vida de nuestra civilización.

\begin{flushright}
    {\footnotesize Grupo de divulgación DIMATES}
\end{flushright}

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej32-pdf.png)  

* Ejemplo 33:

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}


\begin{document}

Si {\Huge Huge} no es suficiente, usamos 
{\fontsize{60}{70}\selectfont fontsize} 
para escribir con un mayor tamaño.

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej33-pdf.png)  

* Ejemplo 34: Colores

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\usepackage[usenames, dvipsnames]{xcolor}

\begin{document}

La \textcolor{Turquoise}{divulgación de las matemáticas} constituye una vía
por la que la población de 
\fcolorbox{black}{Dandelion}{todos los niveles e intereses} puede conocer
los conceptos e información que han cambiado la vida de nuestra civilización.
{\color{Red} La divulgación de la ciencia, igual que en su enseñanza,
corresponde a los \colorbox{Gray}{\textcolor{White}{científicos}}.}

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej34-pdf.png)  

# 2025-06-15

## Capítulo 2: El modo texto

### El aspecto del texto

* Ejemplo 36: Sangrado, interlineado y distancia entre párrafos

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

% Establecer el indentado de la primera línea
% de cada párrafo
\parindent=2cm

% Establecer la separación entre párrafos
\parskip=3em

% Establecer la separación entre líneas
\renewcommand{\baselinestretch}{1.5}

\begin{document}

El campus de la Universidad de Alicante, con una extensión de alrededor 
de un millón de metros cuadrados, reúne una serie de características que 
hacen de él uno de los mejores de Europa.

La sensación de espacio salpicado de zonas verdes ajardinadas inunda  
al visitante ofreciendo una perspectiva abierta acorde a la actividad 
docente e investigadora realizada en el interior de los edificios que 
lo conforman

\end{document}
```

* Este es el resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej36-pdf.png)  

* Ejemplo 38: Alineación del texto

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\begin{document}

% -- Párrafo centrado
\begin{center}
    La divulgación de las matemáticas
\end{center}

% -- Párrafo justificado a la derecha
\begin{flushright}
    \textit{Las matemáticas son el lenguaje \\
    con el que Dios ha escrito el universo. \\
    Galileo}
\end{flushright}

% -- Párrafo justificado a la izquierda
\begin{flushleft}
    La divulgación de las matemáticas constituye una vía por la que
la población de todos los niveles e intereses puede conocer los 
conceptos e información que han cambiado la vida de nuestra 
civilización
\end{flushleft}

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej38-pdf.png)  

* Ejemplo 39: Listas no numeradas

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\begin{document}

Los comandos son instrucciones de \LaTeX{} que sirven, por ejemplo, para
\begin{itemize} 
\item destacar en cursiva (o negrita) una secuencia de caracteres.
\item insertar distancias verticales (u horizontales).
\item incluir imágenes.
\end{itemize}

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej39-pdf.png)  

* Ejemplo 41: Cambiando los símbolos de las listas

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\usepackage{amssymb}

\begin{document}

Los comandos son instrucciones de \LaTeX{} que sirven, por ejemplo, para
\begin{itemize} 
\item[$\checkmark$] destacar en cursiva (o negrita) una secuencia de caracteres.
\item[$\blacksquare$] insertar distancias verticales (u horizontales).
\item[$\vartriangleright$] incluir imágenes.
\end{itemize}

\end{document}
```
* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej41-pdf.png)  

* Ejemplo 45: Listas enumeradas

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\usepackage{amssymb}

\begin{document}

Los comandos son instrucciones de \LaTeX{} que sirven, por ejemplo, para
\begin{enumerate} 
\item destacar en cursiva (o negrita) una secuencia de caracteres.
\item insertar distancias verticales (u horizontales).
\item incluir imágenes.
\end{enumerate}

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej45-pdf.png)  

* Ejemplo 49: Tablas

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}


\begin{document}

% -- Tabla
\begin{tabular}{lcr}
  %-- lcr: alineacion de cada columna
  %--  l: left, c: center, r: right
  Ciudad    & Comarca            & Gentilicio  \\
  Alicante  & Campo de Alicante  & Alicantinos \\
  Castellón & Plana Alta         & Castellonenses \\
  Valencia  & Ciudad de Valencia & Valencianos
\end{tabular}

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej49-pdf.png)  

* Ejemplo 50: Tabla con líneas

```latex
\documentclass{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}


\begin{document}

% -- Tabla
\begin{tabular}{|l||c|r|}
  %-- lcr: alineacion de cada columna
  %--  l: left, c: center, r: right
  \hline
  Ciudad    & Comarca            & Gentilicio  \\ \hline\hline
  Alicante  & Campo de Alicante  & Alicantinos \\ \hline
  Castellón & Plana Alta         & Castellonenses \\ \hline
  Valencia  & Ciudad de Valencia & Valencianos \\
  \hline
\end{tabular}

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej50-pdf.png)  

* Ejemplo 55: Tablas con colores

```latex
\documentclass[x11names,table]{article}

% Preámbulo estándard
\usepackage[T1]{fontenc}
\usepackage[utf8]{inputenc}
\usepackage[spanish]{babel}

\usepackage[usenames, dvipsnames]{xcolor}

\begin{document}

% -------- Tabla

%-- Color de las filas
%--    Comienzo-Color filas pares-Color filas impares
\rowcolors{1}{blue!2}{green!20}
\begin{tabular}{ccc}
  %-- lcr: alineacion de cada columna
  %--  l: left, c: center, r: right
  %\hline
  %-- Color de la primera fila
  \rowcolor{red!17} {\bf Item 1} & {\bf Item 2} & {\bf Item 3} \\ \hline
  Elemento 11 & Elemento 12 & Elemento 13 \\ \hline
  Elemento 21 & Elemento 22 & Elemento 23 \\ \hline
  Elemento 31 & Elemento 32 & Elemento 33 \\ \hline
  Elemento 41 & Elemento 42 & Elemento 43 \\ \hline
  Elemento 51 &\cellcolor{black!15} Elemento 52 & Elemento 53 \\ \hline
\end{tabular}

\end{document}
```

* Resultado:

![](https://github.com/Obijuan/Learn-latex/blob/main/wiki/Libro-latex-con-palabras-clave/Images/Ej55-pdf.png)  


🚧 (DEBUG) 🚧  


