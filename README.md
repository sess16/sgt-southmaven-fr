# Page sgt.southmaven.fr

Page publique de l'application Android Silver & Gold Tracker, éditée par SOUTHMAVEN MANAGEMENT : politique de confidentialité, conditions d'utilisation et mentions légales, en français et en anglais.

Ce dépôt ne contient que la page construite. Les textes sources et le script de construction sont dans le dépôt de l'application (`docs/confidentialite/` et `site/`) : on ne modifie rien ici à la main. Pour mettre la page à jour, on reconstruit `site/public/` avec `sh site/construire.sh --strict`, puis on en recopie le contenu ici.

Le fichier `CNAME` porte l'adresse de la page. Le fichier `.nojekyll` demande à GitHub Pages de servir les fichiers tels quels.
