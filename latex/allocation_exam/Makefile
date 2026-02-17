PDF=main.pdf

.PHONY: all clean

all:
\tlatexmk -pdf -interaction=nonstopmode -halt-on-error main.tex

clean:
\tlatexmk -C || true
\trm -f *.aux *.log *.out *.toc *.fls *.fdb_latexmk *.synctex.gz *.pdf

