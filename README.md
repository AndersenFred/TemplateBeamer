# Beamer FAU 2021

A LaTeX beamer emulation of the FAU 2021 ppt templates (https://www.intern.fau.de/kommunikation-marketing-und-corporate-identity/vorlagen/praesentationsvorlagen-powerpoint/)

![](./Preview.png)

If the FAUSans Office font is installed on the computer (availble from https://www.intern.fau.de/kommunikation-marketing-und-corporate-identity/corporate-identity/fau-schrift/ ) this font will be used if the document is compiled with xelatex or lualatex.

### Example:

```latex
\documentclass[
  aspectratio=169
]{beamer}

\usetheme[
  %project=ecap,
  project=hess,
  %project=cta,
  %project=km3net,
  %project=antares,
]{ECAP2021}

\title{Title}
\author{Author}
\date{\today}
\institute{Institute}

%% Adding additional project logos
%\addtobeamertemplate{logo right}{%
%  \includegraphics[height=1cm,valign=m]{example-image}%
%  \qquad%
%}{}
%\addtobeamertemplate{logo title right}{%
%  \includegraphics[height=0.93cm]{example-image}%
%  \quad%
%}{}

\begin{document}

\maketitle

\begin{frame}
  \frametitle{Text slide}
  Text
\end{frame}	
	
\end{document}
```

(A more detailed example can be found at [ECAP2021.tex](./ECAP2021.tex))
