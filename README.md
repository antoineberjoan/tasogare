# Tasogare

Tasogare est un thème pour Obsidian. Les notes se détachent des panneaux latéraux grâce à une marge de 10 px. La palette par défaut, **Crépuscule japonais**, associe le blanc et le gris en mode clair et reprend les tons du lac Ashi à l’heure bleue en mode sombre.

![Une note en mode sombre avec la palette Crépuscule japonais](screenshot.png)

## Installer le thème

Dans **Réglages → Apparence → Thèmes → Gérer**, rechercher **Tasogare**, puis l’installer et l’activer. Le thème fonctionne avec les fonctions intégrées d’Obsidian.

Tasogare **0.1.0** fonctionne à partir d’**Obsidian 1.15.0**. [Journal des versions de Tasogare](CHANGELOG.md)

## Lire et éditer depuis une Base

Chaque ligne d’un tableau et chaque carte d’un Kanban représente une note du coffre. Cliquer sur le nom dans le tableau ou sur la carte pour ouvrir la note.

- **Consulter la note en gardant la Base à l’écran.** Sur ordinateur, survoler le lien avec l’extension principale **Aperçu de page** activée. Selon les réglages, maintenir `Cmd` sur Mac ou `Ctrl` sous Windows et Linux pendant le survol. [Aide sur l’aperçu](https://obsidian.md/help/plugins/page-preview)
- **Éditer la note en gardant la Base ouverte.** Faire `Cmd` + clic sur le lien sur Mac, ou `Ctrl` + clic sous Windows et Linux. La note s’ouvre dans un nouvel onglet. Pour voir la note et la Base côte à côte, faire glisser l’onglet de la note vers le bord droit du volet. [Aide sur les onglets et les volets](https://obsidian.md/help/tabs)

## Adapter l’affichage

**Largeur de lecture.** La colonne de texte mesure jusqu’à 640 px lorsque la largeur de ligne lisible est activée. Pour donner plus de place à une Base intégrée, ajouter `wide` à la propriété `cssclasses` de la note qui la contient.

**Typographie.** Tasogare utilise Inter par défaut et respecte la taille de texte choisie dans Obsidian. La taille de référence est de 15 px.

**Palettes.** Crépuscule japonais, Larch et Graphite partagent un fond blanc et un cadre gris en mode clair. Leurs couleurs se distinguent davantage en mode sombre. Les neuf palettes du thème sont disponibles dans l’extension facultative Style Settings. [Palettes et contrastes](docs/couleur-obsidian.md)

## Crédits et licence

La navigation à libellés et la structure des palettes s’inspirent de Minimal, le thème de Steph Ango (Kepano). Tasogare définit ses propres couleurs, sa typographie et ses espacements. [Minimal](https://github.com/kepano/obsidian-minimal) · [Notice de Minimal](licences/minimal.txt) · [Licence MIT de Tasogare](LICENSE)

<details>
<summary>Développer, vérifier et publier le thème</summary>

Obsidian lit directement `theme.css`. Le fichier définit les couleurs et les mesures de base, les associe aux variables natives d’Obsidian, puis les applique aux composants. Pour tester une modification locale, copier `theme.css` et `manifest.json` dans `.obsidian/themes/Tasogare` dans un coffre de test, puis activer le thème dans ce coffre. [Documentation du thème](docs/README.md) · [Consignes de revue](AGENTS.md)

### Vérifications

```bash
python3 outils/verifier.py
python3 -m unittest discover -s outils -p 'test_*.py'
git diff --check
```

Le vérificateur contrôle notamment les variables, les contrastes et la correspondance entre les palettes et leur documentation.

Pour comparer les interactions avec Minimal, installer les dépendances de `requirements-dev.txt` et ouvrir un coffre de test dans Obsidian de bureau, en anglais, avec les extensions communautaires désactivées et un port CDP ouvert. Installer le CSS à vérifier dans ce coffre avant de lancer le test.

```bash
python3 -m pip install -r requirements-dev.txt
python3 outils/verifier-interface.py \
  --cdp http://127.0.0.1:9231 \
  --coffre /chemin/du/coffre-de-test \
  --minimal /chemin/du/theme/Minimal \
  --sortie /chemin/des/resultats
```

Le test crée puis supprime ses données et vérifie que les notes préexistantes conservent leur contenu. Il couvre notamment les propriétés, les vues des Bases, les panneaux et les onglets empilés. L’option `--reference /chemin/avant.css` compare les couleurs et la typographie à une révision précédente.

### Publication

Le tag Git doit correspondre à la version indiquée dans `manifest.json`. Un tag ordinaire crée un brouillon. Un tag annoté portant le sujet `Publier Tasogare <version>` déclenche la vérification et la publication de `manifest.json` et `theme.css`.

</details>
