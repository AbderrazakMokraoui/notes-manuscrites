# notes-manuscrites

Un skill pour Claude qui prend un aide-mémoire ou des notes en PDF tapés à l'ordinateur et les refait comme s'ils avaient été écrits à la main sur une tablette, puis imprimés. Le texte n'est pas recopié par-dessus la mise en page d'origine, il est redistribué en colonnes manuscrites, et la taille de l'écriture est ajustée automatiquement pour remplir exactement le nombre de pages voulu.

Le contenu ne change jamais. Chaque mot, chaque chiffre et chaque cellule de tableau est conservé, et un script de vérification compare le résultat au PDF source avant le rendu.

## Ce que fait le skill

Le rendu reprend les habitudes d'une vraie page prise à la main sur tablette. Le titre est en rouge, les sections en vert avec un soulignement tremblé et parfois un coup de surligneur jaune, les sous-titres en bleu, le texte en noir et les mots en gras du document source en orange. Les tableaux et les encadrés sont tracés à main levée, sans aucun fond de couleur.

Pour que ça ait l'air vrai, le moteur ajoute de petites imperfections humaines. Les lettres penchent un peu et varient en taille, les lignes montent légèrement vers la droite, les mots se serrent en fin de ligne, quelques petits mots oubliés sont rajoutés au-dessus de la ligne avec un ^, et quelques mots mal commencés sont barrés puis réécrits.

La page est en A4 avec trois colonnes et une bande blanche de 20 mm en bas pour les imprimantes qui coupent le bas de la feuille.

## Contenu du dépôt

Le dossier `notes-manuscrites` contient le fichier `SKILL.md`, qui décrit toute la démarche et inclut les trois scripts Python utilisés par Claude.

- `handnotes.py` génère le PDF manuscrit à partir d'un fichier `content.py`
- `dump_markup.py` extrait le texte du PDF source avec le gras, l'italique, les exposants et les indices
- `verify_content.py` vérifie qu'aucun mot n'a été ajouté, retiré ou modifié

## Installation

Avec Claude Code, il suffit de copier le dossier `notes-manuscrites` dans `~/.claude/skills/`.

Dans l'application Claude, on compresse le dossier `notes-manuscrites` en fichier .zip et on l'importe comme skill.

On peut aussi s'en servir sans Claude en copiant les trois scripts qui se trouvent à la fin de `SKILL.md`. Ils demandent Python 3 avec `pymupdf` et `pycairo`.

```bash
pip install pymupdf pycairo
python3 dump_markup.py source.pdf > dump.txt
python3 verify_content.py source.pdf content.py
python3 handnotes.py content.py -o sortie.pdf
```

## Polices

Le moteur utilise Covered By Your Grace pour le texte et Reenie Beanie pour les titres. Les deux viennent de Google Fonts sous licence SIL Open Font License et sont téléchargées automatiquement au premier lancement. On peut aussi fournir sa propre police manuscrite avec `--body-font` et `--head-font`.
