# Modelo Latex para a SETIF - IFPR Campus Paranavaí

Modelo Latex a ser usado na Semana de Tecnologia da Informação (SETIF) do Instituto Federal do Paraná (IFPR) - Campus Paranavaí.

Este projeto é um trabalho derivado do modelo latex [SBC](https://www.overleaf.com/latex/templates/sbc-conferences-template-updated-sbc-template-dot-sty-v2017/pyhttxftxjqn).

## Compilando o código

```sh
pdflatex main
bibtex   main
pdflatex main
pdflatex main
```

## Removendo a estampa da SETIF para TCCs

Para os TCCs dos cursos da área de informática do IFPR Campus Paranavaí que utilizam o modelo SBC, basta **comentar** ou **remover** as seguintes linhas do arquivo `main.tex`:

```tex
\usepackage{setif}
```

```tex
\freefootnote{Inserir aqui as agências de fomento, se houver.}
```

**Opcional:** Você também pode remover os arquivos `logo-ifpr.png`, `logo-setif.png` e `setif.sty`.