# ChatGPT export

Scripts Tampermonkey liés à l'export des conversations ChatGPT.

## Script disponible

- `chatgpt_export.user.js` : exporte la conversation ChatGPT courante depuis les données backend en JSON, Markdown et HTML.

Les exports Markdown et HTML commencent par le titre de la conversation lié à son URL complète au moment de l’export. Le contexte d’un projet et les paramètres présents dans l’URL, par exemple `?src=history_search`, sont ainsi conservés. Le JSON reste la copie brute des données backend.

Lorsqu’un projet préfixe le titre affiché sous la forme `Projet - Conversation {YYYYMMDD}`, le nom de fichier place la conversation en premier : `Conversation ~~ Projet {YYYYMMDD}_<id>--<horodatage>`. Le titre visible à l’intérieur de l’archive n’est pas modifié.

Les exports Markdown et HTML résolvent les références de contenu fournies par ChatGPT :

- les citations web deviennent des liens externes lorsqu’une URL est disponible ;
- les marqueurs de lien `url` deviennent des liens externes, ou à défaut des libellés lisibles ;
- les entités interactives internes, qui ouvrent un volet dans ChatGPT sans URL propre, deviennent des libellés lisibles ;
- les cartes deviennent des encadrés de lieux avec adresse, coordonnées disponibles et liens OpenStreetMap ;
- l’export HTML restitue les liens Markdown, le gras, l’italique, les listes imbriquées, les tableaux, les citations, les séparateurs, les titres et les blocs de code courants ;
- les composants de réponse connus (`Cite`, `FileCite`, `Entity`, `Link`, conteneurs de mise en page et demandes d’illustration) sont convertis en contenu statique sûr plutôt qu’affichés comme du code brut.

Les puces graphiques des réponses deviennent des listes imbriquées. L’export HTML dessine des pictogrammes de dossier et de fichier avec sa feuille de style. L’export Markdown et les pictogrammes inconnus utilisent des puces ordinaires.

L’export HTML ajoute aussi un sommaire des prompts utilisateur. Il reste fixe et défilable sur les écrans suffisamment larges, revient dans le flux sur les écrans plus étroits et n’est pas imprimé.

Les messages techniques sont conservés sans être confondus avec la conversation :

- chaque prompt ouvre un tour qui rassemble la réponse et l’activité technique correspondante ;
- les rôles d’origine `Assistant` et `Tool` restent visibles et sont complétés par une catégorie (`Appel de recherche`, `Résultat de recherche`, `Lecture de fichier`, `Erreur technique`, etc.) ;
- les appels d’outils, leurs résultats et les étapes intermédiaires sont repliés par défaut dans des zones consultables ;
- deux commandes globales permettent de déplier ou masquer toute l’activité technique ;
- les données brutes sont échappées et affichées telles quelles, sans interprétation Markdown ni exécution de leur éventuel contenu HTML ou JavaScript.

Les pièces jointes restent légères : l’export conserve les métadonnées et un lien d’origine disponible, mais n’incorpore aucun fichier en Base64. Les citations de fichiers sont rendues lisibles lorsque ChatGPT fournit les métadonnées nécessaires ; leur marqueur technique reste présent en solution de repli.

Si ChatGPT ne fournit aucune destination dans les métadonnées d’une citation web, le marqueur technique est retiré plutôt qu’affiché dans l’export.

## Installation

1. Ouvrir `chatgpt_export.user.js` sur GitHub.
2. Cliquer sur `Raw`.
3. Laisser Tampermonkey proposer l'installation.
4. Vérifier que le script s'applique bien à `https://chatgpt.com/*` et `https://chat.openai.com/*`.
5. Valider l'installation.

## Prudence

Le bouton Export apparaît sur les pages de conversation contenant `/c/<id>` et sur les pages `/local/<id>`. Le clic déclenche la lecture via le même endpoint pour les deux routes. Sur les autres pages, le script surveille l’URL et le DOM et retire le bouton s’il est présent.

Le script utilise des endpoints internes de ChatGPT pour lire les données de la conversation courante. Ces endpoints ne sont pas une API publique stable et peuvent changer sans préavis.
