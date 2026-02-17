# Allocation d'actifs et arbitrage multi-asset — Poly de révision (LaTeX)

Ce dossier contient un document LaTeX `main.tex` structuré en **deux parties** :

- **Partie 1 — Compréhension conceptuelle** : explications progressives (intuition → maths → importance en allocation).
- **Partie 2 — Préparation mathématique à l’examen** : recettes de résolution (Merton/HJB/FOC/vérification, multi-actifs) + fiche formule + templates.

## Compiler

Si `latexmk` est disponible :

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error main.tex
```

Sinon (outil TeX standard) :

```bash
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

Le PDF généré s'appelle `main.pdf`.

